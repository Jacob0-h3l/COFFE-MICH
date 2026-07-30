# Coffee Mich — Sitio estático

Pequeño sitio estático con `gallery.html`, estilos y activos (imágenes/videos).

Estructura
- `gallery.html` — página principal/galería
- `css/style.css` — estilos
- `imagenes/` — imágenes usadas
- `videos/` — videos usados por la galería

Notas importantes
- Los archivos de video pueden ser grandes; GitHub limita archivos >100 MB. Para videos pesados, usa Netlify/Vercel o aloja videos en un CDN/YouTube y enlaza.
- Rutas relativas se usan en las páginas (asegúrate de mantener la misma estructura al subir).

Ver localmente (rápido)

1. Abre una terminal en esta carpeta:

```bash
cd "c:/Users/Hellen Jacobo/OneDrive/Desktop/Practica/cofe"
```

2. Sirve con Python (solo para pruebas locales):

```bash
# Python 3
python -m http.server 8000
# Luego abre
http://localhost:8000/gallery.html
```

Desplegar en GitHub Pages (opción simple para sitios estáticos)

1. Crea un repositorio en GitHub.
2. Desde la carpeta del proyecto:

```bash
git init
git add .
git commit -m "Deploy site"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

3. En GitHub: `Settings` → `Pages` → Source → `main` branch → `/(root)` → `Save`.
4. La URL será `https://USERNAME.github.io/REPO/` (espera unos minutos).

Nota: GitHub Pages no es ideal si tienes muchos videos grandes.

Desplegar en Netlify (recomendado para assets grandes)

- Opción rápida: arrastra la carpeta `cofe` al panel "Sites" → "New site from Git" → "Deploys" → o usa Drag & Drop en Netlify Drop.
- Opción Git: conecta tu repo de GitHub y Netlify hará deploy automático.

Desplegar en Vercel

- Conecta tu cuenta de GitHub y elige el repositorio. Vercel detectará un sitio estático y desplegará.

Consejos y siguientes pasos
- Preferible: mover videos pesados a un servicio de hosting de medios o comprimirlos antes de subir.
- Si quieres, preparo el repo (archivo `.gitignore`, `README.md` ya creado) y hago un ZIP listo para subir a Netlify.

Contacta si quieres que prepare el repo y empuje los archivos a GitHub por ti (dime tu `USERNAME` y `REPO`), o si prefieres que haga el ZIP para Netlify.