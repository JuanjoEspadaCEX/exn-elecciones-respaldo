# Respaldo electoral de Extremadura Noticias

Copia estática independiente para emergencias. Contiene exclusivamente gráficos, recursos visuales y datos electorales públicos. No requiere Vercel, Cloudflare ni Supabase para mostrarse.

**Estado actual: SIMULACRO 18N. Datos de prueba, no resultados reales del 29N.**

La copia no se actualiza automáticamente. La hora de corte se muestra siempre en la página. `status.json` identifica las versiones de ambas cámaras y el SHA-256 del HTML.

Para publicar datos reales, generar el paquete validado desde el proyecto privado con `node scripts/export-emergency.mjs --site-folder <carpeta>` y sustituir juntos `index.html` y `status.json` en un mismo commit. El exportador rechaza datos de otra convocatoria o cámaras incompletas. No introducir claves, credenciales ni código del panel en este repositorio público.

Activar el iframe de respaldo en la web solo cuando exista una copia real del 29N verificada, indicando su hora de corte. Para volver al directo, restaurar el iframe habitual.
