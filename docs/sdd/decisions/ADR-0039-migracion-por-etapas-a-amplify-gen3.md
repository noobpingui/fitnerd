# ADR-0039: Migración por etapas a AWS Amplify Gen 3: ir o no ir en cada etapa según el spike

- **Estado:** Propuesta (borrador) · 2026-12-14. **Q1 no concluyente** (el control se movió; releer el 2026-12-27). No se acepta hasta que lo apruebe el usuario de forma explícita (Art. P5).
- **Decidido por:** la sesión principal lo propone con los datos del spike (`docs/amplify-gen3-spike.md`, rama `chore/amplify-gen3-spike`); lo acepta o rechaza el usuario.

## Contexto
Hoy fitnerd cuesta unos 10-11 USD al mes por la instancia EC2 (Flask, Caddy y Redis), más Vercel (frontend) y Supabase (Postgres con pgvector). El objetivo es consolidar en AWS y llevar ese coste a casi cero con el plan **Basic gratuito** de Amplify Gen 3 (relanzado el 30 de noviembre de 2026). **Pagar un plan de Amplify no es una opción.** El backend se reescribirá en Node.js más adelante, y la base de datos no se migrará hasta entonces.

Límites del plan Basic que condicionan todo: 2 backends, 2 entornos por app, 1 GiB de base de datos por rama, sin recuperación en un punto del tiempo (PITR), PostgreSQL que se apaga a los 5 minutos sin uso y backend que **se pausa tras 7 días sin uso** (una petición no lo despierta; hay que reanudarlo con `backend resume`).

El spike probó seis preguntas en dos apps desechables (`spike-ping` y `spike-control`, en us-east-1). Detalle, método y cifras en `docs/amplify-gen3-spike.md`.

## Resultados del spike

| Pregunta | Resultado | Lo que importa |
|---|---|---|
| Q1: ¿un ping evita la pausa de 7 días? | **No concluyente** (releer el 2026-12-27) | `GET <backend>/health` mueve `LastUsedAt`; `spike-ping` sigue `READY` tras 7 días con un ping cada 12 h (13 ejecuciones del cron, sin fallos). Pero `spike-control` también sigue `READY`: su `Last used` pasó al 2026-12-20 02:45 por algo no identificado, así que no llegó a estar 7 días sin uso y no sirve de control. Pausa esperada hacia el 2026-12-27 02:45 |
| Q2: datos y pgvector | Pasa | Esquema, carga con `\copy`, HNSW y consultas de vecino más cercano idénticas a las locales; 123 MB para foods, catalog_foods, videos y transcript_chunks |
| Q3: Google sin duplicar usuario | Pasa | Con `accountLinking` y `trustedProviders: ["google"]`, el mismo correo entra al usuario existente (mismo id) |
| Q4: usuarios sin contraseña | Pasa | `admin.createUser` sin contraseña y con correo verificado; Google entra a esa cuenta; el correo de restablecimiento llega con el enlace correcto. Los hashes no se pueden importar |
| Q5: Lambda con Node | Pasa con reservas | Arranque en frío de la llamada completa ≈ 2,7 s, peor caso 3,2 s (supera el criterio de «unos 3 s»), en caliente 90-130 ms; consulta HNSW 6-12 ms; salida a Voyage, Anthropic y Resend sin VPC; Redis no se probó |
| Q6: SPA con Google | Pasa en lo esencial | Una SPA en `*.amplify.app` inició sesión con Google contra el backend, con la cookie funcionando entre ambos dominios. Dominio propio y `trustedOrigins` sin probar por decisión del usuario |

## Decisión propuesta: ir o no ir por etapa

| Etapa | Qué | Propuesta | Condiciones |
|---|---|---|---|
| 1 | Frontend de Vercel a Amplify Hosting | **Ir** | Cambio de DNS como vuelta atrás. Probar el dominio propio y Google con el frontend real (Q6 no lo cubrió) |
| 2 | Reescribir el backend en Node sobre Lambda, aún contra Supabase y el JWT actual, por áreas y en paralelo | **Ir, con condiciones** | Falta probar cómo se expone la Lambda (Function URL o API Gateway), y la conexión Lambda a Supabase. Sustituir el límite de ritmo en Redis (p. ej. un contador en Postgres). El peor caso de 3,2 s en la primera petición tras un rato sin tráfico es asumible para el coach, no para pantallas simples |
| 3 | Un solo corte de base de datos y autenticación a Amplify (restablecimiento forzado de contraseñas, vinculación de usuarios de Google) | **Pendiente de Q1** (no concluyente) | Solo si Q1 pasa. Además: medir el tamaño real de la base de producción frente al 1 GiB, definir copias de seguridad propias (no hay PITR), probar un `pg_dump` completo y la búsqueda híbrida RRF, y crear los entornos con solo 2 por app |
| 4 | Apagar EC2, Redis, Caddy y Supabase | **Pendiente de Q1** | Tras la etapa 3 y un periodo de observación |

**Si Q1 falla** (los dos backends se pausan aunque uno reciba el ping): las etapas 3 y 4 pasan a **no ir** con coste cero, y quedan 1 y 2, que no dependen del backend de Amplify. Habría que decidir entonces si se mantiene Supabase o se replantea.

## Consecuencias
- El ahorro real llega en la etapa 2 (se apaga EC2), no en la 1. Supabase seguiría costando lo que cueste hasta la etapa 3.
- Mantener vivo el backend de Amplify exige un ping programado; es una dependencia operativa nueva (GitHub Actions o una regla de EventBridge).
- Los usuarios de correo y contraseña tendrán que restablecer la contraseña en la etapa 3. Los de solo Google no notarán nada.
- Los correos del restablecimiento saldrían de `mail.amplify.app` con la plantilla de Amplify; enviarlos desde `fitnerd.betofallas.dev` exige un SMTP propio (`platform.customEmail.smtp`, sin probar).
- Declarar `backend.auth` desactiva el correo y contraseña salvo que se ponga `emailAndPassword: { enabled: true }`.
- La conexión desde las Lambdas entra como `amplify_admin`, sin RLS: el código Node tendría que aplicar sus comprobaciones por usuario.
- No hay guía oficial de migración desde Vercel ni desde Gen 2, y Amplify Gen 3 es nuevo: hay riesgo de cambios en el servicio. Gen 1 llega al fin de vida el 2027-05-01.

## Sin probar (a decidir antes de aceptar)
- Q1, hasta el 2026-12-27 como pronto (hay que dejar `spike-control` sin tocar).
- Búsqueda híbrida RRF de `foods` en Amplify, restauración completa con `pg_dump` y tamaño real de producción.
- Exposición HTTP de una Lambda y conexión Lambda a Supabase.
- Sustituto de Redis para el límite de ritmo.
- Dominio propio, `trustedOrigins` y correo desde dominio propio.

## Seguimiento del ping de Q1
- **El cron de GitHub Actions funciona** (`17 */12 * * *`, repo privado `noobpingui/amplify-keepalive-spike`): 13 ejecuciones programadas con éxito del 15 al 21 de diciembre, con un hueco máximo de unas 20 h. El 14/12 no había corrido aún; después sí. Aun así, GitHub no garantiza la puntualidad de los crons programados: es un riesgo a tener en cuenta en la etapa 3 (el ping sería una dependencia operativa).
- **Lectura del 2026-12-21:** ver «Q1: lectura del 2026-12-21» en `docs/amplify-gen3-spike.md`. Resultado no concluyente por el control contaminado.
- **Al releer el 2026-12-27 o 28:** no tocar `spike-control` antes; comparar `Backend.Status` de ambas apps y mirar el historial del ping (`gh run list --repo noobpingui/amplify-keepalive-spike`).

## Limpieza al cerrar el spike
Pendiente: repo de GitHub `noobpingui/amplify-keepalive-spike`; apps `spike-ping` y `spike-control` (`aws amplifygen3 app delete --app <nombre> --yes`); credenciales raíz del perfil `amplify-spike`. Ya borrados el 2026-12-14: las pilas de SAM y su bucket, la carpeta `spk-q5` y el cliente OAuth de prueba de Google Cloud.
