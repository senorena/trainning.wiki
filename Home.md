API CONDOR LABS

-Si se devuelve un 405 se debe devolver un Allow con los métodos que están habilitados 
-Para actualizar parcialmente se debe permitir el acceso tanto por PATCH como POST en este caso se debe proporcionar el id del recurso
-Cuando se acceda a un recurso por GET se debe proporcionar en los atributos del o los objetos el  href que indique como se puede acceder este 
-Cuando se acceda a un sub recurso de un objeto por GET /users/1/addresses se debe debe agregar a estos objetos el href para saber como se puede acceder a su especificación 
-Cuando se elimina un recurso este no debe ser accesible por  ningún método solo se podrá acceder por PATCH para actualizar la bandera de borrado, si la eliminación no devuelve ningún objeto debe devolver un 204 si devuelve un objeto 200 
-Las fechas deben devolverse en Timestamps  ISO 8601 

Búsquedas
Si es una búsqueda se debe usar q /users?q=some+value   y si es de varios recursos /search?q=where+are+my+pants
En las búsquedas se debe tener encuentra que se debe poder dejar filtrar con
* Starts with: ?email=joe*
* Ends with: ?email=*company.com
* Contains: ?email=*foo*
We could also support search by ranges:
GET /users?createdAt=[2015-02-01,2015-05-31]


VERSIONAMIENTO 

-Todas las APIS deben estar versionadas esta version debe ir al final de la especificación de la url /api/v1/users  , también se puede especificar el api desde el dominio api.condorlabs.com/v1/users 
-Se debe devolver los sub recursos con el href actualizado si el recurso cambia para que el cliente no deba hacer ningún cambio en su lógica 
  
PAGINACIÓN

Por defecto y para colecciones grandes, todas las búsquedas deben devolver el primer conjunto de resultados, a menos que el cliente solicite un conjunto específico de datos enviando valores específicos a 
parámetros offset y limit. He aquí algunos ejemplos:
offset: desde - numero de filas a omitir 
limit: cantidad de registros a devolver
Request	Result
GET /users	Returns first page of results with default limit (25) and offset (0)
GET /users?offset=50	Returns third page of results with default page size
GET /users?limit=30	Returns first page of results with page size of 30
GET /users?offset=30&limit=10	Returns fourth page of results with page size of 10
Pagination Object
As a result of a paginated request we must return a pagination object matching the following structure:
Field	Description
href	the URL to the collection.
offset	number of elements skipped.
limit	max number of elements returned.
size	total size of collection.
first	url to first set of elements. Optional
previous	url to previous set of elements. null if first. Optional
next	url to next set of elements. null if no more. Optional
last	url to last set of elements. Optional
items	current set of elements returned.


Ordenación
Para obtener una lista de resultados siguiendo un determinado orden, se debe especificar el parámetro de ordenación:

GET /users?sort=firstName
La api puede admitir la ordenación por varios campos de la siguiente manera

GET /users?sort=nombre,edad
Para realizar una ordenación descendente utilice un guión como prefijo del campo:

GET /users?sort=-age

Count
A veces necesitamos saber el tamaño de la colección sin obtener realmente los datos. Para ello, devuelve una cabecera personalizada con el número total de elementos: X-Total-Count
Luego usa HEAD para obtener las cabeceras sin el cuerpo. Así:

HEAD /users
X-Total-Count: 1251

It also covers searches for free:
HEAD /users?status=active&city=cartagena
X-Total-Count: 300

Con esta técnica se evita la creación de nuevos endpoints sin recursos y tener que añadir capacidades de búsqueda adicionales en él. Así que no hagas esto:

/users/count
/users/count?status=active&city=cartagena

Partial Representations
Optional. Implement only when needed.
What if developers don't need all the attributes we have defined for a given resource? well, they should define the list of fields they need by using the ?fields parameter.
Let's say we are only interested in the user's name and the zip code for all his/her addressees. We got you covered:
GET /users?status=active&fields=name,address.zip

GET /users/123?fields=name,address.zip





