
Alumno: Daniel Cáceres

Aplicación web para gestionar tareas diarias, creada con React, TypeScript y Tailwind CSS.

## Características Agregadas a la Demo - Parte 2

Componentes modernos con shadcn/ui: Se renovó la interfaz incorporando componentes preconstruidos y accesibles para mejorar la estructura visual y la experiencia de usuario. Para lograrlo, primero se configuraron los archivos tsconfig.json, vite.config.ts y tsconfig.app.json para preparar los alias de importación y evitar errores de compilación. Luego se inicializó la librería en la terminal mediante npx shadcn@latest init, se instalaron los componentes necesarios con npx shadcn@latest add button input card tabs checkbox badge y finalmente se importaron en App.tsx.

Transiciones fluidas con Framer Motion: Se añadieron animaciones dinámicas a las barras de progreso, grillas y listas de contenido para que cada acción se sienta natural y reactiva. Esto se implementó integrando AnimatePresence junto con la propiedad layout en los contenedores y elementos de la lista para animar entradas, salidas y reordenamientos, sumando microinteracciones táctiles mediante whileHover y whileTap.

Rediseño visual integral: Se actualizaron la paleta de colores, la iconografía y los estilos generales en conjunto con las nuevas animaciones, logrando una interfaz mucho más limpia, atractiva y profesional.