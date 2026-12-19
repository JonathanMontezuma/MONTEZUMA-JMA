# JMA Montezuma

App de ventas offline (sin internet). Datos guardados en el teléfono.

## Pantallas
- **Login**: "JMA Montezuma" al centro, Usuario, Contraseña, "Iniciar sesión".
- **Registro**: el primer usuario que se registra queda como administrador.
  Si ya existe un admin, el nuevo registro queda pendiente hasta que el admin lo apruebe.
- **Caja**: Nuevo pedido, Agregar gasto, Historial de actividad, Resumen de caja.
- **Artículos**: agregar/eliminar artículos con precio.
- **Pedidos**: lista de pedidos guardados.
- **Personal** (solo admin): registrar vendedores con usuario y contraseña, aprobar pendientes, eliminar.

## Compilar el APK (servicio externo)
1. Sube esta carpeta a un servicio de build de Capacitor (o a GitHub y usa un workflow).
2. Instala dependencias: `npm install`
3. Agrega la plataforma Android si no está: `npx cap add android`
4. Sincroniza: `npx cap sync android`
5. Genera el APK: `cd android && ./gradlew assembleDebug`
   El APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Notas
- No requiere internet. Todo se guarda en localStorage del WebView.
- Para publicar en Play Store necesitarás firmar el APK/AAB con tu keystore.
