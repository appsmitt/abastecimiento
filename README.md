# Abastecimiento MITT

Plataforma de solicitudes de materiales (seguimiento por estado, responsable y plazo).
Publicada en **https://apps.mitt.cl/abastecimiento/**.

- `app/` — la página (se publica sola en el cPanel con cada cambio en `main`).
- `apps-script/` — copia del backend en Google Apps Script (Sheet de Abastecimiento, cuenta apps@mitt.cl).
- `.github/workflows/publicar.yml` — sube `app/` por FTP. Secrets: `FTP_SERVIDOR`, `FTP_USUARIO`, `FTP_CLAVE`
  de una cuenta FTP limitada a `apps.mitt.cl/abastecimiento`.
