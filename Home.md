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

Overriding the HTTP Verbs

solicitud X-HTTP-Method-Override con un valor de cadena que contenga una de las opciones PUT, PATCH o DELETE.

Tenga en cuenta que la cabecera override sólo debe aceptarse en las peticiones POST. Las peticiones GET nunca deben cambiar los datos en el servidor.

Async or Long-Lived Operations

Operaciones asíncronas o de larga duración
A veces las operaciones realizadas contra la API pueden tardar mucho tiempo en completarse. Para este tipo de operaciones no debemos esperar a que la operación se complete para devolver una respuesta. En su lugar debemos devolver una respuesta HTTP 202 aceptada junto con una URL en la cabecera Location donde podamos comprobar el resultado de la operación en un paso posterior.

POST /emails
{
 “from”: me@somewhere.com,
 “subject”: “Hi!”
 “body”: “...”
}
204 Accepted
Location: /emails/23Sd932sSl
{
 “status”: “queued”
}
Later, we can check the progress by using the given location:
GET /emails/23Sd932sSl
Expires: 2014-09-29T18:00:00.000Z
{
 “status”: “sent”
}
The information in the response body could include the percentage of progress of the current operation.

Política de 3 segundos
Los puntos finales de la API nunca deberían tardar más de 3 segundos en responder. Si por alguna razón, la tecnología subyacente no proporciona el nivel de rendimiento requerido,
 entonces hay que considerar el uso de otra cosa. Ahora tenemos varias alternativas, sólo hay que elegir lo adecuado.

Chequeos de salud
Las comprobaciones de salud determinan la disponibilidad del servicio comprobando el estado de los componentes descendentes de los que depende la API. Utilizamos estas respuestas para tomar decisiones operativas para el almacenamiento en caché o la conmutación por error, que son esenciales para nuestro objetivo de proporcionar soluciones de alta disponibilidad.

Punto final de comprobación de la salud de la API: /health

El formato de respuesta de Health Check para las APIs HTTP utiliza el formato JSON y tiene el tipo de medio "application/health+json". Su contenido consta de un único campo raíz obligatorio ("status") y varios campos opcionales:

status. Obligatorio. Indica si el estado del servicio es aceptable o no. Valores posibles:
"pass": saludable.
"fail": no saludable.
"warn": saludable, con algunas preocupaciones.

El valor del campo de estado no distingue entre mayúsculas y minúsculas y está estrechamente relacionado con el código de respuesta HTTP devuelto por el punto final de salud. Para el estado "pass", se debe utilizar un código de respuesta HTTP en el rango 2xx-3xx. Para el estado "fail", debe utilizarse un código de respuesta HTTP en el rango 4xx-5xx. En el caso del estado "warn", los endpoints deben devolver un estado HTTP en el rango 2xx-3xx, y se debe proporcionar información adicional, utilizando campos opcionales de la respuesta.

* version. Optional. Public version of the service.
* output. Optional. It is raw error output, in case of "fail" or "warn" states. This field should be omitted for "pass" state.
* service. Optional. It is a unique identifier of the service, in the application scope. e.g. ..
* description. Optional. It is a human-friendly description of the service.
* instance. Optional. It is a unique identifier of the service's instance (e.g host name).
* checks. Optional. It is an object that provides detailed health statuses of additional downstream systems and endpoints which can affect the overall health of the main API.
    * The key identifying an element in the object should be a unique string within the details section. It MAY have two parts: "{componentName}:{measurementName}". Component name is a human-readable string. Measurement name is the name of the measurement type (possible values: utilization, responseTime, connections, uptime) e.g mongodb-courses:connections
    * componentId. It is a unique identifier of an instance of a specific sub-component/dependency of a service.
    * observedValue. Optional. could be any valid JSON value, such as: string, number, object, array or literal
    * observedUnit. Required if observedValue is present. Clarifies the unit of measurement in which observedUnit is reported.
    * status. Optional. Indicates whether the component status is acceptable or not.
    * time. Optional. It is the date-time, in ISO8601 format, at which the reading of the observedValue was recorded.
    * output. Optional. Component's raw error output, in case of "fail" or "warn" states. This field should be omitted for "pass" state.

Health Check Response: Example
 GET /health HTTP/1.1
     Host: api.component.product.com
     Accept: application/health+json

     HTTP/1.1 200 OK
     Content-Type: application/health+json
     Cache-Control: max-age=3600
     Connection: close
     
      {
         "status":"pass",
         "version":"1",
         "output":"",
         "service":"ec.services.abc",
         "description":"health for ABC service",
         "instance":"api-host-0002",
         "checks":{
            "cassandra:responseTime":[
               {
                  "componentId":"node-0001",
                  "componentType":"datastore",
                  "observedValue":250,
                  "observedUnit":"ms",
                  "status":"pass",
                  "time":"2018-01-17T03:36:48Z",
                  "output":""
               }
            ],
            "cpu:utilization":[
               {
                  "componentId":"api-host-0002",
                  "componentType":"system",
                  "observedValue":85,
                  "observedUnit":"percent",
                  "status":"warn",
                  "time":"2018-01-17T03:36:48Z",
                  "output":""
               }
            ],
            "memory:utilization":[
               {
                  "componentId":"api-host-002",
                  "node":1,
                  "componentType":"system",
                  "observedValue":8.5,
                  "observedUnit":"GiB",
                  "status":"warn",
                  "time":"2018-01-17T03:36:48Z",
                  "output":""
               }
            ]
         }
      }

