# TP17 - Publicar Reservas de salas

Trabajo Práctico 17. Continúa el TP16 (Reservas + clima) y prepara la publicación en Vercel.

## Versión publicada

- URL HTTPS (producción): **PENDIENTE — completar después del deploy en Vercel**
- Fecha de verificación: **PENDIENTE**
- Commit publicado: **PENDIENTE** (usar el hash corto del commit desplegado)

> Importante: esta entrega debe verificarse sobre el dominio `*.vercel.app` en una ventana privada y en Postman.

## Qué incluye (heredado de TP16 + TP17)

- Reservas web + API (MongoDB/Mongoose), con login, CSRF, permisos por propietario y límite de intentos (TP15).
- Clima en web y API (`GET /clima`, `GET /api/clima`) con modo local/externo (TP16).
- Pruebas automáticas con `node:test` (clima, sin internet): `npm test`.
- Entrada para Vercel en `app.js` (raíz) que exporta Express y reutiliza `src/app.js`.
- `vercel.json` con `framework: "express"` y `buildCommand: "npm test"`.

## Variables de entorno

Ver `.env.example` (sin secretos). En Vercel (Production) cargar:

- `MONGODB_URI` = la misma URI privada del TP16 (base `reservas_salas_u16` o la que uses)
- `SESSION_SECRET` = secreto aleatorio (>= 32 chars). Generar con:
  - `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`
- `CLIMA_MODO=local`

No subir `.env` ni credenciales al repo.

## Arranque local

```bash
npm ci
npm test
npm run start:local
# abrir http://localhost:3000/reservas
# abrir http://localhost:3000/api/reservas/consulta
```

Prueba de la entrada de Vercel (local):

```bash
node --env-file=.env -e "require('./app').listen(3000)"
```

## Rutas para la verificación

- Web: `/reservas`, `/reservas/nueva`, `/clima`
- API: `/api/reservas/consulta`, `/api/reservas/:id`, `/api/clima`
- Auth API: `/api/auth/csrf`, `/api/auth/login`, `/api/auth/sesion`, `/api/auth/salir`

## Evidencias (completar sobre la URL publicada)

### 1) Versión publicada
- URL HTTPS: 
- Fecha:
- Commit (corto):

### 2) Consulta (200 + dato reconocible)
- `GET /reservas` (web): estado 200, se ve el listado.
- `GET /api/reservas/consulta`: estado 200. Dato reconocible: (ej. "Ana Alba" / total / id).
- `GET /api/reservas/:id` (reserva conocida del TP16): estado 200, mismo registro.

### 3) Sesión y escritura (web + Postman)
- Alta desde la web: reserva ficticia creada (ej. Ana Alba, ana.alba@example.com, Sala Norte, 2 personas, turno Mañana). ID: _____. Estado inicial: _____.
- Postman:
  - `GET /api/auth/csrf` (guardar cookie + `csrfToken`)
  - `POST /api/auth/login` con header `X-CSRF-Token` y body `{ "email": "...", "clave": "..." }` → 200
  - `GET /api/auth/csrf` de nuevo (token renovado tras login)
  - `PATCH /api/reservas/{{id}}` con header `X-CSRF-Token` y body `{ "estado": "confirmada" }` → 200
- Al recargar la web el estado se ve: **confirmada**.

### 4) Permisos
- Con otra cuenta de práctica: intentar cambiar/eliminar la reserva ajena → rechazado (403) y **el cambio no se aplica**.

### 5) Integración clima (modo local)
- `GET /clima` (web): muestra localidad, hora, temperatura, viento y fuente `ejemplo-local`.
- `GET /api/clima`: 200 con los mismos valores. Valor coincidente: _____. Fuente: `ejemplo-local`.

## Notas

- No se incluyen credenciales, cookies, tokens ni la URI real de Atlas en el repo.
- Si la base está vacía, registrar una cuenta ficticia y crear una reserva propia desde el formulario para la prueba.
- Si Vercel devuelve 503 en runtime, revisar Runtime Logs y la configuración de Atlas Network Access / MONGODB_URI; luego Redeploy.
