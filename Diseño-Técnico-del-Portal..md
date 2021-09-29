# 1. Introducción


El Portal Web ha seguido un desarrollo denominado “Full Stack”. En el que una única persona se encarga de desarrollar el software tanto del cliente como del servidor. Definir las ventajas e inconvenientes de este enfoque y de cada uno de los “Stack” no está en el alcance de este proyecto, pero si indicaré cuales son los Stack más conocidos:

![Comparativa entre los distintos Stack tecnológicos.](https://user-images.githubusercontent.com/66137148/135251658-98a87dab-dd3a-4fa8-a423-9837eac17f7c.png)


El portal desarrollado en este proyecto está basado en el Stack javascript comúnmente conocido como MERN (MongoDB, Express, React y Node.js). En los siguientes apartados se indicarán los detalles más importantes de su implementación (Backend y Frontend), cómo se ha llevado a cabo su despliegue y finalmente, las pruebas de aceptación/rendimiento de la aplicación.

![Pila tecnológica llamada MERN](https://user-images.githubusercontent.com/66137148/135252840-9d7c5572-7981-405f-b092-d191c66aeb76.png)


# 2. Implementación


Las tecnologías más importantes usadas en el Portal son las indiadas en la siguiente tabla:

![Resumen tecnológico del proyecto](https://user-images.githubusercontent.com/66137148/135253194-40e7ffbe-3022-4e60-bb25-12d1ff46e372.png)


##  2.1 Backend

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

