# Seguridad — 2026-ANALIZADOR-PRO

Estado revisado por KAL SECURITY PRO (auditoría 2026-12-03).

## Hallazgos y cambios

- 🚨 Se había subido `.env.local` con una clave real de **API-Football**. Se retiró del repo, pero sigue en el historial: **rótala ya** en dashboard.api-football.com.
- ⚠️ Repo **público**: cámbialo a privado.
- La clave de API-Football usaba prefijo `NEXT_PUBLIC_` (visible en el navegador). Usar solo desde rutas de servidor.

## Reglas KAL SECURITY (todas las apps)

- Ningún secreto (API keys, `service_role`, tokens) se sube a Git. Solo `.env.example` sin valores.
- Las claves de pago (Anthropic, API-Football, OpenAI…) solo se usan en el servidor, nunca con prefijo `NEXT_PUBLIC_` / `VITE_`.
- Toda ruta de servidor que gaste dinero o datos exige autenticación verificada en el servidor.
- Supabase: RLS activo en todas las tablas; la `anon key` es pública por diseño.
- Cabeceras HTTP de seguridad activas (HSTS, nosniff, frame-ancestors, Referrer-Policy).
- Si una clave se filtra: **rotarla primero** (borrarla del historial no basta).
- Integración futura: SDK de **KAL SECURITY PRO** (licencias firmadas Ed25519 validadas en servidor).

## Reportar una vulnerabilidad

Avisar en privado al propietario (KAL). No abrir issues públicos con detalles.
