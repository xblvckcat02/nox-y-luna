# Nox y Luna - Sitio Web

Sitio web oficial para el juego **Nox y Luna** (RPG 8-bit de Halloween donde aprendes Python).

## Cómo correrlo en VS Code

1. Abre VS Code.
2. Ve a **File → Open Folder** y selecciona la carpeta `nox-luna-site`.
3. Instala la extensión **Live Server** (si no la tienes).
4. Haz clic derecho en `index.html` → **Open with Live Server**.
5. El sitio se abrirá automáticamente en tu navegador.

También puedes abrir `index.html` directamente en el navegador (doble clic), pero Live Server es mejor para desarrollo.

## Estructura

```
nox-luna-site/
├── index.html      ← Página principal
├── style.css       ← Estilos (paleta oficial)
├── script.js       ← Interactividad
└── assets/         ← Imágenes del juego
    ├── nox.jpg
    ├── luna.jpg
    ├── crow.jpg
    ├── enemies.jpg
    ├── python-scene.jpg
    ├── bg.jpg
    └── logo.jpg
```

## Publicar el sitio (gratis)

### Opción recomendada: GitHub Pages

1. Crea una cuenta en [GitHub](https://github.com) si no tienes.
2. Crea un repositorio nuevo (público).
3. Sube toda la carpeta `nox-luna-site`.
4. Ve a **Settings → Pages** y selecciona la rama `main` / root.
5. En unos minutos tendrás una URL tipo `https://tuusuario.github.io/nox-luna`.

### Otras opciones rápidas
- **Netlify**: Arrastra la carpeta a [netlify.com/drop](https://app.netlify.com/drop)
- **Vercel**: Conecta el repositorio de GitHub

## Personalización

- Cambia el enlace de Hotmart en `index.html` (busca "hotmart.com").
- Edita textos en `index.html`.
- Ajusta colores en `style.css` (variables al inicio).
- Agrega más imágenes en la carpeta `assets/`.

## Equipo de bots (administración, ventas, marketing)

Este sitio es el frente público. Los bots de administración los manejas por separado:

1. **Grok Bots** (dentro de Grok): Crea bots para generar contenido de redes, responder correos, hacer seguimiento de ventas y generar reportes.
2. **Automatizaciones**: Usa Make.com o Zapier conectados a Gmail/Calendar para follow-ups automáticos.
3. **Chat de atención**: Puedes agregar un widget de Tidio, Crisp o un chatbot propio más adelante.

¿Quieres que te ayude a configurar los bots específicos o a agregar más secciones al sitio?
