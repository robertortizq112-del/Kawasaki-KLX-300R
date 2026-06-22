# 🏍️ Rifa Kawasaki KLX 300R — Guía de instalación

## Stack
- **React 18** + Vite
- **Supabase** — base de datos, realtime, RPC atómica
- **Vercel** — hosting gratis

---

## PASO 1 — Crear proyecto en Supabase

1. Ve a [supabase.com](https://supabase.com) y crea una cuenta gratuita.
2. Crea un nuevo proyecto (elige región más cercana, ej. **us-east-1**).
3. Espera ~2 minutos a que el proyecto levante.

### Ejecutar el schema SQL

1. En tu proyecto Supabase, ve a **SQL Editor** (menú izquierdo).
2. Copia y pega todo el contenido del archivo `supabase_schema.sql`.
3. Presiona **Run**. Esto crea las tablas e inserta los 700 boletos.

### Obtener credenciales

En **Settings → API** copia:
- `Project URL` → va en `VITE_SUPABASE_URL`
- `anon public` key → va en `VITE_SUPABASE_ANON_KEY`

---

## PASO 2 — Configurar variables de entorno locales

Crea un archivo `.env` en la raíz del proyecto (copia `.env.example`):

```
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGci...
VITE_ADMIN_PASSWORD=tu-password-seguro-aqui
VITE_WHATSAPP_NUMBER=523327487641
```

> ⚠️ Nunca subas `.env` a GitHub. Está en `.gitignore`.

---

## PASO 3 — Correr localmente

```bash
npm install
npm run dev
```

- App cliente: http://localhost:5173
- Panel admin: http://localhost:5173/admin

---

## PASO 4 — Deploy en Vercel

### Opción A: GitHub (recomendado)

1. Sube el proyecto a un repositorio privado en GitHub.
2. Ve a [vercel.com](https://vercel.com) → **Add New Project** → importa tu repo.
3. En **Environment Variables** agrega las 4 variables de `.env`.
4. Haz clic en **Deploy**.

### Opción B: Vercel CLI

```bash
npm i -g vercel
vercel login
vercel --prod
# Vercel te pedirá las variables de entorno durante el proceso
```

### URLs resultantes

| Ruta | Uso |
|---|---|
| `tu-proyecto.vercel.app/` | App pública para clientes |
| `tu-proyecto.vercel.app/admin` | Panel administrador |

---

## PASO 5 — Configurar expiración automática (opcional)

Para que los apartados expiren automáticamente cada hora sin intervención manual, crea un **Cron Job** en Vercel o usa Supabase Edge Functions.

### Opción simple: Supabase pg_cron

En el SQL Editor de Supabase:

```sql
-- Requiere extensión pg_cron (disponible en planes pagados)
SELECT cron.schedule('expirar-apartados', '0 * * * *', 'SELECT expirar_apartados()');
```

### Opción gratuita: cron-job.org

1. Ve a [cron-job.org](https://cron-job.org) (gratis).
2. Crea un job que llame cada hora a:
   ```
   POST https://xxxx.supabase.co/rest/v1/rpc/expirar_apartados
   Headers:
     apikey: tu-anon-key
     Content-Type: application/json
   ```

En el panel admin también puedes liberar expirados manualmente con el botón **"Liberar expirados manualmente"**.

---

## Estructura del proyecto

```
rifa-kawasaki/
├── index.html
├── vite.config.js
├── vercel.json
├── package.json
├── .env.example
├── supabase_schema.sql       ← Ejecutar en Supabase SQL Editor
└── src/
    ├── main.jsx
    ├── App.jsx               ← Router: / y /admin
    ├── lib/
    │   ├── supabase.js       ← Cliente Supabase
    │   ├── config.js         ← Constantes globales
    │   └── theme.js          ← Paleta de colores
    ├── hooks/
    │   ├── useBoletos.js     ← Boletos + realtime
    │   └── useConfig.js      ← Config rifa + realtime
    ├── components/
    │   ├── UI.jsx            ← Componentes base
    │   ├── BoletoGrid.jsx    ← Grid de boletos
    │   └── WinnerBanner.jsx  ← Banner ganador
    └── pages/
        ├── Cliente.jsx       ← Vista pública
        └── Admin.jsx         ← Panel admin protegido
```

---

## Flujo de estados de boleto

```
disponible
    │
    ▼ (cliente aparta via RPC atómica)
apartado ──── 72h sin pago ──▶ disponible (automático)
    │
    ▼ (admin marca)
pendiente
    │
    ▼ (admin confirma pago)
pagado
    │
    ▼ (admin sorteo)
ganador 🏆

En cualquier punto (excepto pagado/ganador):
    ▼ (admin)
cancelado
```

---

## Seguridad

- El apartado usa una función RPC con `FOR UPDATE` para evitar race conditions.
- El panel admin está protegido por contraseña en `VITE_ADMIN_PASSWORD`.
- Supabase RLS permite lectura pública pero escritura solo via RPC controlada.
- Los boletos pagados **nunca** se liberan automáticamente.

---

## Soporte

Si tienes dudas sobre Supabase: [supabase.com/docs](https://supabase.com/docs)
Si tienes dudas sobre Vercel: [vercel.com/docs](https://vercel.com/docs)
