# Puesta en marcha

1. Guarda una copia de tu index.html actual. Sube el nuevo a Neocities.
2. Crea en GitHub un repositorio **público** y sube el contenido de esta carpeta (incluidas `.github` y `docs`).
3. Settings > Pages: "Deploy from a branch", rama `main`, carpeta `/docs`.
4. Settings > Secrets and variables > Actions:
   - Variable `SITE_URL`: `https://TUSITIO.neocities.org`
   - Secreto `ADMIN_PASSWORD`: la contraseña de organizador de la web.
   - Secreto `NEOCITIES_KEY`: en Neocities, ajustes del sitio > API key.
   - Secreto `FB_TOKEN`: token de **página** de larga duración.
   - Secreto `ANTHROPIC_API_KEY`: de platform.claude.com (de pago por uso).
5. Actions > "Automatizar web" > Run workflow. Revisa el registro.

Nunca escribas contraseñas ni tokens dentro de los archivos.

## Uso diario
- Se ejecuta cada mañana. Los borradores aparecen en la web al entrar como organizador.
- Al guardar un borrador se publica. Su página para compartir sale en la siguiente ejecución (o lánzala a mano).
- El resumen del finde está en `TUSITIO.neocities.org/finde.html`.

## Avisos
- GitHub puede desactivar tareas programadas en repositorios sin actividad durante 60 días; se reactivan desde Actions.
- Los borradores no se muestran al público, pero tus reglas de lectura de Firestore permitirían verlos por la API.
