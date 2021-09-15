Revision de código

Consejos
Utiliza analizadores de código estático.
Cuando estés configurando tu espacio de trabajo, deberías preguntar a tu jefe de equipo qué analizador de código estático se utiliza en tu equipo y cómo puedes configurarlo.
[Actualizado]:
Para mantener limpios los pull requests y tener una primera línea de defensa contra los bugs y las malas prácticas necesitamos implementar Matchbox en el repositorio del proyecto. Esto instala y configura ESLint (como linter) y Prettier (como formateador de código) para su proyecto. Sólo tienes que seguir las instrucciones de implementación y estarás listo.

Ten en cuenta la estructura del proyecto y cíñete a ella.
El código debe cumplir con una estructura razonable, para asegurar el mantenimiento y la sostenibilidad a largo plazo. 

- https://github.com/cebroker/condorlabs-npm-helpers/tree/master/matchbox/library
- https://www.npmjs.com/package/@condor-labs/matchbox

Consejos
Dividir el conjunto de cambios en confirmaciones sensibles
Asegúrate de que cada confirmación contiene un trozo aislado de trabajo, esto hará que sea más fácil aislar los cambios y entender lo que están destinados a hacer para las personas que revisan.
 
Añade mensajes de confirmación descriptivos
Los mensajes de confirmación son importantes, especialmente porque Git rastrea tus cambios y los muestra como confirmaciones una vez que son enviados al servidor. Si escribes mensajes de confirmación claros, facilitarás a los demás el seguimiento y los comentarios. Por favor, lee Cómo escribir un mensaje de confirmación de Git 

Para los PULL REQUEST

#### What's this PR do?
#### Where should the reviewer start?
#### Any background context you want to provide?
#### What are the related trello cards?
#### Screenshots (if appropriate)
#### Comments:


#### ¿Qué hace este PR?
#### ¿Por dónde debe empezar el revisor?
#### ¿Algún contexto de fondo que quieras proporcionar?
#### ¿Cuáles son las tarjetas de Trello relacionadas?
#### Capturas de pantalla (si procede)
#### Comentarios:

