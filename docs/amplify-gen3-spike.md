# Spike de AWS Amplify Gen 3

**Estado:** propuesta · **Rama:** `chore/amplify-gen3-spike` · **Fecha:** 2026-12-13

## Objetivo

Decidir con datos si fitnerd puede migrar por etapas a AWS Amplify Gen 3 (relanzado el 30 de noviembre de 2026) para consolidar en AWS y bajar el coste actual (unos 10-11 USD al mes de la instancia EC2) a casi cero con el plan Basic ($0).

El resultado es una ADR en `docs/sdd/decisions/` con una decisión de ir o no ir por etapa. La ADR pasa a «Aceptada» solo con la aprobación explícita del usuario.

## Restricciones

- Pagar un plan de Amplify (Pro, 20 USD al mes, o superior) **no es una opción**. Si el plan Basic no se sostiene, la respuesta es quedarse en EC2.
- Forzar el restablecimiento de contraseña de todos los usuarios es aceptable.
- Los usuarios de Google Sign-In no deben perder su cuenta ni duplicarla.
- El spike no toca producción ni este repositorio más allá de este documento y la ADR. Los experimentos viven en una app de Amplify aparte, en una cuenta de AWS de pruebas.

## Qué sabemos y qué no (documentación oficial, 2026-12-13)

**Confirmado:**
- Hosting de SPA con Vite, SSR, vistas previas, reversión en un paso y dominios propios (hasta 100 por app, sin comodines, solo hacia entornos de Amplify).
- PostgreSQL 17 gestionado con `vector` (pgvector 0.8.x), `pg_trgm`, `unaccent`, `fuzzystrmatch` y `citext`. No permite `pg_cron`, `dblink` ni `postgres_fdw`.
- Better Auth gestionado: correo y contraseña, Google y otros proveedores sociales, OAuth 2.0/OIDC propio, SMTP propio para correos, `trustedOrigins` para un frontend en otro dominio.
- Funciones Lambda de Node en la cuenta propia, con URL de función y programación con EventBridge.
- Plan Basic: 2 backends, 2 entornos por app, 1 GiB de base de datos por rama, sin recuperación a un punto en el tiempo.

**No documentado (lo que cubre el spike):**
- Si hace falta una acción para que el backend de Basic no se pause tras 7 días sin uso («una petición no lo reanuda»).
- Si Better Auth vincula a un usuario importado con su cuenta de Google por correo verificado.
- Importar usuarios sin contraseña, o importar hashes de contraseña.
- Verificar tokens de Amplify desde fuera (no hay JWKS documentado).
- Versión de runtime, tiempo máximo y memoria de las Lambda, y acceso a Redis (no se menciona).
- Hospedar un backend en Python o en contenedor (no se menciona).

## Preguntas del spike

Cada una termina en PASA o FALLA, con evidencia (comando, salida y fecha) en la tabla de resultados.

| # | Pregunta | Criterio de éxito | Fallo implica |
|---|---|---|---|
| Q1 | ¿Un ping periódico (GitHub Actions con cron o EventBridge) evita la pausa de 7 días del plan Basic? | Tras 8 días o más con solo el ping, el backend sigue activo y responde. | Sin solución gratuita: no hay migración de base de datos ni de auth a Basic. |
| Q2 | ¿Se cargan `foods`, `catalog_foods` y `chunks` (con `vector`) con `\copy`, y se construyen los índices HNSW dentro de 1 GiB? | Carga completa, índices creados y una búsqueda de ejemplo devuelve resultados. | La base de datos no cabe en Basic. |
| Q3 | ¿Better Auth vincula un usuario importado con su correo a un inicio de sesión de Google, sin crear un duplicado? | El mismo correo entra con Google y conserva el mismo id. | Habría que migrar los usuarios de Google a mano o aceptar cuentas nuevas. |
| Q4 | ¿Se pueden crear usuarios sin contraseña (los de solo Google) por una vía documentada? | Usuario creado sin contraseña, y puede entrar con Google. | Los usuarios de solo Google tendrían que registrarse de nuevo. |
| Q5 | ¿Las Lambda cumplen la latencia (arranque en frío y conexión a Postgres) y qué runtime, tiempo máximo y memoria dan? | Arranque en frío y conexión por debajo de unos 3 s; valores anotados. | La reescritura del backend en Lambda no es viable tal cual. |
| Q6 | ¿La SPA de Vite funciona en un dominio propio, con `trustedOrigins` y el inicio de sesión con Google desde ese dominio? | Compila, sirve y inicia sesión en un dominio de pruebas. | La Etapa 1 (frontend) no es viable. |

Q1 es la más lenta: arranca primero y corre en paralelo con el resto.

## Etapas candidatas (se confirman o descartan con los resultados)

0. **Spike** (este documento).
1. **Frontend en Amplify Hosting.** Solo cambia el alojamiento; Flask y Supabase siguen igual. Marcha atrás: cambio de DNS.
2. **Reescribir el backend en Node sobre Lambda**, todavía contra Supabase y con el JWT actual, por áreas y con las dos pilas en paralelo. Aquí desaparece la instancia EC2.
3. **Corte único de base de datos y auth** a Amplify, con restablecimiento forzado de contraseñas y la migración de usuarios de Google.
4. **Retirada** de EC2, Redis, Caddy y Supabase.

Mover auth y base de datos antes del backend se descarta: Flask quedaría acoplado a Amplify sin soporte documentado (tokens sin JWKS, conexión a Postgres con credenciales de AWS y sin RLS) y el coste de EC2 no bajaría.

## Requisitos previos de Google

El flujo actual usa Google Identity Services (token de ID verificado en Flask, vinculado por correo verificado). Better Auth usa el flujo de redirección OAuth. Antes de la Etapa 3 hay que añadir URIs de redirección y orígenes autorizados al cliente OAuth y, si sigue en modo de pruebas, publicar la pantalla de consentimiento.

## Entorno del spike

- AWS CLI v2 con el subcomando `aws amplifygen3` y Node.js 24 o superior (requisitos de la documentación).
- La cuenta de AWS de pruebas se anota fuera del repositorio.
- Nada de secretos, claves ni identificadores de cuenta en este repositorio.

## Resultados

| # | Resultado | Evidencia | Fecha |
|---|---|---|---|
| Q1 | en curso | Ver «Q1: método y bitácora» | 2026-12-13 |
| Q2 | pendiente | | |
| Q3 | pendiente | | |
| Q4 | pendiente | | |
| Q5 | pendiente | | |
| Q6 | pendiente | | |

## Q1: método y bitácora

**Hallazgo (2026-12-13):** `aws amplifygen3 app get --app <app>` devuelve `Backend.DatabaseUsage.LastUsedAt`, redondeado a la hora. Es muy probable que sea lo que mide la regla de los 7 días, así que se puede probar qué tipo de petición cuenta sin esperar 8 días.

**Apps de prueba** (región `us-east-1`, plan Basic, entorno `production`, una migración con la tabla `public.ping`):

| App | Papel |
|---|---|
| `spike-ping` | Recibe peticiones periódicas |
| `spike-control` | No recibe ninguna: sirve para ver si la pausa llega de verdad |

Ambas se desplegaron el 2026-12-13 hacia las 16:58-17:00 (hora local, UTC-6), en una carpeta temporal fuera del repositorio.

**Pruebas por franja horaria** (una sola clase de petición por franja, para distinguir cuál mueve `LastUsedAt`):
1. `GET /health` del backend, sin credenciales.
2. Petición a la Data API con la clave publicable (devuelve 401 mientras la tabla no tenga permisos para el rol anónimo).
3. Petición a la Data API que sí devuelva datos (requiere permisos o un usuario).
4. `aws amplifygen3 db query`, que usa credenciales de AWS.

**Después:** una vez que se sepa qué petición cuenta, se programa un ping periódico (GitHub Actions con cron o EventBridge) y se deja correr hasta pasar los 7 días.

**Bitácora:**
- 2026-12-13 17:02: `/health` y una petición con la clave publicable (401) en `spike-ping`. La franja de las 17:00 ya contenía el despliegue, así que no distingue nada. Siguiente comprobación a partir de las 18:00.

- 2026-12-13 21:06: ambas apps seguían en `17:15` (casi 4 h sin actividad). La granularidad de `LastUsedAt` es de 5 minutos, no de una hora.
- 2026-12-13 21:07: un solo `GET /health` del backend de `spike-ping`. A las 21:10 `LastUsedAt` pasó a `21:10`; `spike-control` siguió en `17:15`.
- 2026-12-13 21:11: solo `aws amplifygen3 backend info` sobre `spike-control` (sin `/health`): `LastUsedAt` no se movió en 8 minutos. Consultar `app get` y `backend info` no cuenta como uso.
- 2026-12-13 21:19: un `GET /health` a `spike-control`: `LastUsedAt` pasó a `21:20`.

**Conclusión provisional:** `GET https://<app>.backend.amplify.app/health`, sin credenciales, cuenta como uso del backend. Un ping periódico gratuito a ese endpoint es el candidato. Falta confirmar que evita la pausa de 7 días, que es lo que decide Q1.

**Contaminación del control:** `spike-control` recibió un `/health` a las 21:20 del 2026-12-13, así que su cuenta de 7 días empieza ahí (pausa esperada hacia el 2026-12-20 21:20 si la regla es la documentada). `spike-ping` recibirá el ping periódico.

- 2026-12-13 21:35 (hora local; 03:35 UTC del 14): repositorio privado `noobpingui/amplify-keepalive-spike` con un workflow de GitHub Actions (`cron: "17 */12 * * *"` y ejecución manual) que hace `GET https://spike-ping.backend.amplify.app/health` y falla si no responde 200. Primera ejecución manual: HTTP 200 en 3,96 s (arranque en frío tras estar inactivo, dato útil para Q5). Solo pinguea `spike-ping`; `spike-control` no recibe nada.

**Qué se espera:** hacia el 2026-12-20 hay que comparar `Backend.Status` de ambas apps (`aws amplifygen3 app get`). Si `spike-control` está `PAUSED` y `spike-ping` sigue `READY`, Q1 PASA. Si las dos se pausan, FALLA (y no hay migración a Basic). Si ninguna se pausa, la regla documentada no se aplica como dice y se anota igual.

**Limpieza al terminar el spike:** borrar el repositorio, y `aws amplifygen3 app delete --app spike-ping --yes` y lo mismo con `spike-control`.

## Fuentes

- https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html
- https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/
- https://aws.amazon.com/amplify/pricing/
- https://docs.amplify.aws/reference/maintenance-policy/
- https://github.com/aws-amplifygen3/amplifygen3/tree/main/roadmap
