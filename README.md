# Portfolio de Lautaro Godoy

Sitio estático (HTML y CSS, sin compilación) listo para publicar en Vercel.

```
index.html                     Inicio: presentación, proyectos, experiencia, habilidades y contacto
proyectos/autonota/index.html  Caso de estudio de AutoNota
assets/styles.css              Estilos compartidos por todas las páginas
```

## Publicarlo en Vercel

1. Creá un repositorio nuevo en GitHub (por ejemplo `portfolio`) y subí estos archivos a la raíz.
2. En Vercel: **Add New → Project**, elegí el repositorio y dejá el preset en **Other**. No hace falta comando de build ni carpeta de salida.
3. Deploy. La dirección queda como `portfolio-xxxx.vercel.app`; en **Settings → Domains** podés cambiarla por algo como `lautarogodoy.vercel.app` si está libre.

Cada push a `main` vuelve a publicar el sitio solo, igual que AutoNota.

## Sumar un proyecto

1. Copiá la carpeta `proyectos/autonota` con otro nombre (por ejemplo `proyectos/mi-proyecto`) y cambiá el contenido de su `index.html`, manteniendo las mismas secciones: problema, proceso, qué cambió con las pruebas, alcance, documentación, tecnología y probalo.
2. En `index.html`, dentro de `<div class="cards">`, copiá el bloque `<a class="card">` y cambiá el link, el título, la descripción y las etiquetas.
3. Compartí la carpeta de documentación del proyecto en Drive como "cualquier persona con el link puede ver".
