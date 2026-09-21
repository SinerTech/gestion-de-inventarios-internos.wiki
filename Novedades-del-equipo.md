# Novedades del equipo

## Novedades de Equipo: Ev2 - Maquetado Estático 

Durante esta primera etapa de desarrollo se realizaron distintos ajustes técnicos y organizativos con el objetivo de mejorar la escalabilidad, mantenibilidad y organización general del proyecto.

Inicialmente se trabajó con una única hoja de estilos centralizada (`styles.css`). Sin embargo, luego de evaluar el crecimiento del sistema y la necesidad de mantener una estructura más ordenada, se decidió migrar hacia un esquema donde cada página cuenta con su propio archivo CSS. Esta modificación permite una mejor separación de responsabilidades, facilita el mantenimiento del código y favorece una implementación responsive más equilibrada y específica para cada sección del sistema.

Asimismo, se aplicaron revert sobre commits que habían sido integrados por error en la rama `main` antes de la integración final del proyecto, definiendo como criterio de trabajo que únicamente el merge final debe realizarse sobre dicha rama. Esto permitió mantener un flujo de trabajo más controlado y alineado con buenas prácticas de versionado colaborativo.

Durante el desarrollo surgió la discusión sobre el manejo de usuarios dentro del sistema. El equipo evaluó la posibilidad de que las cuentas sean generadas únicamente por un administrador, evitando así un módulo de autorregistro para usuarios externos.

Debido a que esta decisión funcional aún no fue definida completamente dentro del alcance del proyecto, no se desarrolló en esta etapa la interfaz visual de inicio de sesión/registro, aunque los accesos y botones de navegación fueron contemplados dentro de la landing page y la sección “Quiénes Somos” como parte de la estructura futura del sistema.

Durante el desarrollo se mantuvo una comunicación constante entre los integrantes del equipo, promoviendo una organización colaborativa y equitativa de tareas, aplicando metodologías y principios ágiles para la coordinación, seguimiento y resolución de problemas dentro del proyecto.

Para implementar correctamente esta metodología de trabajo, el equipo utilizó la herramienta **Trello** mediante **tableros** organizados bajo la **metodología Scrum**, permitiendo gestionar tareas, asignar responsabilidades y realizar un seguimiento del avance del proyecto de manera estructurada y colaborativa.

## Novedades del Equipo: Ev4 - Proyecto Angular

Actualmente, el equipo continúa trabajando bajo metodologías ágiles de desarrollo, utilizando tableros de trabajo colaborativo para organizar, visualizar y realizar el seguimiento de las tareas. Se mantiene la aplicación de Scrum sobre un esquema de Kanban, permitiendo combinar la planificación y organización propia de Scrum con la gestión visual y el seguimiento continuo de las actividades mediante el tablero de trabajo.

Como parte de las decisiones tomadas por el equipo, se resolvió mantener la planificación de desarrollo originalmente estipulada para el sistema Full Stack perteneciente al modulo actual, continuando con la implementación de los módulos y funcionalidades definidos previamente a partir de los alcances del sistema, casos de uso e historias de usuario.

En esta etapa, el equipo decidió no migrar ni adaptar el sistema al modelo de negocio planteado específicamente para el proyecto de Prácticas Profesionalizantes. En su lugar, se continuará desarrollando el sistema actual de acuerdo con la planificación establecida, completando las funcionalidades previstas y avanzando con el desarrollo Full Stack.

La adaptación al proyecto de Prácticas Profesionalizantes se plantea para una etapa posterior, cercana a la entrega final del proyecto. Para ello, se prevé migrar el sistema al repositorio correspondiente cuando sea necesario y reutilizar los componentes, estructuras y funcionalidades desarrolladas, realizando únicamente los ajustes requeridos para adaptarlos al nuevo modelo de negocio.

Esta decisión busca evitar retrabajo y aprovechar el avance ya alcanzado por el equipo, considerando que el sistema actual se encuentra bien encaminado y que resulta más conveniente completar primero las funcionalidades previstas para luego realizar las adaptaciones necesarias al enfoque específico de Prácticas Profesionalizantes. De esta manera, se espera poder reutilizar gran parte de los módulos funcionales existentes y concentrar los esfuerzos finales en su adecuación al nuevo contexto, en lugar de interrumpir el desarrollo actual para realizar una migración anticipada.

## Novedades del Equipo: Ev5 - Frontend Dinámico con Angular

Se informa que hay 4 commits que utilizan feature en lugar de feat en el comentario. Se mantendrá la nomenclatura correcta (feat) en los próximos commits. Se tomó la decisión de no realizar un release en esta instancia, ya que los cambios ya se encontraban mergeados y se buscó evitar riesgos de conflictos o inconvenientes en el proyecto.

Por esta vez, el mock de json-server utiliza IDs genéricas y su tipo de dato string. Posteriormente serán ajustadas para mantener consistencia con el modelo relacional y utilizar el tipo de dato number.

## Integrantes

- Franco Abel Quispe - @francoquispe33
- Ruffino Tobias Joel - @Tobitototo24
- Ana Paula Hartl - @AnaHartl
- Lucas Guillermo Gomez Ponce - @LucasGomezPonce
- Ariel Nicolás Romano - @NicoRomano09

