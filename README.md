# Android SQLite Manager — Registro de Personas

Materia: Lenguajes de Programación (Ingeniería en Ciencias de la Computación — UEES) | Periodo: 2026-2 | Estado: Completado

Aplicación nativa de Android desarrollada en **Java y Kotlin** con interfaz **Material Design 3**, enfocada en la gestión CRUD completa (Crear, Consultar, Actualizar, Eliminar y Listar) de personas con persistencia local en **SQLite** mediante el patrón oficial `Contract` / `SQLiteOpenHelper` y generación dinámica de tablas (`DynamicTable`).

> **Portafolio principal:** [https://becerrallan.github.io](https://becerrallan.github.io)

---

## Capturas / Demo

![Registro de personas en el emulador Android](docs/screenshots/main.png)

![Listado dinámico de personas y confirmación Toast](docs/screenshots/listado.png)

### Flujo de Pantallas y Persistencia

```mermaid
flowchart LR
    A["MainActivity (activity_main.xml)\nFormulario Material 3\nID · Nombre · Apellido\nCrear · Consultar · Actualizar · Eliminar"] -->|Intent| B["Listado (activity_listado.xml)\nDynamicTable en TableLayout\nOrdenado por Apellido ASC\nAjuste WindowInsets"]
    A <-->|ContentValues / Cursor| C[("SQLite: ejemplo.db\nFeeReaderDbHelper\nFeeReaderContract")]
    B -->|SELECT ordenado| C
```

- **Pantalla principal (`activity_main.xml`):** Tarjeta de encabezado, formulario con `TextInputLayout` (ID, Nombre y Apellido) y panel de acciones CRUD con retroalimentación mediante `Toast`.
- **Pantalla de listado (`activity_listado.xml`):** Consulta la base de datos ordenada alfabéticamente por apellido y renderiza las filas dinámicamente con `DynamicTable` (cabecera fija en `#1A2142` y filas alternas en `#FFFFFF` / `#F8F285`), mostrando estado vacío si no hay registros.

---

## Funcionalidad

- [x] Creación del proyecto Android con Gradle Kotlin DSL (`build.gradle.kts`), Material 3 y estructura base de actividades ([Commit `54bc111`](https://github.com/becerrallan/ProyectoAndroid/commit/54bc11175d5ea7466ae5fbf00709fa17763ccec9))
- [x] Capa de persistencia local en SQLite (`ejemplo.db`) implementando `FeeReaderContract` y `FeeReaderDbHelper` (`SQLiteOpenHelper`) con operaciones parametrizadas (`insert`, `query`, `update`, `delete`) en `MainActivity` ([Commit `cd3657a`](https://github.com/becerrallan/ProyectoAndroid/commit/cd3657aa5746ae64e1835f2b8fc6e886f2133cea))
- [x] Pantalla de listado (`Listado.java`) con generador de tablas `DynamicTable`, soporte de `WindowInsets` / recortes de pantalla y prueba instrumentada end-to-end del flujo CRUD (`PersonButtonsTest.java`) ([Commit `a328c1c`](https://github.com/becerrallan/ProyectoAndroid/commit/a328c1c77a902df8952ff45f936d72479f64a717))

### Estructura del Código Fuente

| Archivo | Rol |
|---|---|
| `app/src/main/java/com/example/MainActivity.java` | Controlador principal con validación de campos y operaciones `guardar`, `buscar`, `actualizar`, `eliminar` y navegación a `Listado`. |
| `app/src/main/java/com/example/Listado.java` | Actividad secundaria que consulta SQLite, maneja el estado vacío y construye la tabla dinámica respetando los `WindowInsets`. |
| `app/src/main/java/com/example/conexiondb/FeeReaderContract.java` | Contrato de esquema SQL (`CREATE TABLE` / `DROP TABLE` y nombres de columnas con `BaseColumns`). |
| `app/src/main/java/com/example/conexiondb/FeeReaderDbHelper.java` | Subclase de `SQLiteOpenHelper` encargada de crear, actualizar y degradar `ejemplo.db`. |
| `app/src/main/java/com/example/conexiondb/DynamicTable.java` | Componente reutilizable que genera cabeceras y filas estilizadas sobre un `TableLayout`. |
| `app/src/androidTest/java/com/example/PersonButtonsTest.java` | Prueba instrumentada JUnit4 que verifica Crear → Consultar → Actualizar → Listar → Regresar → Eliminar. |

---

## Tecnologías

`Java 11` | `Kotlin` | `Android SDK (minSdk 24 / targetSdk 37)` | `SQLite` | `Material Design 3` | `Gradle (Kotlin DSL)` | `JUnit 4 / Espresso`

---

## Ejecución

### Requisitos previos
- **Android Studio** (con SDK de Android y emulador o dispositivo físico con depuración USB).
- **JDK 11** o superior.

### Pasos para ejecutar localmente
```bash
# 1. Clonar el repositorio
git clone https://github.com/becerrallan/ProyectoAndroid.git
cd ProyectoAndroid

# 2. Compilar APK de depuración con Gradle Wrapper
./gradlew assembleDebug        # En Windows PowerShell: .\gradlew.bat assembleDebug

# 3. Ejecutar pruebas unitarias
./gradlew testDebugUnitTest    # En Windows PowerShell: .\gradlew.bat testDebugUnitTest

# 4. Ejecutar prueba instrumentada CRUD (con emulador o dispositivo conectado)
./gradlew connectedDebugAndroidTest
```

También se puede abrir la carpeta directamente en **Android Studio** y ejecutar la configuración **`app`** con el botón **Run (▶)**.

---

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 5 |
| Issues/PRs fusionados | 0 / 1 (PR pendiente en `docs/agrega-capturas-app`) |
| Cobertura de pruebas | Prueba instrumentada end-to-end del flujo CRUD (`PersonButtonsTest.java`) + pruebas unitarias base (`ExampleUnitTest.kt`) |
| Última actualización | 2026-12-17 |

---

## Reflexión y Aprendizajes

- **Habilidades desarrolladas:** Desarrollo nativo en Android con Java/Kotlin, persistencia relacional embebida en SQLite usando consultas parametrizadas seguras contra inyección SQL, diseño responsivo con Material 3 y `WindowInsets`, y escritura de pruebas instrumentadas de interfaz.
- **Qué funcionó bien:** Separar el contrato de la base de datos (`Contract`), el gestor del ciclo de vida (`SQLiteOpenHelper`) y el renderizador de la tabla (`DynamicTable`), además de validar el flujo CRUD completo automáticamente mediante `PersonButtonsTest`.
- **Qué se podría mejorar:** Unificar las clases duplicadas de contrato/helper (`FeedReader*` y `FeeReader*`), migrar la capa de datos hacia **Room + ViewModel** para desacoplar las consultas del hilo principal y reemplazar `TableLayout` por `RecyclerView` para escalar a miles de registros.
- **Conceptos clave aplicados de la materia:** Programación orientada a objetos en Java/Kotlin, interoperabilidad JVM, manejo de recursos con `try-with-resources` (`Cursor`), ciclo de vida de componentes Android y persistencia local estructurada.
