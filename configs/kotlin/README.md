# Configuración de CI Kotlin/Gradle para repositorios consumidores.

Este perfil acompaña al workflow reutilizable `ci-kotlin.yml`. Está pensado para
proyectos Kotlin con Gradle Wrapper, incluyendo monorepos y proyectos Android.
No instala toolchains de Python ni de Rust: cada perfil de lenguaje es
independiente.

## Requisitos

- El proyecto debe tener `gradlew` y `gradle/wrapper/gradle-wrapper.properties`.
- `gradle-wrapper.properties` debe declarar `distributionSha256Sum` con un SHA256
  hexadecimal de 64 caracteres.
- `distributionUrl` debe usar HTTPS.
- Las tareas por defecto (`check`, `test` y `build`) deben existir. En proyectos
  Android puede ser necesario sobreescribirlas por tareas concretas.

## Entradas principales

| Entrada | Por defecto | Uso |
| --- | ---: | --- |
| `java-version` | `17` | Versión de JDK. |
| `java-distribution` | `temurin` | Distribución de JDK. |
| `working-directory` | `.` | Directorio del proyecto Gradle. |
| `gradle-check` | `true` | Activa el paso `check`. |
| `check-tasks` | `check` | Tareas de verificación/compilación/lint. |
| `gradle-test` | `true` | Activa el paso `test`. |
| `test-tasks` | `test` | Tareas de pruebas unitarias. |
| `gradle-build` | `true` | Activa el paso `build`. |
| `build-tasks` | `build` | Tareas de build/empaquetado. |
| `gradle-args` | `--stacktrace` | Argumentos Gradle comunes. |
| `test-args` | vacío | Argumentos adicionales para tests. |
| `build-args` | vacío | Argumentos adicionales para build. |
| `extra-checks` | vacío | Comandos extra, uno por línea. |
| `install-system-deps` | vacío | Paquetes apt previos. |
| `gradle-cache-read-only` | `false` | Restaura caché sin guardar. |
| `runs-on` | `ubuntu-24.04` | Runner. |
| `timeout-minutes` | `45` | Límite de tiempo. |

Las listas de tareas se dividen por espacios y se pasan a Gradle como argumentos;
no se evalúan en un shell.

## Ejemplo JVM

```yaml
jobs:
  ci-kotlin:
    uses: ruuuberth/engineering-standards/.github/workflows/ci-kotlin.yml@v1.0.0
    with:
      java-version: "17"
      java-distribution: temurin
      check-tasks: check
      test-tasks: test
      build-tasks: build
```

## Ejemplo Android

```yaml
jobs:
  ci-kotlin:
    uses: ruuuberth/engineering-standards/.github/workflows/ci-kotlin.yml@v1.0.0
    with:
      java-version: "17"
      check-tasks: ":app:lintRelease"
      test-tasks: ":app:testReleaseUnitTest :domain:testReleaseUnitTest"
      build-tasks: ":app:assembleRelease"
      gradle-cache-read-only: true
```

Para un proyecto con JDK moderno:

```yaml
with:
  java-version: "25"
  test-tasks: ":src:all:torbox:testDebugUnitTest"
  build-tasks: ""
```
