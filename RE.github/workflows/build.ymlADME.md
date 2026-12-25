name: Build Pure Devour JAR

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.10.2

      - name: Generate Files and Build
        run: |
          rm -rf puredevour
          mkdir -p puredevour/src/main/java/com/example/puredevour/client
          mkdir -p puredevour/src/main/resources/META-INF
          mkdir -p puredevour/src/main/resources/assets/puredevour/lang

          cd puredevour

          cat > settings.gradle << 'EOF'
          pluginManagement {
              repositories {
                  mavenCentral()
                  gradlePluginPortal()
                  maven { url = 'https://maven.neoforged.net/releases' }
              }
          }
          rootProject.name = 'puredevour'
          EOF

          cat > gradle.properties << 'EOF'
          org.gradle.jvmargs=-Xmx2G
          org.gradle.daemon=false
          EOF

          cat > build.gradle << 'EOF'
          plugins {
              id 'java-library'
              id 'net.neoforged.moddev' version '2.0.78'
          }

          version = '1.1.2'
          group = 'com.example.puredevour'
          base { archivesName = 'puredevour' }

          java.toolchain.languageVersion = JavaLanguageVersion.of(21)

          repositories {
              mavenCentral()
          }

          neoForge {
              version = '21.1.268'
              runs {
                  client { client() }
                  server { server() }
              }
              mods {
                  puredevour { sourceSet sourceSets.main }
              }
          }
          EOF

          cat > src/main/java/com/example/puredevour/PureDevourMod.java << 'EOF'
          package com.example.puredevour;

          import net.neoforged.fml.common.Mod;

          @Mod(PureDevourMod.MODID)
          public class PureDevourMod {
              public static final String MODID = "puredevour";
              public static final String VERSION = "1.1.2";

              public PureDevourMod() {
                  System.out.println("[PureDevour] 模组已加载，版本 " + VERSION);
              }
          }
          EOF

          cat > src/main/java/com/example/puredevour/DevourManager.java << 'EOF'
          package com.example.puredevour;

          import net.minecraft.server.MinecraftServer;
          import net.minecraft.server.level.ServerLevel;
          import net.minecraft.server.level.ServerPlayer;
          import net.minecraft.sounds.SoundEvents;
          import net.minecraft.sounds.SoundSource;
          import net.minecraft.world.effect.MobEffectInstance;
          import net.minecraft.world.effect.MobEffects;
          import net.minecraft.world.entity.LivingEntity;
          import net.minecraft.world.entity.Mob;
          import net.minecraft.world.entity.boss.enderdragon.EnderDragon;
          import net.minecraft.world.entity.boss.wither.WitherBoss;
          import net.minecraft.world.entity.player.Player;
          import net.minecraft.world.level.ClipContext;
          import net.minecraft.world.phys.AABB;
          import net.minecraft.world.phys.BlockHitResult;
          import net.minecraft.world.phys.HitResult;
          import net.minecraft.world.phys.Vec3;
          import net.neoforged.bus.api.SubscribeEvent;
          import net.neoforged.fml.common.EventBusSubscriber;
          import net.neoforged.neoforge.event.tick.ServerTickEvent;
          import net.neoforged.neoforge.network.PacketDistributor;
          import net.neoforged.neoforge.server.ServerLifecycleHooks;

          import java.util.HashMap;
          import java.util.Iterator;
          import java.util.Map;
          import java.util.UUID;

          @EventBusSubscriber(modid = PureDevourMod.MODID)
          public class DevourManager {

              // 时间轴（刻）：0~14 黑洞长大 -> 14 吞噬 -> 客户端 16 起缩小 -> 36 消失
              // 全程 36 刻 = 1.8 秒，不超过 2 秒
              public static final int GROW_TICKS = 14;
              public static final int DEVOUR_TICK = 14;
              public static final int TOTAL_TICKS = 36;

              private static final Map<UUID, ActiveDevour> ACTIVE = new HashMap<>();
              private static final Map<UUID, Long> COOLDOWN = new HashMap<>();

              private static class ActiveDevour {
                  final UUID playerId;
                  final UUID targetId;
                  int ticks = 0;

                  ActiveDevour(UUID playerId, UUID targetId) {
                      this.playerId = playerId;
                      this.targetId = targetId;
                  }
              }

              public static void castDevour(ServerPlayer player) {
                  UUID pid = player.getUUID();
                  if (isCooling(player) || ACTIVE.containsKey(pid)) return;

                  LivingEntity target = findTarget(player, 8.0D);
                  if (target == null) return;
                  if (isBoss(target)) return;

                  // 锁定：技能期间不能移动、不能攻击
                  freeze(target);

                  target.addEffect(new MobEffectInstance(MobEffects.MOVEMENT_SLOWDOWN, 20, 4, false, true, true));
                  target.addEffect(new MobEffectInstance(MobEffects.BLINDNESS, 20, 0, false, true, true));

                  // 黑洞从目标中心长出，要能完全包住整个碰撞箱：取碰撞箱外接球的半径，再留 6% 余量
                  double w = target.getBbWidth();
                  double h = target.getBbHeight();
                  float radius = (float) (0.5D * Math.sqrt(2.0D * w * w + h * h) * 1.06D);

                  ServerLevel level = player.serverLevel();
                  level.playSound(null, target.getX(), target.getY(), target.getZ(),
                      SoundEvents.EVOKER_PREPARE_ATTACK, SoundSource.PLAYERS, 1.0F, 1.0F);

                  // 纯客户端渲染：只把位置和大小发给追这个目标的玩家，世界不生成任何实体
                  PacketDistributor.sendToPlayersTrackingEntity(target,
                      new DevourNetwork.BlackHoleFx(target.getX(), target.getY() + h * 0.5D, target.getZ(), radius));

                  ACTIVE.put(pid, new ActiveDevour(pid, target.getUUID()));
                  setCooldown(player, 1800L);
              }

              private static void freeze(LivingEntity target) {
                  target.setNoGravity(true);
                  if (target instanceof Mob mob) {
                      mob.setNoAi(true);
                  }
                  target.setDeltaMovement(Vec3.ZERO);
              }

              private static boolean isBoss(LivingEntity entity) {
                  return entity instanceof EnderDragon || entity instanceof WitherBoss;
              }

              private static LivingEntity findTarget(ServerPlayer player, double maxRange) {
                  Vec3 start = player.getEyePosition();
                  Vec3 look = player.getLookAngle();
                  Vec3 end = start.add(look.scale(maxRange));

                  BlockHitResult blockHit = player.level().clip(new ClipContext(
                      start, end, ClipContext.Block.COLLIDER, ClipContext.Fluid.NONE, player
                  ));
                  double maxDist = blockHit.getType() != HitResult.Type.MISS
                      ? blockHit.getLocation().distanceTo(start)
                      : maxRange;

                  LivingEntity best = null;
                  double bestDist = maxDist;

                  var list = player.level().getEntitiesOfClass(
                      LivingEntity.class,
                      player.getBoundingBox().inflate(maxRange),
                      e -> !(e instanceof Player) && e.isAlive()
                  );

                  for (LivingEntity e : list) {
                      AABB box = e.getBoundingBox().inflate(Math.max(0.2D, e.getBbWidth() * 0.25D));
                      var hit = box.clip(start, end);
                      if (hit.isPresent()) {
                          double dist = hit.get().distanceTo(start);
                          if (dist <= maxRange && dist <= maxDist && dist < bestDist) {
                              bestDist = dist;
                              best = e;
                          }
                      } else if (box.contains(start) && bestDist > 0.0D) {
                          bestDist = 0.0D;
                          best = e;
                      }
                  }
                  return best;
              }

              private static boolean isCooling(ServerPlayer player) {
                  Long until = COOLDOWN.get(player.getUUID());
                  return until != null && System.currentTimeMillis() < until;
              }

              private static void setCooldown(ServerPlayer player, long ms) {
                  COOLDOWN.put(player.getUUID(), System.currentTimeMillis() + ms);
              }

              @SubscribeEvent
              public static void onServerTick(ServerTickEvent.Post event) {
                  if (ACTIVE.isEmpty()) return;
                  MinecraftServer server = ServerLifecycleHooks.getCurrentServer();
                  if (server == null) return;

                  Iterator<Map.Entry<UUID, ActiveDevour>> it = ACTIVE.entrySet().iterator();
                  while (it.hasNext()) {
                      Map.Entry<UUID, ActiveDevour> entry = it.next();
                      ActiveDevour ad = entry.getValue();

                      ServerPlayer player = server.getPlayerList().getPlayer(ad.playerId);
                      if (player == null || !player.isAlive()) {
                          unfreezeEntity(server, ad.targetId);
                          it.remove();
                          continue;
                      }

                      ServerLevel level = player.serverLevel();
                      var entity = level.getEntity(ad.targetId);
                      if (!(entity instanceof LivingEntity target) || !target.isAlive()) {
                          it.remove();
                          continue;
                      }

                      if (target.distanceTo(player) > 24.0D) {
                          unfreezeEntity(server, ad.targetId);
                          it.remove();
                          continue;
                      }

                      ad.ticks++;

                      if (ad.ticks < DEVOUR_TICK) {
                          freeze(target);
                          continue;
                      }

                      // 黑洞已经涨到能完全包住目标，这一刻就是“吞噬”
                      Vec3 pos = target.position().add(0.0D, target.getBbHeight() * 0.5D, 0.0D);

                      restoreAfterDevour(player);


                      level.playSound(null, player.getX(), player.getY(), player.getZ(),
                          SoundEvents.PLAYER_BURP, SoundSource.PLAYERS, 0.8F, 1.0F);

                      target.stopRiding();
                      target.ejectPassengers();
                      target.discard();

                      it.remove();
                  }
              }

              private static void restoreAfterDevour(ServerPlayer player) {
                  // 每次吞噬固定回复 6 点饥饿值（3 个鸡腿）
                  // 饥饿值已满时这 6 点加不进去，所以把没加进饥饿值的部分等量转成饱和度
                  final int amount = 6;
                  var food = player.getFoodData();

                  int before = food.getFoodLevel();
                  int after = Math.min(20, before + amount);
                  int foodGain = after - before;
                  food.setFoodLevel(after);

                  int satGain = amount - foodGain;
                  if (satGain > 0) {
                      float newSat = Math.min(food.getSaturationLevel() + (float) satGain, (float) after);
                      food.setSaturation(newSat);
                  }
              }

              private static void unfreezeEntity(MinecraftServer server, UUID targetId) {
                  for (ServerLevel level : server.getAllLevels()) {
                      var entity = level.getEntity(targetId);
                      if (entity instanceof LivingEntity target) {
                          target.setNoGravity(false);
                          if (target instanceof Mob mob) {
                              mob.setNoAi(false);
                          }
                          return;
                      }
                  }
              }
          }
          EOF

          cat > src/main/java/com/example/puredevour/client/ClientBlackHoles.java << 'EOF'
          package com.example.puredevour.client;

          import net.minecraft.client.Minecraft;

          import java.util.List;
          import java.util.concurrent.CopyOnWriteArrayList;

          public final class ClientBlackHoles {

              // 与服务端同一套时间轴：0~14 长大，14~16 保持，16~36 缩小
              public static final int GROW_TICKS = 14;
              public static final int SHRINK_START = 16;
              public static final int TOTAL_TICKS = 36;

              public static final class Hole {
                  public final double x;
                  public final double y;
                  public final double z;
                  public final float radius;
                  public final long startTick;

                  Hole(double x, double y, double z, float radius, long startTick) {
                      this.x = x;
                      this.y = y;
                      this.z = z;
                      this.radius = radius;
                      this.startTick = startTick;
                  }

                  // t 是自出现起经过的刻数（可带小数），返回这一刻的半径
                  public float radiusAt(float t) {
                      if (t < 0.0F || t >= TOTAL_TICKS) return 0.0F;
                      if (t <= GROW_TICKS) {
                          float p = t / (float) GROW_TICKS;
                          float e = 1.0F - (1.0F - p) * (1.0F - p);
                          return radius * e;
                      }
                      if (t <= SHRINK_START) {
                          return radius;
                      }
                      float q = (t - SHRINK_START) / (float) (TOTAL_TICKS - SHRINK_START);
                      float e = (1.0F - q) * (1.0F - q);
                      return radius * e;
                  }
              }

              private static final List<Hole> HOLES = new CopyOnWriteArrayList<>();

              private ClientBlackHoles() {}

              public static void add(double x, double y, double z, float radius) {
                  Minecraft mc = Minecraft.getInstance();
                  if (mc.level == null) return;
                  HOLES.add(new Hole(x, y, z, radius, mc.level.getGameTime()));
              }

              public static List<Hole> all() {
                  return HOLES;
              }

              public static void cleanup(long now) {
                  HOLES.removeIf(h -> now - h.startTick >= TOTAL_TICKS);
              }
          }
          EOF

          cat > src/main/java/com/example/puredevour/client/BlackHoleRenderer.java << 'EOF'
          package com.example.puredevour.client;

          import com.example.puredevour.PureDevourMod;
          import com.mojang.blaze3d.vertex.PoseStack;
          import com.mojang.blaze3d.vertex.VertexConsumer;
          import net.minecraft.client.Minecraft;
          import net.minecraft.client.renderer.MultiBufferSource;
          import net.minecraft.client.renderer.RenderType;
          import net.minecraft.client.renderer.texture.OverlayTexture;
          import net.minecraft.resources.ResourceLocation;
          import net.minecraft.world.phys.Vec3;
          import net.neoforged.api.distmarker.Dist;
          import net.neoforged.bus.api.SubscribeEvent;
          import net.neoforged.fml.common.EventBusSubscriber;
          import net.neoforged.neoforge.client.event.RenderLevelStageEvent;

          import java.util.List;

          @EventBusSubscriber(modid = PureDevourMod.MODID, value = Dist.CLIENT)
          public class BlackHoleRenderer {

              // 用原版黑混凝土贴图当黑球贴图，不改任何资源文件
              private static final ResourceLocation TEX = ResourceLocation.withDefaultNamespace("textures/block/black_concrete.png");
              private static final int SEG_U = 24;
              private static final int SEG_V = 12;
              private static final int FULL_BRIGHT = 0xF000F0;

              @SubscribeEvent
              public static void onRenderStage(RenderLevelStageEvent event) {
                  if (event.getStage() != RenderLevelStageEvent.Stage.AFTER_TRANSLUCENT_BLOCKS) return;

                  Minecraft mc = Minecraft.getInstance();
                  if (mc.level == null) return;

                  List<ClientBlackHoles.Hole> holes = ClientBlackHoles.all();
                  if (holes.isEmpty()) return;

                  float partial = event.getPartialTick();
                  long gameTime = mc.level.getGameTime();
                  Vec3 cam = event.getCamera().getPosition();
                  PoseStack pose = event.getPoseStack();

                  MultiBufferSource.BufferSource buffers = mc.renderBuffers().bufferSource();
                  RenderType solid = RenderType.entitySolid(TEX);
                  RenderType glint = RenderType.entityGlint();

                  for (ClientBlackHoles.Hole hole : holes) {
                      float t = (gameTime - hole.startTick) + partial;
                      float r = hole.radiusAt(t);
                      if (r <= 0.0F) continue;

                      pose.pushPose();
                      pose.translate(hole.x - cam.x, hole.y - cam.y, hole.z - cam.z);

                      // 第一层：纯黑球体
                      drawSphere(pose, buffers.getBuffer(solid), r);
                      buffers.endBatch(solid);

                      // 第二层：同一位置同一大小再画一遍，用附魔光渲染类型，得到紫色光壳
                      drawSphere(pose, buffers.getBuffer(glint), r);
                      buffers.endBatch(glint);

                      pose.popPose();
                  }

                  ClientBlackHoles.cleanup(gameTime);
              }

              private static void drawSphere(PoseStack pose, VertexConsumer vc, float radius) {
                  PoseStack.Pose p = pose.last();
                  for (int i = 0; i < SEG_V; i++) {
                      float v0 = (float) i / SEG_V;
                      float v1 = (float) (i + 1) / SEG_V;
                      float phi0 = (float) (Math.PI * (v0 - 0.5));
                      float phi1 = (float) (Math.PI * (v1 - 0.5));
                      for (int j = 0; j < SEG_U; j++) {
                          float u0 = (float) j / SEG_U;
                          float u1 = (float) (j + 1) / SEG_U;
                          float th0 = (float) (Math.PI * 2.0 * u0);
                          float th1 = (float) (Math.PI * 2.0 * u1);
                          vertex(vc, p, radius, phi0, th0, u0, v0);
                          vertex(vc, p, radius, phi1, th0, u0, v1);
                          vertex(vc, p, radius, phi1, th1, u1, v1);
                          vertex(vc, p, radius, phi0, th1, u1, v0);
                      }
                  }
              }

              private static void vertex(VertexConsumer vc, PoseStack.Pose p, float radius, float phi, float theta, float u, float v) {
                  float nx = (float) (Math.cos(phi) * Math.cos(theta));
                  float ny = (float) Math.sin(phi);
                  float nz = (float) (Math.cos(phi) * Math.sin(theta));
                  vc.addVertex(p, nx * radius, ny * radius, nz * radius)
                      .setColor(1.0F, 1.0F, 1.0F, 1.0F)
                      .setUv(u, v)
                      .setOverlay(OverlayTexture.NO_OVERLAY)
                      .setLight(FULL_BRIGHT)
                      .setNormal(p, nx, ny, nz);
              }
 }
          EOF

          cat > src/main/java/com/example/puredevour/client/KeyBindings.java << 'EOF'
          package com.example.puredevour.client;

          import com.example.puredevour.PureDevourMod;
          import com.mojang.blaze3d.platform.InputConstants;
          import net.minecraft.client.KeyMapping;
          import net.neoforged.api.distmarker.Dist;
          import net.neoforged.bus.api.SubscribeEvent;
          import net.neoforged.fml.common.EventBusSubscriber;
          import net.neoforged.neoforge.client.event.RegisterKeyMappingsEvent;
          import org.lwjgl.glfw.GLFW;

          public class KeyBindings {
              public static final KeyMapping DEVOUR = new KeyMapping(
                  "key.puredevour.devour",
                  InputConstants.Type.KEYSYM,
                  GLFW.GLFW_KEY_E,
                  "key.categories.puredevour"
              );

              @EventBusSubscriber(modid = PureDevourMod.MODID, value = Dist.CLIENT)
              public static class Register {
                  @SubscribeEvent
                  public static void onRegister(RegisterKeyMappingsEvent event) {
                      event.register(DEVOUR);
                  }
              }
          }
          EOF

          cat > src/main/java/com/example/puredevour/client/ClientEvents.java << 'EOF'
          package com.example.puredevour.client;

          import com.example.puredevour.DevourManager;
          import com.example.puredevour.PureDevourMod;
          import net.minecraft.client.Minecraft;
          import net.minecraft.server.level.ServerPlayer;
          import net.neoforged.api.distmarker.Dist;
          import net.neoforged.bus.api.SubscribeEvent;
          import net.neoforged.fml.common.EventBusSubscriber;
          import net.neoforged.neoforge.client.event.ClientTickEvent;

          import java.util.UUID;

          @EventBusSubscriber(modid = PureDevourMod.MODID, value = Dist.CLIENT)
          public class ClientEvents {
              @SubscribeEvent
              public static void onClientTick(ClientTickEvent.Post event) {
                  Minecraft mc = Minecraft.getInstance();
                  if (mc.player == null || mc.screen != null) return;
                  if (mc.getSingleplayerServer() == null) return;

                  while (KeyBindings.DEVOUR.consumeClick()) {
                      runOnServer(mc, server -> {
                          ServerPlayer sp = server.getPlayerList().getPlayer(mc.player.getUUID());
                          if (sp != null) DevourManager.castDevour(sp);
                      });
                  }
              }

              private static void runOnServer(Minecraft mc, java.util.function.Consumer<net.minecraft.server.MinecraftServer> action) {
                  var server = mc.getSingleplayerServer();
                  if (server == null || mc.player == null) return;
                  UUID uuid = mc.player.getUUID();
                  server.execute(() -> {
                      if (server.getPlayerList().getPlayer(uuid) != null) {
                          action.accept(server);
                      }
                  });
              }
          }
          EOF

          cat > src/main/java/com/example/puredevour/DevourNetwork.java << 'EOF'
          package com.example.puredevour;

          import net.minecraft.network.RegistryFriendlyByteBuf;
          import net.minecraft.network.codec.ByteBufCodecs;
          import net.minecraft.network.codec.StreamCodec;
          import net.minecraft.network.protocol.common.custom.CustomPacketPayload;
          import net.minecraft.resources.ResourceLocation;
          import net.neoforged.bus.api.SubscribeEvent;
          import net.neoforged.fml.common.EventBusSubscriber;
          import net.neoforged.neoforge.network.event.RegisterPayloadHandlersEvent;
          import net.neoforged.neoforge.network.handling.IPayloadContext;
          import net.neoforged.neoforge.network.registration.PayloadRegistrar;

          @EventBusSubscriber(modid = PureDevourMod.MODID, bus = EventBusSubscriber.Bus.MOD)
          public class DevourNetwork {

              // 服务器发给客户端：在某点生成一个多大半径的黑洞（纯特效，没有实体）
              public record BlackHoleFx(double x, double y, double z, float radius) implements CustomPacketPayload {
                  public static final CustomPacketPayload.Type<BlackHoleFx> TYPE =
                      new CustomPacketPayload.Type<>(ResourceLocation.fromNamespaceAndPath(PureDevourMod.MODID, "black_hole_fx"));

                  public static final StreamCodec<RegistryFriendlyByteBuf, BlackHoleFx> STREAM_CODEC = StreamCodec.composite(
                      ByteBufCodecs.DOUBLE, BlackHoleFx::x,
                      ByteBufCodecs.DOUBLE, BlackHoleFx::y,
                      ByteBufCodecs.DOUBLE, BlackHoleFx::z,
                      ByteBufCodecs.FLOAT, BlackHoleFx::radius,
                      BlackHoleFx::new
                  );

                  @Override
                  public CustomPacketPayload.Type<? extends CustomPacketPayload> type() {
                      return TYPE;
                  }
              }

              @SubscribeEvent
              public static void register(RegisterPayloadHandlersEvent event) {
                  PayloadRegistrar registrar = event.registrar("1");
                  registrar.playToClient(BlackHoleFx.TYPE, BlackHoleFx.STREAM_CODEC, DevourNetwork::handle);
              }

              private static void handle(BlackHoleFx payload, IPayloadContext context) {
                  context.enqueueWork(() ->
                      com.example.puredevour.client.ClientBlackHoles.add(payload.x(), payload.y(), payload.z(), payload.radius()));
              }
          }
          EOF

          cat > src/main/resources/META-INF/neoforge.mods.toml << 'EOF'
          modLoader="javafml"
          loaderVersion="[4,)"
          license="MIT"

          [[mods]]
          modId="puredevour"
          version="1.1.2"
          displayName="Pure Devour"
          description='''8格准星选中生物后，在其中心生成纯客户端渲染的黑洞并放大到完全包裹，随后吞噬并回复3个鸡腿（饱食度满时转为等量饱和度）；Boss免疫，技能期间目标无法移动与攻击。'''

          [[dependencies.puredevour]]
          modId="neoforge"
          type="required"
          versionRange="[21.1.2,)"
          ordering="NONE"
          side="BOTH"

          [[dependencies.puredevour]]
          modId="minecraft"
          type="required"
          versionRange="[1.21.1,1.22)"
          ordering="NONE"
          side="BOTH"
          EOF

          cat > src/main/resources/pack.mcmeta << 'EOF'
          {
            "pack": {
              "description": "puredevour resources",
              "pack_format": 34
            }
          }
          EOF

          cat > src/main/resources/assets/puredevour/lang/zh_cn.json << 'EOF'
          {
            "key.puredevour.devour": "吞噬技能（尖牙）",
            "key.categories.puredevour": "纯吞噬模组"
          }
          EOF

          cat > src/main/resources/assets/puredevour/lang/en_us.json << 'EOF'
          {
            "key.puredevour.devour": "Devour Skill (Fangs)",
            "key.categories.puredevour": "Pure Devour"
          }
          EOF

          gradle build --no-daemon

      - name: Upload JAR
        uses: actions/upload-artifact@v4
        with:
          name: puredevour-jar
          path: puredevour/build/libs/*.jar
