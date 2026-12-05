==========================================================================================
TheSky/build.bat
==========================================================================================
@echo off
setlocal
cd /d "%~dp0"
title The Sky - budowanie moda Forge 1.20.1

echo ============================================
echo       THE SKY - Forge 1.20.1 - BUILD
echo ============================================
echo.

where java >nul 2>nul
if errorlevel 1 (
  echo BLAD: Nie znaleziono Javy. Zainstaluj Java 17 i uruchom ten plik ponownie.
  echo Minecraft Forge 1.20.1 wymaga Javy 17.
  pause
  exit /b 1
)

for /f tokens^=2 delims^=\" %%V in ('java -version 2^>^&1 ^| findstr /i "version"') do set JAVA_VERSION=%%V
if not defined JAVA_VERSION (
  echo Nie udalo sie odczytac wersji Javy. Upewnij sie, ze Java 17 jest w PATH.
  pause
  exit /b 1
)
echo Wykryta Java: %JAVA_VERSION%

echo.
echo Sprawdzam Gradle 8.8...
if not exist ".tools\gradle-8.8\bin\gradle.bat" (
  if not exist ".tools" mkdir ".tools"
  echo Pobieram Gradle 8.8. To wymaga polaczenia z internetem...
  powershell -NoProfile -ExecutionPolicy Bypass -Command "$ProgressPreference='SilentlyContinue'; Invoke-WebRequest 'https://services.gradle.org/distributions/gradle-8.8-bin.zip' -OutFile '.tools\gradle-8.8-bin.zip'; Expand-Archive -LiteralPath '.tools\gradle-8.8-bin.zip' -DestinationPath '.tools' -Force"
  if errorlevel 1 (
    echo BLAD pobierania Gradle. Sprawdz polaczenie z internetem.
    pause
    exit /b 1
  )
)

echo.
echo Buduje moda... Pierwsze uruchomienie moze potrwac kilka minut.
call ".tools\gradle-8.8\bin\gradle.bat" build --no-daemon
if errorlevel 1 (
  echo.
  echo BUDOWANIE NIE POWIODLO SIE. Skopiuj tresc bledu i wyslij ja w ChatGPT.
  pause
  exit /b 1
)

echo.
echo ============================================
echo GOTOWE! Plik moda znajduje sie w:
echo build\libs\TheSky-0.1.0.jar
echo ============================================
echo Skopiuj ten plik do folderu %%appdata%%\.minecraft\mods
pause

==========================================================================================
TheSky/gradle.properties
==========================================================================================
org.gradle.jvmargs=-Xmx3G
org.gradle.daemon=false
minecraft_version=1.20.1
forge_version=47.4.0
mod_id=the_sky
mod_name=The Sky
mod_license=MIT
mod_version=0.1.0
mod_group_id=pl.thesky

==========================================================================================
TheSky/src/main/resources/META-INF/mods.toml
==========================================================================================
modLoader="javafml"
loaderVersion="${loader_version_range}"
license="${mod_license}"
[[mods]]
modId="${mod_id}"
version="${mod_version}"
displayName="${mod_name}"
authors="The Sky Team"
description='''Adds The Sky, a layered fantasy dimension with lava depths, magical highlands and distant sky-islands.''' 
[[dependencies.${mod_id}]]
modId="forge"
mandatory=true
versionRange="${forge_version_range}"
ordering="NONE"
side="BOTH"
[[dependencies.${mod_id}]]
modId="minecraft"
mandatory=true
versionRange="[1.20.1,1.21)"
ordering="NONE"
side="BOTH"

==========================================================================================
TheSky/src/main/resources/assets/the_sky/lang/pl_pl.json
==========================================================================================
{"block.the_sky.sky_stone":"Niebiański Kamień","block.the_sky.sky_portal_frame":"Rama Portalu Nieba","block.the_sky.star_crystal_ore":"Ruda Gwiezdnego Kryształu","item.the_sky.sky_key":"Klucz Nieba"}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/lang/en_us.json
==========================================================================================
{"block.the_sky.sky_stone":"Sky Stone","block.the_sky.sky_portal_frame":"Sky Portal Frame","block.the_sky.star_crystal_ore":"Star Crystal Ore","item.the_sky.sky_key":"Sky Key"}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/models/block/sky_portal_frame.json
==========================================================================================
{"parent":"minecraft:block/cube_all","textures":{"all":"the_sky:block/sky_portal_frame"}}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/models/block/sky_stone.json
==========================================================================================
{"parent":"minecraft:block/cube_all","textures":{"all":"the_sky:block/sky_stone"}}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/models/block/star_crystal_ore.json
==========================================================================================
{"parent":"minecraft:block/cube_all","textures":{"all":"the_sky:block/star_crystal_ore"}}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/models/item/sky_portal_frame.json
==========================================================================================
{"parent":"the_sky:block/sky_portal_frame"}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/models/item/sky_stone.json
==========================================================================================
{"parent":"the_sky:block/sky_stone"}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/models/item/sky_key.json
==========================================================================================
{"parent":"minecraft:item/generated","textures":{"layer0":"the_sky:item/sky_key"}}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/models/item/star_crystal_ore.json
==========================================================================================
{"parent":"the_sky:block/star_crystal_ore"}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/blockstates/sky_portal_frame.json
==========================================================================================
{"variants":{"":{"model":"the_sky:block/sky_portal_frame"}}}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/blockstates/sky_stone.json
==========================================================================================
{"variants":{"":{"model":"the_sky:block/sky_stone"}}}

==========================================================================================
TheSky/src/main/resources/assets/the_sky/blockstates/star_crystal_ore.json
==========================================================================================
{"variants":{"":{"model":"the_sky:block/star_crystal_ore"}}}

==========================================================================================
TheSky/src/main/resources/pack.mcmeta
==========================================================================================
{"pack":{"pack_format":15,"description":"The Sky resources"}}

==========================================================================================
TheSky/src/main/resources/data/the_sky/recipes/sky_portal_frame.json
==========================================================================================
{"type":"minecraft:crafting_shaped","pattern":["ABA","BCB","ABA"],"key":{"A":{"item":"minecraft:amethyst_shard"},"B":{"item":"minecraft:obsidian"},"C":{"item":"minecraft:crying_obsidian"}},"result":{"item":"the_sky:sky_portal_frame","count":8}}

==========================================================================================
TheSky/src/main/resources/data/the_sky/recipes/sky_key.json
==========================================================================================
{"type":"minecraft:crafting_shaped","pattern":[" A "," B "," C "],"key":{"A":{"item":"minecraft:ender_pearl"},"B":{"item":"minecraft:amethyst_shard"},"C":{"item":"minecraft:blaze_rod"}},"result":{"item":"the_sky:sky_key","count":1}}

==========================================================================================
TheSky/src/main/resources/data/the_sky/dimension_type/sky_type.json
==========================================================================================
{
  "ultrawarm": false,
  "natural": true,
  "coordinate_scale": 1.0,
  "has_skylight": true,
  "has_ceiling": false,
  "ambient_light": 0.12,
  "monster_spawn_block_light_limit": 0,
  "monster_spawn_light_level": {"type":"minecraft:uniform","value":{"min_inclusive":0,"max_inclusive":7}},
  "piglin_safe": false,
  "bed_works": true,
  "respawn_anchor_works": false,
  "has_raids": true,
  "logical_height": 384,
  "min_y": -64,
  "height": 384,
  "infiniburn": "#minecraft:infiniburn_overworld",
  "effects": "minecraft:overworld"
}

==========================================================================================
TheSky/src/main/resources/data/the_sky/dimension/sky.json
==========================================================================================
{
  "type": "the_sky:sky_type",
  "generator": {
    "type": "minecraft:noise",
    "biome_source": {
      "type": "minecraft:multi_noise",
      "biomes": [
        {"biome": "the_sky:ember_depths", "parameters": {"temperature": [-1.0, 1.0], "humidity": [-1.0, 1.0], "continentalness": [-1.0, -0.35], "erosion": [-1.0, 1.0], "depth": [-1.0, 1.0], "weirdness": [-1.0, 1.0], "offset": 0.0}},
        {"biome": "the_sky:enchanted_reaches", "parameters": {"temperature": [-1.0, 1.0], "humidity": [-1.0, 1.0], "continentalness": [-0.35, 0.35], "erosion": [-1.0, 1.0], "depth": [-1.0, 1.0], "weirdness": [-1.0, 1.0], "offset": 0.0}},
        {"biome": "the_sky:astral_heights", "parameters": {"temperature": [-1.0, 1.0], "humidity": [-1.0, 1.0], "continentalness": [0.35, 1.0], "erosion": [-1.0, 1.0], "depth": [-1.0, 1.0], "weirdness": [-1.0, 1.0], "offset": 0.0}}
      ]
    },
    "settings": "minecraft:overworld"
  }
}

==========================================================================================
TheSky/src/main/resources/data/the_sky/worldgen/biome/ember_depths.json
==========================================================================================
{
  "has_precipitation": false,
  "temperature": 1.8,
  "downfall": 0.0,
  "effects": {"fog_color": 16724787, "sky_color": 11141120, "water_color": 4558336, "water_fog_color": 26368, "ambient_sound": {"sound":"minecraft:ambient.crimson_forest.loop"}},
  "spawners": {"monster": [{"type":"minecraft:magma_cube","weight":30,"minCount":1,"maxCount":3},{"type":"minecraft:blaze","weight":12,"minCount":1,"maxCount":2}],"creature":[],"ambient":[],"axolotls":[],"underground_water_creature":[],"water_creature":[],"water_ambient":[]},
  "spawn_costs": {},
  "carvers": {},
  "features": [[]]
}

==========================================================================================
TheSky/src/main/resources/data/the_sky/worldgen/biome/astral_heights.json
==========================================================================================
{
  "has_precipitation": false,
  "temperature": 0.2,
  "downfall": 0.1,
  "effects": {"fog_color": 10079487, "sky_color": 3947519, "water_color": 2631935, "water_fog_color": 131583, "foliage_color": 10066329, "grass_color": 8957951},
  "spawners": {"monster": [{"type":"minecraft:enderman","weight":18,"minCount":1,"maxCount":2},{"type":"minecraft:phantom","weight":4,"minCount":1,"maxCount":1}],"creature":[],"ambient":[],"axolotls":[],"underground_water_creature":[],"water_creature":[],"water_ambient":[]},
  "spawn_costs": {},
  "carvers": {},
  "features": [[]]
}

==========================================================================================
TheSky/src/main/resources/data/the_sky/worldgen/biome/enchanted_reaches.json
==========================================================================================
{
  "has_precipitation": true,
  "temperature": 0.75,
  "downfall": 0.9,
  "effects": {"fog_color": 12638463, "sky_color": 7907327, "water_color": 5636095, "water_fog_color": 2631935, "foliage_color": 7384175, "grass_color": 8957440},
  "spawners": {"monster": [{"type":"minecraft:witch","weight":8,"minCount":1,"maxCount":1}],"creature":[{"type":"minecraft:fox","weight":12,"minCount":1,"maxCount":2},{"type":"minecraft:rabbit","weight":10,"minCount":2,"maxCount":3}],"ambient":[],"axolotls":[],"underground_water_creature":[],"water_creature":[],"water_ambient":[]},
  "spawn_costs": {},
  "carvers": {},
  "features": [[]]
}

==========================================================================================
TheSky/src/main/java/pl/thesky/SkyPortalFrameBlock.java
==========================================================================================
package pl.thesky;

import net.minecraft.core.BlockPos;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.server.level.ServerPlayer;
import net.minecraft.world.InteractionHand;
import net.minecraft.world.InteractionResult;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.level.levelgen.Heightmap;
import net.minecraft.world.phys.BlockHitResult;
import net.minecraft.world.phys.Vec3;

/** Clickable portal-frame prototype. A complete multi-block gate will replace this in a later build. */
public class SkyPortalFrameBlock extends Block {
    public SkyPortalFrameBlock(BlockBehaviour.Properties properties) { super(properties); }

    @Override
    public InteractionResult use(BlockState state, Level level, BlockPos pos, Player player, InteractionHand hand, BlockHitResult hit) {
        if (level.isClientSide) return InteractionResult.SUCCESS;
        if (!(player instanceof ServerPlayer serverPlayer)) return InteractionResult.PASS;

        ServerLevel destination = level.dimension().equals(TheSky.SKY_LEVEL)
                ? serverPlayer.server.getLevel(Level.OVERWORLD)
                : serverPlayer.server.getLevel(TheSky.SKY_LEVEL);
        if (destination == null) return InteractionResult.FAIL;

        BlockPos target;
        if (destination.dimension().equals(Level.OVERWORLD)) {
            target = destination.getSharedSpawnPos().above();
        } else {
            int x = pos.getX();
            int z = pos.getZ();
            int y = destination.getHeight(Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, x, z);
            target = new BlockPos(x, Math.max(destination.getMinBuildHeight() + 5, y + 1), z);
        }
        Vec3 location = Vec3.atBottomCenterOf(target);
        serverPlayer.teleportTo(destination, location.x, location.y, location.z, serverPlayer.getYRot(), serverPlayer.getXRot());
        return InteractionResult.CONSUME;
    }
}

==========================================================================================
TheSky/src/main/java/pl/thesky/TheSky.java
==========================================================================================
package pl.thesky;

import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceKey;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.item.BlockItem;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.CreativeModeTabs;
import net.minecraftforge.event.BuildCreativeModeTabContentsEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.SoundType;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.minecraft.world.level.material.MapColor;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
import net.minecraftforge.registries.DeferredRegister;
import net.minecraftforge.registries.ForgeRegistries;
import net.minecraftforge.registries.RegistryObject;

@Mod(TheSky.MOD_ID)
public class TheSky {
    public static final String MOD_ID = "the_sky";
    public static final ResourceKey<Level> SKY_LEVEL = ResourceKey.create(Registries.DIMENSION, new ResourceLocation(MOD_ID, "sky"));
    public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(ForgeRegistries.BLOCKS, MOD_ID);
    public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, MOD_ID);

    public static final RegistryObject<Block> SKY_STONE = BLOCKS.register("sky_stone", () -> new Block(BlockBehaviour.Properties.of().mapColor(MapColor.COLOR_LIGHT_BLUE).strength(3.5F, 6.0F).sound(SoundType.STONE).requiresCorrectToolForDrops()));
    public static final RegistryObject<Block> SKY_PORTAL_FRAME = BLOCKS.register("sky_portal_frame", () -> new SkyPortalFrameBlock(BlockBehaviour.Properties.of().mapColor(MapColor.COLOR_PURPLE).strength(5.0F, 9.0F).sound(SoundType.AMETHYST).requiresCorrectToolForDrops().lightLevel(state -> 5)));
    public static final RegistryObject<Block> STAR_CRYSTAL_ORE = BLOCKS.register("star_crystal_ore", () -> new Block(BlockBehaviour.Properties.of().mapColor(MapColor.COLOR_CYAN).strength(4.0F, 5.0F).sound(SoundType.AMETHYST).requiresCorrectToolForDrops().lightLevel(state -> 2)));

    public static final RegistryObject<Item> SKY_STONE_ITEM = ITEMS.register("sky_stone", () -> new BlockItem(SKY_STONE.get(), new Item.Properties()));
    public static final RegistryObject<Item> SKY_PORTAL_FRAME_ITEM = ITEMS.register("sky_portal_frame", () -> new BlockItem(SKY_PORTAL_FRAME.get(), new Item.Properties()));
    public static final RegistryObject<Item> STAR_CRYSTAL_ORE_ITEM = ITEMS.register("star_crystal_ore", () -> new BlockItem(STAR_CRYSTAL_ORE.get(), new Item.Properties()));
    public static final RegistryObject<Item> SKY_KEY = ITEMS.register("sky_key", () -> new SkyKeyItem(new Item.Properties().stacksTo(1)));

    public TheSky() {
        IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();
        BLOCKS.register(bus);
        ITEMS.register(bus);
        bus.addListener(TheSky::addCreative);
    }

    private static void addCreative(BuildCreativeModeTabContentsEvent event) {
        if (event.getTabKey() == CreativeModeTabs.BUILDING_BLOCKS) {
            event.accept(SKY_STONE_ITEM);
            event.accept(SKY_PORTAL_FRAME_ITEM);
            event.accept(STAR_CRYSTAL_ORE_ITEM);
        }
        if (event.getTabKey() == CreativeModeTabs.TOOLS_AND_UTILITIES) event.accept(SKY_KEY);
    }
}

==========================================================================================
TheSky/src/main/java/pl/thesky/SkyKeyItem.java
==========================================================================================
package pl.thesky;

import net.minecraft.core.BlockPos;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.server.level.ServerPlayer;
import net.minecraft.world.InteractionHand;
import net.minecraft.world.InteractionResultHolder;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.levelgen.Heightmap;
import net.minecraft.world.phys.Vec3;

/** A first playable portal prototype: use the Sky Key to travel between dimensions. */
public class SkyKeyItem extends Item {
    public SkyKeyItem(Properties properties) { super(properties); }

    @Override
    public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
        ItemStack stack = player.getItemInHand(hand);
        if (level.isClientSide || !(player instanceof ServerPlayer serverPlayer))
            return InteractionResultHolder.sidedSuccess(stack, level.isClientSide);

        ServerLevel destination;
        if (level.dimension().equals(TheSky.SKY_LEVEL)) {
            destination = serverPlayer.server.getLevel(Level.OVERWORLD);
        } else {
            destination = serverPlayer.server.getLevel(TheSky.SKY_LEVEL);
        }
        if (destination == null) return InteractionResultHolder.fail(stack);

        BlockPos target;
        if (destination.dimension().equals(Level.OVERWORLD)) {
            target = destination.getSharedSpawnPos().above();
        } else {
            int x = serverPlayer.blockPosition().getX();
            int z = serverPlayer.blockPosition().getZ();
            int y = destination.getHeight(Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, x, z);
            target = new BlockPos(x, Math.max(destination.getMinBuildHeight() + 5, y + 1), z);
        }
        Vec3 pos = Vec3.atBottomCenterOf(target);
        serverPlayer.teleportTo(destination, pos.x, pos.y, pos.z, serverPlayer.getYRot(), serverPlayer.getXRot());
        return InteractionResultHolder.success(stack);
    }
}

==========================================================================================
TheSky/build.gradle
==========================================================================================
plugins {
    id 'eclipse'
    id 'idea'
    id 'maven-publish'
    id 'net.minecraftforge.gradle' version '[6.0,6.2)'
}

group = mod_group_id
version = mod_version
base { archivesName = mod_id }

java.toolchain.languageVersion = JavaLanguageVersion.of(17)

minecraft {
    mappings channel: 'official', version: minecraft_version
    runs {
        configureEach {
            workingDirectory project.file('run')
            property 'forge.logging.markers', 'REGISTRIES'
            property 'forge.logging.console.level', 'debug'
            mods { the_sky { source sourceSets.main } }
        }
        client {}
        server { args '--nogui' }
    }
}

repositories { }

dependencies {
    minecraft "net.minecraftforge:forge:${minecraft_version}-${forge_version}"
}

 tasks.named('processResources', ProcessResources).configure {
    var replaceProperties = [minecraft_version: minecraft_version, minecraft_version_range: '[1.20.1,1.21)', forge_version: forge_version, forge_version_range: '[47,)', loader_version_range: '[47,)', mod_id: mod_id, mod_name: mod_name, mod_license: mod_license, mod_version: mod_version]
    inputs.properties replaceProperties
    filesMatching(['META-INF/mods.toml']) { expand replaceProperties }
}

jar.finalizedBy('reobfJar')

==========================================================================================
TheSky/settings.gradle
==========================================================================================
pluginManagement { repositories { gradlePluginPortal(); maven { url = 'https://maven.minecraftforge.net/' } } }
plugins { id 'org.gradle.toolchains.foojay-resolver-convention' version '0.5.0' }
rootProject.name = 'TheSky'

==========================================================================================
TheSky/README_PL.md
==========================================================================================
# The Sky — Forge 1.20.1

To jest projekt źródłowy moda, a nie gotowy plik `.jar`.

## Najprostszy sposób zbudowania moda w Windows

1. Zainstaluj **Java 17 (64-bit)**. Forge 1.20.1 wymaga Javy 17.
2. Wypakuj całe archiwum ZIP do zwykłego folderu, np. na Pulpit.
3. Otwórz folder `TheSky`.
4. Kliknij dwukrotnie `build.bat`.
5. Poczekaj. Przy pierwszym uruchomieniu skrypt pobierze Gradle i zależności Forge z internetu.
6. Po udanym budowaniu plik będzie tutaj: `build\libs\TheSky-0.1.0.jar`.
7. Skopiuj wyłącznie plik `.jar` do `%appdata%\.minecraft\mods`.

Uruchamiaj go w profilu **Minecraft Forge 1.20.1**. Nie wkładaj ZIP-a ani całego folderu projektu do `mods`.

## Jeśli coś się nie uda

Zrób zdjęcie okna z błędem albo skopiuj jego tekst i prześlij go. Nie zamykaj okna przed skopiowaniem błędu.

## Ważne ograniczenia wersji 0.1.0

To wczesny prototyp. Zawiera rejestrację bloku Kamienia Nieba, rudy Gwiezdnego Kryształu, ramy portalu, klucza oraz dane wymiaru i biomów. Generacja terenu i działanie portalu są prototypowe; nie ma jeszcze zaplanowanych wulkanów, latających wysp, struktur ani autorskich mobów.

==========================================================================================
TheSky/.github/workflows/build.yml
==========================================================================================
name: Build The Sky

on:
  workflow_dispatch:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
      - name: Build Forge mod
        run: gradle build --no-daemon
      - name: Upload mod JAR
        uses: actions/upload-artifact@v4
        with:
          name: TheSky-Forge-1.20.1
          path: build/libs/*.jar

