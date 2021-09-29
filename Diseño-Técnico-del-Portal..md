# 1. Introducción


El Portal Web ha seguido un desarrollo denominado “Full Stack”. En el que una única persona se encarga de desarrollar el software tanto del cliente como del servidor. Definir las ventajas e inconvenientes de este enfoque y de cada uno de los “Stack” no está en el alcance de este proyecto, pero si indicaré cuales son los Stack más conocidos:

![Comparativa entre los distintos Stack tecnológicos.](https://user-images.githubusercontent.com/66137148/135251658-98a87dab-dd3a-4fa8-a423-9837eac17f7c.png)


El portal desarrollado en este proyecto está basado en el Stack javascript comúnmente conocido como MERN (MongoDB, Express, React y Node.js). En los siguientes apartados se indicarán los detalles más importantes de su implementación (Backend y Frontend), cómo se ha llevado a cabo su despliegue y finalmente, las pruebas de aceptación/rendimiento de la aplicación.

![Pila tecnológica llamada MERN](https://user-images.githubusercontent.com/66137148/135252840-9d7c5572-7981-405f-b092-d191c66aeb76.png)


# 2. Implementación


Las tecnologías más importantes usadas en el Portal son las indiadas en la siguiente tabla:

![Resumen tecnológico del proyecto](https://user-images.githubusercontent.com/66137148/135253194-40e7ffbe-3022-4e60-bb25-12d1ff46e372.png)


##  2.1 Backend

### 2.1.1 Capa web: servidor REST

La librería Express de NodeJS ha sido la elegida para realizar el servidor RESTFul que atenderá todas las peticiones HTTP/HTTPS que vayan dirigidas al microservicio de la aplicación. Su URI base es https://mighee.herokuapp.com/OASService/ws/v1/oas. Este endpoint distingue dos tipos de peticiones según su origen:
A. ConorigenAPP:devuelvelosdatosadaptadosalPortal.Paraidentificarlasllamadas de este tipo hay que indicar en la cabecera de la petición HTTP un token predeterminado: “??????????”. Para que se muestren estos datos se debe incluir siempre estas cabeceras.
B. Con origen Web Service: adapta los datos de la vista de MongoDB para que solo devuelva los datos de interés que no están asociados a la aplicación. Para solicitar los datos de este tipo es necesario incluir en las cabeceras de la aplicación un token de acceso personal creado desde la web de GitHub. Un enlace donde se explica como crear este tipo de token, se muestra en la siguiente dirección web [54]:
El correcto parámetro de la cabecera se puede visualizar en la ilustración 40. Como podemos ver su nombre es “Authorization” y su valor es “token valorTOKENgeneradoGITHUB”. El campo valorTOKENgeneradoGITHUB es el valor del token generado siguiendo el enlace anterior.

![Cabecera con Token para Web Service](https://user-images.githubusercontent.com/66137148/135253797-b68fd4ad-0241-47b8-bddd-0e4291dc2e2a.png)


El paquete “src/serverFiles/apiWsExpressForMongoDB”. Contiene el microservicio REST con todas las peticiones a la base de datos de MongoDB. A continuación, una tabla con la información más importante de cada API.

![Especificación del método GET de la ruta "/oas" del microservicio](https://user-images.githubusercontent.com/66137148/135254750-e9e5d4a3-63a5-4b2f-bda3-487b6f535ee9.png)


![Especificación del método GET de la ruta "/oas/:idOAS" del microservicio](https://user-images.githubusercontent.com/66137148/135255575-c3e09dc3-6d01-4f66-9ef5-c34b4457c917.png)

![Especificación del método POST de la ruta "/oas" del microservicio](https://user-images.githubusercontent.com/66137148/135255901-5535d7f4-1ebe-4886-a5dc-bef00e5720ab.png)

![Especificación del método PUT de la ruta "/oas/:idOAS" del microservicio](https://user-images.githubusercontent.com/66137148/135256319-d710252a-0e75-4c08-9031-33a3f668ab25.png)



![Especificación del método DELETE de la ruta "/oas/" del microservicio](https://user-images.githubusercontent.com/66137148/135256851-ca41c6cf-8427-4e77-bacd-7da6620bafd6.png)


![Especificación del método DELETE de la ruta "/oas/:idOAS" del microservicio](https://user-images.githubusercontent.com/66137148/135257319-67acbfc5-c0f6-42af-baaa-5aded2f96974.png)

![Resumen de los códigos de estado del servidor implementados](https://user-images.githubusercontent.com/66137148/135257652-17d1bd5e-d2ad-48cd-acc5-3ab03c7b8001.png)




El paquete “src/serverFiles/apiExpressForExternalRequest”. Contiene la API REST con todas las llamadas que no van dirigidas a la base de datos de MongoDB y que se necesita en la aplicación (Autenticación, etc).


![](https://user-images.githubusercontent.com/66137148/135258071-a9cff124-e867-4faa-8dac-7dc00386142d.png)


![](https://user-images.githubusercontent.com/66137148/135258189-f5097ffa-4662-4f02-9c95-fbbaaad12164.png)


### 2.1.2 Capa de acceso a datos


Para guardar los datos en MongoDB se ha seguido una estrategia que favorecerá una alta consistencia y disponibilidad en el terorema CAP (Consistencia, Disponibilidad y Tolerancia a fallos). Es muy probable que si guardamos en cada elemento de la base de datos todo lo referente a un usuario concreto, este contenido se guarde en un mismo nodo de un clúster y por tanto, cuando se produzcan escrituras o actualizaciones en los OAS asociados a un usuario dichas modificaciones favorecerán la disponibilidad y consistencia de las lecturas que se realicen posteriormente (por estar contenidos todos los datos en un mismo nodo). Un ejemplo de todos los campos que he guardado en cada elemento de base de datos lo podemos ver en la siguiente imagen:

![](https://user-images.githubusercontent.com/66137148/135258514-3a4850ed-4590-4346-b2e3-c08b928283cb.png)


Los campos más importantes son los siguientes:
1) key: representa el usuario de GitHub y debe ser único en toda la base de datos
2) secuenciaOAS: representa una secuencia que se va incrementando en cada nueva
inserción.
3) conjuntoOAS: array con todos los OAS que tiene asociado un usuario. Los campos más
importantes que contiene cada elemento de este array son: idOAS (representa el id de ese OAS), oasDetalle (contiene entre otras cosas las especificaciones OAS y SLA4OAI asociadas a ese elemento).


Aunque la estructura de datos anterior mejora la disponibilidad y consistencia de los datos, a la hora de mostrar (y buscar) la información de los OAS en las páginas del Portal, esta estructura no favorece su integración con dichas páginas porque los datos que se necesitarían en el portal sería más bien un listado de elementos OAS y no un listado de usuario con todos sus respectivos elementos OAS. Para solucionar este problema se ha diseñado una vista que transforma la estructura inicial en una nueva estructura que evita tener que realizar ninguna adaptación entre los datos de base de datos y el Portal desarrollado. Para llevar a cabo la vista hemos utilizado la herramienta “MongoDB Compass” que permite la iteración con la base de datos por medio de un conjunto de transformaciones sobre la estructura inicial de datos. Las transformaciones realizadas son las siguientes:


![](https://user-images.githubusercontent.com/66137148/135258767-4d942e94-1f53-4f2d-9fb1-5b5f2bdc95ba.png)

![](https://user-images.githubusercontent.com/66137148/135258880-a664c017-c65d-4116-a67d-c2ca2148420d.png)

![](https://user-images.githubusercontent.com/66137148/135259091-cc73d3b9-62e7-4cdd-bf55-5336a614558c.png)


