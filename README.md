# PazViva — CORPORACION DE PADRES DE FAMILIA PARA EL DESARROLLO EDUCATIVO TAYANA

Sitio web institucional en HTML estático listo para publicarse en **GitHub Pages**.

## Datos institucionales publicados

- **Razón social:** `CORPORACION DE PADRES DE FAMILIA PARA EL DESARROLLO EDUCATIVO TAYANA`
- **NIT:** `900453726-7`
- **Matrícula Cámara de Comercio de Cali:** `12859-50` (Fecha de matrícula: `17 de marzo de 2022` · Último año renovado: `2026` · Fecha de renovación: `29 de noviembre de 2026` · Grupo NIIF: `Grupo II.`)
- **Dirección:** `KR 56 # 1 B - 215`, Cali - Valle
- **Código postal:** `760040`
- **Teléfono:** `3127801521`
- **Correo:** `servicioalcliente@pazviva.space`
- **Sitio web:** `http://www.pazviva.space/`

## Estructura de archivos

```text
PazViva/
├── index.html                  # Página principal autocontenida (HTML + CSS + JS)
├── assets/
│   ├── pazviva-comunidad.jpg   # Imagen principal cuadrada (2000×2000)
│   └── pazviva-familia.jpg     # Imagen vertical (1125×2000)
├── .nojekyll                   # Asegura servicio directo de archivos en GitHub Pages
├── .gitignore                  # Evita subir archivos PDF locales (como el recibo del certificado)
└── README.md
```

## Cómo publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `pazviva-web`).
2. Dentro de esta carpeta, ejecuta:
   ```bash
   git init
   git add .
   git commit -m "Sitio web institucional PazViva"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/pazviva-web.git
   git push -u origin main
   ```
3. En GitHub, ve a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, rama **`main`** y carpeta **`/ (root)`**, y pulsa **Save**.
5. *(Opcional — dominio propio)* Si deseas usar `www.pazviva.space`, crea un archivo llamado `CNAME` con el texto `www.pazviva.space` y configura los registros DNS (`CNAME` o `A`) con tu proveedor de dominio.

> **Privacidad:** El archivo `.gitignore` excluye `*.pdf` por defecto para no publicar el recibo de pago ni el código de verificación del certificado de Cámara de Comercio en un repositorio público. Si en el futuro deseas publicarlo, elimina esa línea de `.gitignore`.
