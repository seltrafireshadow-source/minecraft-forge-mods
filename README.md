# Minecraft Forge Mod CI

GitHub Actions otomatis membangun 3 versi mod Forge sekaligus:

- 1.7.10 Forge `10.13.4.1614-1.7.10` — ForgeGradle 1.2 fork, Gradle 7.4.2, JDK 8
- 1.12.2 Forge `14.23.5.2847` — ForgeGradle 2.3, Gradle 4.9, JDK 8
- 1.16.5 Forge `36.2.42` — ForgeGradle 5.1, Gradle 7.1.1, JDK 8

> 1.12.2 memakai `2847` karena versi `2848` ke atas tidak lagi menyediakan file `userdev` yang dibutuhkan ForgeGradle 2.3. Itu adalah versi terbaru yang masih bisa di-build dengan toolchain legacy.

## Cara pakai

1. Letakkan source mod kamu di folder versi yang sesuai (`1.7.10/`, `1.12.2/`, `1.16.5/`).
2. Ganti `modid`, `group`, dan `version` di `build.gradle` masing-masing folder.
3. Push ke `main`/`master` → `.jar` muncul di **Actions → Artifacts**.
4. Push tag `v1.0.0` → `.jar` otomatis dilekatkan ke **Releases**.

Build lokal:

```bash
cd 1.12.2 && ./gradlew build
```
