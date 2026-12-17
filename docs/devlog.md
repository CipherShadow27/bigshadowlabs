# Devlog — BigShadow Labs Web

Registro de decisiones y del por qué de cada una. El changelog dice qué cambió; este documento dice por qué se decidió así, para que el razonamiento no se pierda.

## 2026-12-17 — Un solo nombre para todo BigShadow Labs

La página vivía bajo un nombre distinto al del proyecto. Se decidió unificarla como **bigshadowlabs.pages.dev** para que la dirección, el repositorio y la marca digan lo mismo: se ve profesional, es fácil de recordar y sirve como carta de presentación de la futura empresa mientras llega el dominio propio.

En Cloudflare Pages el subdominio no se renombra: se crea un proyecto nuevo con el nombre deseado. Así se hizo, validando primero que el sitio nuevo cargara antes de tocar cualquier enlace. La dirección anterior queda viva como respaldo durante la migración; borrarla antes de validar habría dejado sin página a quien tuviera el enlace viejo.

## 2026-12-17 — Documentación con el mismo estándar que SCS

Se adoptó para la web la misma estructura de documentación de SCS_App y la misma regla de cierre diario: changelog, devlog y roadmap actualizados en el mismo commit. El motivo es evitar el error de arrastrar un problema durante meses sin saber en qué cambio empezó: con la documentación al día, cualquier falla se rastrea hasta su commit de origen.

La web se actualiza desde la web de GitHub y SCS_App desde su entorno de desarrollo. Separar ambos flujos evita mezclar la página pública con la aplicación y mantiene cada repositorio con una sola responsabilidad.

## Decisión permanente — Sitio estático sin backend

La página no necesita cuentas, formularios sensibles ni datos de usuarios. Mantenerla estática elimina el servidor que mantener, la base de datos que proteger y los secretos que custodiar. Si algún día se necesita una función dinámica, se planteará primero la lógica y su necesidad real antes de agregar infraestructura.

---
BigShadow Labs · TrinityOX — Protegiendo la manada con garras digitales.
