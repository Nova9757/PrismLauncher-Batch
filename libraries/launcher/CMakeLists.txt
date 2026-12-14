cmake_minimum_required(VERSION 3.15)
project(launcher Java)
find_package(Java 1.7 REQUIRED COMPONENTS Development)

include(UseJava)
set(CMAKE_JAVA_JAR_ENTRY_POINT org.PrismLauncher-Batch.EntryPoint)
set(CMAKE_JAVA_COMPILE_FLAGS -target 7 -source 7)

set(SRC
    org/PrismLauncher-Batch/EntryPoint.java
    org/PrismLauncher-Batch/launcher/Launcher.java
    org/PrismLauncher-Batch/launcher/impl/AbstractLauncher.java
    org/PrismLauncher-Batch/launcher/impl/StandardLauncher.java
    org/PrismLauncher-Batch/exception/ParameterNotFoundException.java
    org/PrismLauncher-Batch/exception/ParseException.java
    org/PrismLauncher-Batch/utils/Parameters.java
    org/PrismLauncher-Batch/utils/ReflectionUtils.java
    org/PrismLauncher-Batch/utils/logging/Level.java
    org/PrismLauncher-Batch/utils/logging/Log.java
    org/PrismLauncher-Batch/legacy/LegacyProxy.java
)

set(LEGACY_SRC
    legacy/org/PrismLauncher-Batch/legacy/LegacyFrame.java
    legacy/org/PrismLauncher-Batch/legacy/LegacyLauncher.java
    legacy/org/PrismLauncher-Batch/legacy/fix/online/Handler.java
    legacy/org/PrismLauncher-Batch/legacy/fix/online/OnlineFixes.java
    legacy/org/PrismLauncher-Batch/legacy/fix/online/OnlineModeFix.java
    legacy/org/PrismLauncher-Batch/legacy/fix/online/SkinFix.java
    legacy/org/PrismLauncher-Batch/legacy/utils/Base64.java
    legacy/org/PrismLauncher-Batch/legacy/utils/api/MojangApi.java
    legacy/org/PrismLauncher-Batch/legacy/utils/api/Texture.java
    legacy/org/PrismLauncher-Batch/legacy/utils/json/JsonParseException.java
    legacy/org/PrismLauncher-Batch/legacy/utils/json/JsonParser.java
    legacy/org/PrismLauncher-Batch/legacy/utils/url/ByteArrayUrlConnection.java
    legacy/org/PrismLauncher-Batch/legacy/utils/url/UrlUtils.java
    legacy/net/minecraft/Launcher.java
    legacy/org/PrismLauncher-Batch/legacy/LegacyProxy.java
)

add_jar(NewLaunch ${SRC})
add_jar(NewLaunchLegacy ${LEGACY_SRC} INCLUDE_JARS NewLaunch)
install_jar(NewLaunch "${JARS_DEST_DIR}")
install_jar(NewLaunchLegacy "${JARS_DEST_DIR}")
