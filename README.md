# Red Anáhuac · Censos comunitarios

Aplicación Flutter para levantar el Censo Juventud y Familia Misionera (JFM) y el Diagnóstico Comunitario (CONEVAL), guardar avances en Firestore (con caché local activo) y consultar reportes desde una vista administrativa adaptable a móvil y web.

## Funciones

- Acceso institucional con Firebase Authentication y recuperación automática de la sesión.
- Permisos de cuestionarios por perfil (`AMBAS`, `SOLO_JFM` o `SOLO_CONEVAL`).
- Captura y edición de borradores y encuestas completas con caché local habilitado.
- Fichas JFM (5 pasos) y CONEVAL (8 pasos, integrantes del hogar y firma digital) con búsqueda por sede, comunidad y texto sin acentos.
- Panel administrativo con indicadores KPI, filtros combinados y detalle de cada hogar.
- Reglas de seguridad del lado del servidor en `firestore.rules`.

## Requisitos previos

- **Flutter SDK** `3.x` (con **Dart SDK** `^3.13.0` incluido). Verifica tu instalación con `flutter doctor`.
- **Google Chrome** (para ejecutar y probar rápidamente la versión web/escritorio) o un emulador/dispositivo físico Android/iOS.
- Conexión a internet para autenticar cuentas nuevas y sincronizar con Firebase.

## Instalación y ejecución paso a paso

1. **Clonar el repositorio y entrar a la carpeta de la aplicación:**

```powershell
git clone https://github.com/pai-santiago/Examen-Programacion-moviles-.git
cd Examen-Programacion-moviles-/proyecto_movil
```

2. **Descargar las dependencias de Flutter:**

```powershell
flutter pub get
```

3. **Ejecutar la aplicación:**

En navegador web (Chrome):

```powershell
flutter run -d chrome
```

En un dispositivo o emulador conectado (Android / iOS / Windows):

```powershell
flutter devices
flutter run -d <id_del_dispositivo>
```

4. **Generar compilación de producción (opcional):**

```powershell
# Sitio web (generado en build/web)
flutter build web

# Instalador Android APK (generado en build/app/outputs/flutter-apk/)
flutter build apk --release
```

## Configuración de cuentas y acceso

La configuración de conexión al proyecto de Firebase (`familia-misionera-y-coneval-pr`) ya está incluida en `lib/firebase_options.dart`, por lo que **no se requiere configurar claves adicionales para correr el proyecto**.

- Para iniciar sesión, ingresa un usuario o correo registrado en **Firebase Authentication** (si escribes solo el identificador sin `@`, la app agrega `@anahuac.mx` automáticamente).
- Al iniciar sesión por primera vez, el sistema crea su perfil en `users/{uid}` con rol `enumerator` y permiso `AMBAS`.
- Para probar la vista de **Administrador (`AdminJfmScreen`)**, ingresa con una cuenta cuyo documento en `users/{uid}` tenga el campo `rol: "admin"`.

## Seguridad y almacenamiento

El acceso a los datos está protegido en el servidor mediante `firestore.rules`: cada encuestador únicamente puede crear, leer, actualizar o eliminar sus propias encuestas (`encuestador_id == request.auth.uid`), mientras que el rol `admin` puede consultar el total de registros para los reportes.

En `lib/main.dart` está habilitada la caché local ilimitada de Firestore (`persistenceEnabled: true`), permitiendo conservar la sesión abierta y consultar encuestas previamente cargadas aun sin conexión.
