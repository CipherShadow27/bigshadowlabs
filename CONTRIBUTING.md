# Contribuir — BigShadow Labs Web

Gracias por tu interés en colaborar con BigShadow Labs. Esta página es la carta de presentación del proyecto, así que cada cambio debe mantenerla clara, corporativa y rastreable. Las reglas siguientes son las mismas que rigen SCS_App, adaptadas a la web.

## Principios

1. **Lógica antes que código.** Primero se plantea qué se quiere cambiar y por qué, y después se escribe el cambio. Un cambio sin motivo claro no se sube.
2. **Cambios pequeños y localizados.** La arquitectura es modular: un cambio debe tocar solo el módulo que le corresponde, sin duplicar código ni assets en otro lugar.
3. **Documentación el mismo día.** Todo avance actualiza `docs/changelog.md`, `docs/devlog.md` y `docs/roadmap.md` en el mismo commit. Si algo se rompe después, la documentación permite saber en qué cambio empezó el problema y no arrastrarlo a versiones futuras.
4. **Sin secretos.** Nunca se suben claves, contraseñas, tokens ni datos personales. Este repositorio es público y la página no necesita ningún secreto para funcionar.

## Flujo de trabajo

- Este repositorio se actualiza desde la web de GitHub, separado del entorno de desarrollo de SCS_App, para no mezclar la página pública con la aplicación de escritorio.
- Antes de subir, revisa el cambio en escritorio y en móvil: la página debe leerse bien en ambos.
- El mensaje de commit describe el cambio y su motivo, por ejemplo: `Migracion web a bigshadowlabs.pages.dev y actualizacion de enlaces`.
- Al subir a la rama principal, Cloudflare Pages despliega el sitio automáticamente. Después del despliegue se valida que https://bigshadowlabs.pages.dev/ cargue correctamente.

## Licencia y assets

El código puede revisarse y estudiarse con fines personales o educativos. Los logos, imágenes, lore y gráficos son contenido original de BigShadow Labs y no pueden copiarse ni redistribuirse sin permiso escrito. Para colaboración oficial o uso comercial: bigshadow.projectdev@gmail.com

---
BigShadow Labs · TrinityOX — Protegiendo la manada con garras digitales.
