# Portafolio — Sebastian Rivas Jimenez

Portafolio personal hecho solo con HTML y CSS, con estética de terminal (Pip-Boy + Lethal Company).

## Estructura

- `index.html`: todas las secciones (Inicio, Menú, Proyectos, Sobre mí, Contactos)
- `css/base.css`: colores, tipografía y reset
- `css/terminal.css`: efectos CRT, cursor y marco
- `css/secciones.css`: estilos de cada sección
- `assets/img/`: foto o logo
- `assets/proyectos/`: imágenes de los proyectos

## Cambiar la foto

Pon tu imagen en `assets/img/` (por ejemplo `foto.jpg`) y cambia el `src` de la etiqueta `<img>` dentro de `<figure class="foto">` en `index.html`.

## Agregar un proyecto

Copia un bloque `<li class="pip-item">…</li>` dentro de la categoría correspondiente y cambia el título, la descripción, las etiquetas y los enlaces. Para usar una imagen real, reemplaza `<div class="proyecto-img">[ SIN SEÑAL ]</div>` por:

```html
<img class="proyecto-img" src="assets/proyectos/mi-proyecto.jpg" alt="Descripción de la imagen">
```

## Publicar con GitHub Pages

1. Sube el contenido de esta carpeta a un repositorio (por ejemplo `tuusuario.github.io`).
2. En el repositorio: **Settings → Pages → Build and deployment**.
3. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
4. En unos minutos el sitio queda en `https://tuusuario.github.io`.
