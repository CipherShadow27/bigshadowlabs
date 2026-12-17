# Arquitectura — BigShadow Labs Web

## Para quien apenas inicia

Esta página es la presentación oficial de BigShadow Labs. No se instala nada y no pide registro: el visitante entra, conoce TrinityOX y entiende qué hace el proyecto. Por dentro es un sitio estático, es decir, archivos que el navegador lee directamente, sin un servidor que procese datos ni una base de datos detrás. Eso lo hace rápido, seguro y fácil de mantener.

## Para profesionales

Sitio estático en HTML, CSS y JavaScript, sin backend ni dependencias de servidor. Despliegue continuo desde este repositorio mediante Cloudflare Pages: cada commit en la rama principal publica una nueva versión, con historial completo y reversión inmediata volviendo a un commit anterior. La superficie de ataque es mínima porque no hay formularios con datos sensibles, sesiones ni secretos en el cliente.

## Principios

La arquitectura está pensada como un sistema operativo web:

- **Núcleo estable.** La estructura base no cambia con cada ajuste visual.
- **Módulos intercambiables.** Cada sección se puede modificar sin tocar las demás.
- **Señales reutilizables.** Los elementos comunes se definen una vez y se reutilizan, sin duplicación.
- **Cambios localizados y seguros.** Todo cambio futuro se hace en su módulo, se valida y queda registrado el mismo día en la documentación.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `index.html` | Página principal y punto de entrada del sitio |
| `assets/` | Imágenes, logos y recursos visuales originales |
| `core/` | Núcleo estable del sitio |
| `modules/` | Módulos y secciones intercambiables |
| `ui/` | Interfaz y presentación visual |
| `docs/` | Esta documentación |
| `README.md` | Presentación bilingüe y licencia |
| `CONTRIBUTING.md` | Reglas de colaboración |
| `LICENSE` | Términos de uso del proyecto |

## Secciones del sitio

- **GENESIS** — origen e identidad de BigShadow Labs.
- **TRINITYOX** — la inteligencia colectiva: PrimeNodeX (lógica y guía), XentinelX (observación y datos) y CypherX (defensa y seguridad). Una sola mente, tres vistas.
- **PROTOCOL-ALFA** — principios de trabajo del proyecto.

## Despliegue

1. El cambio se sube a este repositorio desde la web de GitHub.
2. Cloudflare Pages detecta el commit y publica el sitio en https://bigshadowlabs.pages.dev/
3. Se valida en vivo que la página cargue y que el cambio se vea como se planteó.
4. Changelog, devlog y roadmap se actualizan en el mismo commit.

La web y SCS_App son dos cosas distintas y se mantienen separadas a propósito: la página presenta el proyecto y la aplicación de escritorio lo ejecuta. Comparten identidad y estándar de documentación, no código ni entorno de trabajo.

## Validación antes de publicar

- La página carga en escritorio y en móvil sin errores visibles.
- Los enlaces oficiales apuntan a https://bigshadowlabs.pages.dev/
- Ningún archivo contiene claves, contraseñas ni datos personales.
- La documentación del día quedó actualizada en el mismo commit.

---
BigShadow Labs · TrinityOX — Protegiendo la manada con garras digitales.
