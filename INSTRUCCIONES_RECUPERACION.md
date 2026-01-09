# 🔧 Instrucciones de Recuperación - Diario Espiritual

## ¿Qué ha pasado?
Hoy la aplicación dejó de funcionar correctamente. Probablemente Firebase (el servicio en la nube) tiene problemas.

## ✅ Lo bueno: TUS DATOS ESTÁN SEGUROS
He añadido un sistema de respaldo automático:

- ✓ Tus meditaciones se guardan localmente en el navegador (localStorage)
- ✓ Si Firebase funciona, sincroniza automáticamente
- ✓ Si Firebase falla, sigue guardando localmente sin perder datos

## 📱 Cómo usar la app ahora

### Opción 1: SIN Autenticación (Más rápido)
1. Abre: `http://127.0.0.1:5500/meditacionesAPP.html`
2. Carga automáticamente tus meditaciones guardadas
3. Puedes grabar/escribir nuevas meditaciones
4. **IMPORTANTE**: No cierres la sesión (esto borrará los datos locales)

### Opción 2: CON Autenticación (Si Firebase se recupera)
1. Abre la app normalmente
2. Inicia sesión con tu email/contraseña o Google
3. Se sincronizarán automáticamente con la nube

## 🆘 Si aún no ves tus datos

### Paso 1: Verificar el navegador correcto
Asegúrate de abrir en el **mismo navegador y en la misma computadora** donde guardaste los datos.

### Paso 2: Limpiar caché (si nada funciona)
1. Abre DevTools: `F12`
2. Click derecho en el botón refrescar → "Vaciar caché y descargar"
3. Recarga la página

### Paso 3: Exportar datos como respaldo
Desde la pestaña "Exportar":
- **Descargar JSON** = mejor opción para recuperar después
- **Descargar TXT** = para leer en cualquier aplicación
- **Descargar CSV** = para Excel

## 📊 Datos guardados localmente
Los datos se guardan en: `localStorage.meditation_entries`
Puedes verlos en DevTools (F12 → Application → Local Storage)

## 🔗 Verificar estado de Firebase
Si quieres comprobar si Firebase está activo:
1. Abre DevTools (F12)
2. Ve a Console
3. Busca mensajes de error de Firebase

## 💡 Próximos pasos recomendados

### Ahora mismo (urgente):
```
1. Exporta tus datos como JSON (pestaña Exportar)
2. Guarda el archivo en un lugar seguro (Dropbox, Google Drive, etc.)
```

### Cuando funcione Firebase:
```
1. Inicia sesión en la app
2. Importa el JSON exportado (pestaña Exportar → Importar)
3. Todo se sincronizará a la nube automáticamente
```

## ⚙️ Cambios técnicos realizados

Se han añadido las siguientes mejoras:
- ✅ Sistema de respaldo con localStorage
- ✅ Sincronización automática cuando hay conexión
- ✅ Fallback automático si Firebase falla
- ✅ Mensajes de estado (⚠️ indica si usa almacenamiento local)

## 📞 Troubleshooting rápido

| Problema | Solución |
|----------|----------|
| Datos desaparecieron | Recarga la página, pueden estar en localStorage |
| No puedo grabar voz | Comprueba permisos del navegador (micrófono) |
| La app no carga | Verifica que el servidor local (127.0.0.1:5500) está activo |
| Firebase no conecta | Usa la app localmente, los datos se sincronizarán después |

---

**Última actualización:** 7 de enero de 2026
**Estado:** ✅ App funcional con respaldo local
