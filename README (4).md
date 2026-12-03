# Gestor de Taller · Romero Polo (versión web)

Versión web del Gestor de Taller (v3.0) para trabajar varias personas a la vez desde cualquier ordenador, tableta o móvil.

- **Página**: `index.html`, publicada con GitHub Pages.
- **Servidor y datos**: Supabase. La función `taller` hace lo mismo que hacía `servidor.py`: usuarios, roles, servicios, OTs, partes, stock, avisos, verificaciones y conexión con Veosat u otros GPS.
- **Adjuntos** (fotos, actas, facturas y manuales): almacenamiento privado `adjuntos` de Supabase.

## Puesta en marcha

1. **Supabase → SQL Editor**: pega `instalar.sql` (te lo paso aparte, porque no debe subirse a GitHub) y pulsa **Run**.
2. **Supabase → Storage → adjuntos**: sube los manuales con estos nombres exactos:
   `manual_taller_swingo200_eu6c.pdf`, `libro_mantenimiento_dfsk_k01he.pdf`, `manual_mantenimiento_easy_j2.pdf`,
   `pms_renault_master_etech.pdf`, `sinoptico_olympus_mini.pdf`.
3. **Supabase → Edge Functions → Deploy a new function → Via Editor**: ponle el nombre `taller`, pega `supabase/functions/taller/index.ts` y pulsa **Deploy**.
   Después, en los ajustes de la función, desactiva **Verify JWT** (o "Enforce JWT verification") y guarda.
4. **GitHub → Settings → Pages**: en "Deploy from a branch" elige `main` y `/ (root)`.

## Cómo funciona

- **Km y horas del GPS**: se actualizan solos cada X horas (Configuración → GPS). La actualización se lanza cuando alguien del taller tiene la app abierta, así que no hace falta ningún ordenador encendido.
- **Copias de seguridad**: se guarda una copia diaria de cada servicio durante 60 días, en la tabla `copias`. Además, desde Configuración se pueden exportar todos los datos en JSON.
- **Seguridad**: la clave que aparece en `index.html` es la *publishable* (pública). Con ella no se pueden leer las tablas, porque tienen RLS activado y ninguna política. Solo la función `taller` accede a los datos.
