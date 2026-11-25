# Minecraft Forge Mod CI

GitHub Actions otomatis membangun 3 versi mod Forge sekaligus:

- 1.7.10 Forge (ForgeGradle 2.3, Gradle 4.9, JDK 8)
- 1.12.2 Forge (ForgeGradle 2.3, Gradle 4.9, JDK 8)
- 1.16.5 Forge (ForgeGradle 5.1, Gradle 6.0.1, JDK 8)

## Cara pakai

1. Letakkan source mod kamu di folder versi yang sesuai (`1.7.10/`, `1.12.2/`, `1.16.5/`).
2. Ganti `modid`, `group`, dan `version` di `build.gradle` masing-masing folder.
3. Push ke `main`/`master` → `.jar` muncul di **Actions → Artifacts**.
4. Push tag `v1.0.0` → `.jar` otomatis dilekatkan ke **Releases**.

Build lokal:

```bash
cd 1.12.2 && ./gradlew build
```
