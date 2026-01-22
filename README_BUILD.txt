CataclysmOMCompat (Forge 1.20.1) - Build Notes

This repo is set up to build on GitHub Actions using Gradle 8.8 + Java 17.

Important:
- This project uses the Gradle 'plugins {}' DSL for ForgeGradle.
- settings.gradle includes pluginManagement repositories (Forge maven) so CI can resolve net.minecraftforge.gradle.
- No Gradle wrapper is included in this zip; CI uses gradle/actions/setup-gradle to install Gradle.

Local build (if you have Gradle installed):
  gradle clean build

Output jar:
  build/libs/
