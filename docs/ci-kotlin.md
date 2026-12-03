# CI Kotlin/Gradle

`ci-kotlin.yml` es el perfil de CI para repositorios Kotlin que usan Gradle.
Sigue el mismo modelo que `ci-python.yml` y `ci-rust.yml`: se consume como
workflow reutilizable o se copia al repositorio consumidor y se adapta.

El perfil no instala Kotlin por separado: la versión del compilador y de las
librerías debe venir del proyecto (plugin de Kotlin, catálogo de versiones o
Gradle toolchain). El workflow instala un JDK fijado y usa siempre el Gradle
Wrapper del proyecto.

## Requisitos

1. El proyecto debe tener un wrapper válido:

   ```text
   gradlew
   gradle/wrapper/gradle-wrapper.properties
   gradle/wrapper/gradle-wrapper.jar
   ```

2. `gradle/wrapper/gradle-wrapper.properties` debe declarar el SHA256 de la
   distribución:

   ```properties
   distributionUrl=https\://services.gradle.org/distributions/gradle-8.13-bin.zip
   distributionSha256Sum=64CARACTERES_HEXADECIMALES
   ```

   Esta comprobación es obligatoria y fail-closed: si falta el checksum, el CI
   falla antes de ejecutar código de build.

3. Las tareas por defecto (`check`, `test` y `build`) deben existir. Si el
   proyecto es Android o un monorepo con tareas específicas, sobreescribe las
   listas de tareas.

## Entradas

| Entrada | Por defecto | Descripción |
| --- | ---: | --- |
| `java-version` | `17` | Versión de JDK. |
| `java-distribution` | `temurin` | Distribución soportada por `actions/setup-java`. |
| `working-directory` | `.` | Directorio con `gradlew`. |
| `gradle-check` | `true` | Activa el paso `check`. |
| `check-tasks` | `check` | Tareas de verificación, compilación o lint. |
| `gradle-test` | `true` | Activa el paso `test`. |
| `test-tasks` | `test` | Tareas de pruebas unitarias. |
| `gradle-build` | `true` | Activa el paso `build`. |
| `build-tasks` | `build` | Tareas de build o empaquetado. |
| `gradle-args` | `--stacktrace` | Argumentos Gradle comunes. |
| `test-args` | vacío | Argumentos adicionales para tests. |
| `build-args` | vacío | Argumentos adicionales para build. |
| `extra-checks` | vacío | Comandos adicionales, uno por línea. |
| `install-system-deps` | vacío | Paquetes apt previos a Gradle. |
| `gradle-cache-read-only` | `false` | Restaura la caché sin guardar entradas nuevas. |
| `runs-on` | `ubuntu-24.04` | Runner. |
| `timeout-minutes` | `45` | Límite de ejecución. |

Las listas de tareas y argumentos se separan por espacios y se pasan a Gradle
como array de argumentos. No se interpolan en un shell. Si una entrada está
vacía, el paso asociado se omite.

## Uso

### Proyecto JVM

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

### Proyecto Android

```yaml
jobs:
  ci-kotlin:
    uses: ruuuberth/engineering-standards/.github/workflows/ci-kotlin.yml@v1.0.0
    with:
      java-version: "17"
      check-tasks: ":app:lintRelease"
      test-tasks: ":app:testReleaseUnitTest :domain:testReleaseUnitTest"
      build-tasks: ":app:assembleRelease"
```

### Monorepo

Si el wrapper está en la raíz, llama a Gradle desde la raíz y usa rutas de
proyecto Gradle (`:modulo:tarea`):

```yaml
with:
  working-directory: "."
  test-tasks: ":core:test :data:test :domain:test"
```

Si cada subproyecto tiene su propio wrapper, usa su directorio:

```yaml
with:
  working-directory: "./servicio-kotlin"
```

## Seguridad

- `actions/checkout`, `actions/setup-java` y `gradle/actions/setup-gradle`
  están pinzados a SHA completa.
- `setup-java` verifica la firma del JDK cuando la distribución lo soporta.
- `setup-gradle` valida los JAR del wrapper y no permite wrappers snapshot.
- El workflow exige `distributionSha256Sum` y una URL HTTPS de distribución.
- El workflow solo pide `contents: read`; no publica estados, comentarios ni
  releases.
- Las listas de tareas y argumentos llegan por `env` y se convierten en array
  de Bash; no se evalúan como código de shell.

## Personalización

- Para comprobar formato con Spotless o ktlint, añade la tarea del proyecto en
  `check-tasks` (por ejemplo `check spotlessCheck`) o en `extra-checks`.
- Para ejecutar Android Lint, añade tareas como `:app:lintRelease` a
  `check-tasks`.
- Para build firmado, añade los parámetros necesarios en `build-args` y define
  los secretos en el repositorio consumidor. Ningún secreto debe ir en línea de
  comandos: pásalo como variable de entorno desde el workflow del consumidor.
- Para no guardar caché desde PRs, usa `gradle-cache-read-only: true`.

## Límites

- Este perfil no resuelve la ausencia de tareas: si `test` no existe en el
  proyecto, hay que definir las tareas reales en `test-tasks`.
- No instala el SDK de Android; los runners de GitHub ya lo proporcionan. Si se
  necesita una versión especial, declárala en el proyecto o amplía el workflow
  en el consumidor.
- No es un perfil de Python ni de Rust y no debe llamarse junto a ellos en el
  mismo job: crea jobs independientes.
