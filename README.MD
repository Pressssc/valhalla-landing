# Valhalla — Landing Page

## Datos del autor

- **Nombre completo:** Mateo Cárdenas Correa
- **Clan:** Ritchie AM
- **Cohorte:** [8+]

## Descripción

Valhalla es una landing page de una empresa ficticia de auditoría de software. Presenta sus servicios, preguntas frecuentes, testimonios y formularios de suscripción.

La desarrollé con HTML, CSS y Bootstrap, con un diseño oscuro y detalles verdes.

## Enlaces

- **Repositorio:** [https://github.com/Pressssc/valhalla-landing]
- **Sitio publicado:** [https://pressssc.github.io/valhalla-landing/]

## Capturas

### Móvil — 375 px

![Página en móvil a 375 px](capturaspruebas/pagina375px.png)

### Escritorio — 1440 px

![Página en escritorio a 1440 px](capturaspruebas/pagina1440px.png)

### Validador W3C

![Resultado de la validación HTML en W3C](capturaspruebas/validador.png)

## Decisiones técnicas

1. **Preguntas frecuentes con `details` y `summary`.**
   elegi hacerlo con estas etiquetas porque dejan abrir la informacion de la tarjeta sin necesidad de javascript

2. **Flexbox para los testimonios.**
   lo use para organizar las tarjetas y le puse overflow-x: para poder moverlas cuando no caben y scroll-snap-type para que se ajusten al movimiento 

3. **Menú adaptable sin JavaScript.**
use enlaces internos para ir a cada seccion de la pagina en panatallas pequeñas se ajusta gracias al flexbox y los media queries    

## Plus realizados

**nadaaa**

### Uso de framework — Plus A

Elegí bootstrap pq es mas facil organizar las cosas en pantalla con el que con css nativo 

En la sección Nosotros usé col-12 col-md-6 los bloques ocupan todo el ancho en móvil y se distribuyen en dos columnas desde el tamaño mediano. En Servicios usé `col-12 col-md-4` para mostrar las tres tarjetas en una fila desde ese tamaño.

### Otros detalles implementados

- Validación del correo con `type="email"` y `required`.
- Indicador de correo inválido mediante CSS.
- Preguntas desplegables sin JavaScript.
- Desplazamiento horizontal de testimonios.
- Variables CSS para reutilizar los colores.

## Declaración de uso de IA

**Sí utilicé IA.** Usé ChatGPT como apoyo para organizar y redactar este README a partir del código del proyecto y los requisitos de entrega.

Este uso queda documentado en esta sección.

## Retos encontrados y soluciones

- **Adaptar el contenido a pantallas pequeñas:** usé columnas de Bootstrap y media queries para ajustar la distribución, los tamaños de letra y los formularios la verdad me toco mirar documentacion, no recordaba como hacer las media queries
- **Mostrar los testimonios sin que todas las tarjetas tuvieran que caber a la vez:** agregué desplazamiento horizontal dentro de su contenedor.
- **Mantener los colores consistentes:** definí variables CSS en `:root` y las reutilicé en fondos, textos y botones.

## Cómo ejecutar el proyecto

1. Descargar o clonar el repositorio.
2. Abrir `index.html` en el navegador o utilizar Live Server en VS Code.

Se necesita conexión a internet para cargar Bootstrap y Google Fonts.