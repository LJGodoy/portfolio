# PRODUCT.md · Portfolio de Lautaro Godoy

Contexto de producto durable para cualquier trabajo de diseño sobre este sitio. Lo visual concreto (tokens, componentes) va en DESIGN.md cuando exista.

## Qué es

Sitio estático (HTML y CSS, sin build) publicado en Vercel. Presenta a Lautaro Joaquín Godoy, Analista Funcional y Business Analyst en Paraná, Entre Ríos, con más de 4 años en la Municipalidad de Paraná. Tiene una página de inicio y un caso de estudio por proyecto (hoy AutoNota y PadelPro).

Idioma: español rioplatense (voseo: "probalo", "hablemos"). El CV existe también en inglés, el sitio no.

## Lector principal

**Reclutadores de RR.HH.** Revisan muchos perfiles, en poco tiempo, a menudo desde el celular. Buscan señales rápidas: rol, años de experiencia, formación, herramientas, idioma y si hay evidencia concreta de trabajo.

Lectores secundarios, sin prioridad de diseño: líderes técnicos o de producto que abren un caso para ver el método.

## Objetivo

Que el reclutador **lo contacte o pida una entrevista** (mail o LinkedIn). Los casos de estudio y el CV son pruebas al servicio de esa acción, no el fin.

Consecuencias:
- El contacto tiene que estar a mano en todo el recorrido, no solo al final.
- Lo que un reclutador filtra (rol, años, formación, inglés, ubicación y modalidad) se lee en la primera pantalla sin hacer scroll.
- Cada caso de estudio termina con un camino claro de vuelta al contacto.

## Modos por superficie

- **Inicio (`index.html`): Persuade.** El visitante decide si avanza con el candidato.
- **Casos de estudio (`proyectos/*/index.html`): Read.** El visitante entiende cómo trabaja: problema, proceso, qué cambió con las pruebas, alcance, documentación, tecnología y demo.

## Tono y personalidad

**Sobrio y editorial**, como está hoy: titulares en serif, rojo como único acento, mucho blanco, reglas finas. Serio y confiable, sin frialdad corporativa. Las frases son cortas y en primera persona ("Convierto necesidades en sistemas que la gente usa").

## Lo que NO debe parecer

- **Un CV de Word pasado a la web.** Nada de listas de viñetas sin evidencia. Cada afirmación se apoya en algo verificable: un caso, un documento, una demo publicada, un cambio que salió de una prueba con usuarios.

## Contenido y verdad del producto

- Los proyectos son reales y tienen demo publicada y documentación (7 documentos por proyecto, compartida en Drive).
- Las recreaciones de interfaz en las tarjetas y portadas usan la identidad visual de cada proyecto con datos de ejemplo, y así lo aclaran.
- No inventar métricas, clientes, testimonios ni logros. Cambios de copy factual o afirmaciones nuevas se consultan antes.

## Restricciones

- HTML y CSS a mano, sin framework ni paso de build; una hoja de estilos compartida (`assets/styles.css`).
- Cada push a `main` publica solo en Vercel.
- Debe funcionar bien a 360 px de ancho, con buen contraste y foco visible.
- Sumar un proyecto nuevo tiene que seguir siendo copiar una carpeta y una tarjeta (ver README).
