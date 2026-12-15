# Guía Sin Código para Obtener tu .APK y .AAB — PlayStore AssetForge Studio

## 1. Datos oficiales configurados
- **Nombre de la App:** PlayStore AssetForge Studio
- **Identificador (Package ID):** `com.zercam.auditoriadeappexis`
- **Versión:** `1.0.0` (Código interno: `1`)
- **Android Target SDK:** API 35 (compatible con Google Play)
- **Política de Privacidad:** Pendiente de completar antes de publicar en Play Console

## 2. Cómo obtener tus archivos .APK y .AAB automáticamente en la nube (sin instalar nada)
1. Envía este proyecto a GitHub desde ZERCAM-25 Studio (o sube el archivo `.zip` a un repositorio nuevo en GitHub).
2. En GitHub, entra a la pestaña **Actions** de tu repositorio.
3. Verás ejecutándose el flujo **Compilar Android APK y AAB (ZERCAM-25)** de forma automática.
4. Al terminar (3–5 minutos), baja hasta la sección **Artifacts** y descarga:
   - **app-android-apk** → archivo `.apk` listo para probar directamente en tu teléfono Android.
   - **app-google-play-aab** → archivo `.aab` (Android App Bundle) listo para subir a Google Play Console.

## 3. Firma digital para publicación pública en Google Play
Para producción en Google Play Console, añade tus 4 secretos en GitHub (**Settings → Secrets → Actions**):
- `ANDROID_KEYSTORE_PATH`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.
Google Play App Signing protegerá tu llave automáticamente.
