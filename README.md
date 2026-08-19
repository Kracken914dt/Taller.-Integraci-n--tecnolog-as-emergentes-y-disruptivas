# HolaAndroid — Aplicación Android Nativa

**Evidencia SENA**: `GA8-220501096-AA2-EV01` – Taller. Integración, tecnologías emergentes y disruptivas.  
**Desarrollado para**: Demostración práctica del proceso de creación, configuración, desarrollo y generación de APK en Android Nativo con Java.

---

## 🏛️ 1. Arquitectura del Proyecto

La aplicación utiliza la arquitectura **Android Nativa (MVC / Single Activity Architecture)** orientada a componentes simples y limpios:

- **Vista (View)**: Definida mediante diseños XML (`activity_main.xml`, `item_user.xml`) utilizando `ConstraintLayout`, `MaterialCardView`, `TextInputLayout` y `RecyclerView`.
- **Modelo (Model)**: Clase POJO Java [`User.java`](app/src/main/java/com/example/holaandroid/User.java) que encapsula las propiedades `name` y `email`.
- **Adaptador / Control (Controller)**: [`UserAdapter.java`](app/src/main/java/com/example/holaandroid/UserAdapter.java) que gestiona el renderizado de la lista dinámica e implementa el filtrado de búsqueda en tiempo real.
- **Almacenamiento Temporal (In-Memory)**: La información de los usuarios registrados se almacena estrictamente en memoria dentro de una lista Java (`List<User>`). No se requiere base de datos externa ni persistencia en disco.

> **Justificación Técnica**:  
> *"La aplicación implementa un almacenamiento temporal en memoria con fines demostrativos. Los registros ingresados permanecen disponibles mientras la aplicación se encuentra en ejecución y no son persistidos en una base de datos. Esta decisión permite mantener el alcance de la aplicación limitado al objetivo de demostrar los fundamentos del desarrollo de aplicaciones Android."*

---

## 📁 2. Orden de Carpetas y Estructura del Proyecto

```text
HolaAndroid/
├── app/
│   ├── build/
│   │   └── outputs/
│   │       └── apk/
│   │           └── debug/
│   │               └── app-debug.apk   <-- APK Generado
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/holaandroid/
│   │       │   ├── MainActivity.java
│   │       │   ├── User.java
│   │       │   └── UserAdapter.java
│   │       ├── res/
│   │       │   ├── drawable/
│   │       │   │   ├── ic_launcher_background.xml
│   │       │   │   └── ic_launcher_foreground.xml
│   │       │   ├── layout/
│   │       │   │   ├── activity_main.xml
│   │       │   │   └── item_user.xml
│   │       │   ├── mipmap-anydpi-v26/
│   │       │   │   ├── ic_launcher.xml
│   │       │   │   └── ic_launcher_round.xml
│   │       │   └── values/
│   │       │       ├── colors.xml
│   │       │       ├── strings.xml
│   │       │       └── themes.xml
│   │       └── AndroidManifest.xml
│   └── build.gradle
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── .env
├── .env.example
├── .gitignore
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties
├── settings.gradle
└── README.md
```

---

## 🛠️ 3. Tecnologías y Versiones

| Tecnología / Herramienta | Versión | Descripción |
| :--- | :--- | :--- |
| **Lenguaje** | **Java 17** (LTS) | Lenguaje nativo de desarrollo |
| **Plataforma SDK** | **Android 14 (API 34)** | `compileSdk 34`, `targetSdk 34` |
| **Soporte Mínimo** | **Android 7.0 (API 24)** | `minSdk 24` |
| **Android Gradle Plugin (AGP)** | `8.2.2` | Plugin de compilación Android |
| **Gradle Wrapper** | `8.2` | Herramienta de automatización de build |
| **AndroidX AppCompat** | `1.6.1` | Componentes de compatibilidad |
| **Google Material Components** | `1.11.0` | UI Material Design (Cards, Inputs, Buttons) |
| **ConstraintLayout** | `2.1.4` | Layout responsivo y flexible |

---

## 📦 4. Ubicación del APK

El ejecutable listo para instalar se encuentra compilado en la siguiente ruta del proyecto:

```text
app/build/outputs/apk/debug/app-debug.apk
```

- **Nombre del archivo**: `app-debug.apk`
- **Tipo**: APK Debug (Firmado con clave de depuración estándar de Android)
- **Tamaño aproximado**: `~5.6 MB`

---

## 🚀 5. Cómo Compilar y Ejecutar

### Opción A: Desde Android Studio
1. Abre **Android Studio**.
2. Selecciona **File > Open...** y abre la carpeta raíz del proyecto.
3. Espera a que **Gradle Sync** complete la sincronización.
4. Conecta tu dispositivo Android mediante USB (con Depuración USB activa) o inicia un **Emulador Android**.
5. Presiona el botón verde **Run 'app'** (`Shift + F10`).

### Opción B: Compilación por Línea de Comandos (CLI)
Para generar o recompilar el archivo APK desde la consola:

- **Windows (CMD / PowerShell)**:
  ```powershell
  .\gradlew.bat assembleDebug
  ```

- **Linux / macOS**:
  ```bash
  ./gradlew assembleDebug
  ```

### Opción C: Instalación Directa mediante ADB
Si tienes el SDK de Android configurado en tus variables de entorno y un dispositivo o emulador conectado:

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```
