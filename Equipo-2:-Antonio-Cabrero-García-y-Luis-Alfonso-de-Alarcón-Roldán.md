**Equipos:**

- Equipo 1: Alex García Lanero y José Antonio Medina García
- Equipo 2: Antonio Cabrero García y Luis Alfonso de Alarcón Roldán
- Equipo 3: Manuel Otero Barbasán y Claudia Teresa Heredia Ceballos
- Equipo 4: Javier Fernández Castillo y Marta Pineda Gisbert
- Equipo 5: Ismael Mesa Zyout y Juan Quirós Portillo

## Nivel de acabado

Es el básico.

## Descripción de la aplicación

Horizon Clouds es un ecosistema social diseñado para optimizar la experiencia de planificación, interacción y descubrimiento de viajes. Con un enfoque modular y basado en microservicios, permite a los usuarios gestionar sus perfiles, compartir itinerarios personalizados, conectarse con amigos y explorar publicaciones y recomendaciones en tiempo real.

Los principales componentes de la aplicación incluyen:

- **Equipo 1: Gestión de Usuarios**  
  Facilita la creación, autenticación y edición de perfiles, así como la conexión entre usuarios a través de sistemas de amistad, seguidores y notificaciones.

- **Equipo 2: Creación y Personalización de Publicaciones**  
  Un espacio donde los usuarios comparten experiencias, fotografías y opiniones sobre destinos y viajes, con funcionalidades interactivas como comentarios, reacciones y reseñas.

- **Equipo 3: Creación y Gestión de Itinerarios**  
  Herramientas para que los usuarios diseñen, organicen y compartan sus planes de viaje, incluyendo recomendaciones personalizadas y opciones de colaboración con otros viajeros.

- **Equipo 4: Servicio de Recomendaciones en Tiempo Real**  
  Proporciona sugerencias dinámicas basadas en las preferencias del usuario, tendencias actuales y ubicación geográfica, mejorando la experiencia de descubrimiento de destinos y actividades.

- **Equipo 5: Analítica y Reportes**  
  Ofrece estadísticas detalladas sobre la interacción de los usuarios con la plataforma, análisis de tendencias de viaje y comportamiento, así como reportes personalizados para mejorar la toma de decisiones y la personalización de contenidos.

Cada equipo se encarga de desarrollar y mantener su respectivo microservicio, asegurando una integración coherente y eficiente dentro del ecosistema Horizon Clouds.

## Descomposicion de microservicios
![401234330-eb27544a-4f65-45b3-b7a8-c187dd9deec6](https://github.com/user-attachments/assets/52ba9bce-5af5-4234-a74c-2a3378cb76e1)

## Diagrama de arquitectura
![401217034-a7f22f44-c3a4-472d-a67c-d8c99b59e78e](https://github.com/user-attachments/assets/99ae7d54-12d8-4ed1-9e44-514f54771d3c)

## Descripción general de la funcionalidad 

El microservicio de publicaciones de experiencias, Publications, consta de tres elementos claves para que los usuarios puedan mostrar en la comunidad de Horizon sus viajes y destinos en los que han pasado sus vacaciones. Estos tres elementos clave son publicar estos destinos a donde han viajado, comentar sobre los destinos que hay en Horizons y poder dar feedback a modo de reacción a cada una de las publicaciones o comentarios.  

## API

### Publicaciones:

**`GET`**
- `/v1/testPublication` :          Listar todas las publicaciones (pruebas)
- `/v1/publications/:id` :         Recupera una publicación por su ID
- `/v1/publications/user/:user` :  Lista las publicaciones de un usuario

**`POST`**
- `/v1/publications` :             Crea una publicación

**`PUT`**
- `/v1/publications/:id` :         Modifica una publicación

**`DELETE`**
- `/v1/publications/:id` :         Borra una publiación

### Comentarios (sobre publicaciones):
**`GET`**
- `/v1/testcomments` :             Listar todos los comentarios (pruebas)
- `/v1/comments/:id` :             Recupera un comentario por su ID
- `/v1/comments/user/:user` :      Lista todos comentarios de un usuario, buscados por la id de usuario (user)
- `/v1/comments/publication/:publication` Lista todos los comentarios de una publicación, buscados por la id de publicación (publication)

**`POST`**
- `/v1/comments` :                 Crea un comentario

**`PUT`**
- `/v1/comments/:id` :             Modifica un comentario

**`DELETE`**
- `/v1/comments/:id` :             Borra un comentario

### Reacciones (sobre publicaciones XOR comentario):
**`GET`**
- `/v1/testReaction` :             Listar todas las reacciones (pruebas)
- `/v1/comments/:id/reactions` :   Lista todas las reacciones sobre un comentario, buscados por el id de comentario (id)
- `/v1/publications/:id/reactions`:Lista todas las reacciones sobre una publicación, buscados por el id de publicación (id)
- `/v1/user/:id/unseen` :          Lista todas las reacciones de un usuario, por id de usuario (id) **que no han sido visualizadas aún** para así ser consumido por la API de notification

**`POST`**
- `/v1/comments/:id/reaction` :    Crea una reacción sobre un comentario, o la borra en el caso que ya exista, a modo de trigger
- `/v1/publications/:id/reaction`: Crea una reacción sobre una publicación, o la borra en el caso que ya exista, a modo de trigger

**`PUT`**
- `/v1/read/reaction/:id` :        Marca una reacción como **vista**, cambiando su **fecha de modificación** para tener constancia de cuándo se vio

## Swagger

![FIS_Horizons_Swagger_Publications](https://github.com/user-attachments/assets/a4741ad8-fb96-4491-b030-52e7f2c1a9cd)
![FIS_Horizons_Swagger_Comments](https://github.com/user-attachments/assets/cc733f20-3968-463e-a8c8-84fa72d59034)
![FIS_Horizons_Swagger_Reactions](https://github.com/user-attachments/assets/17578aa6-2ca8-4722-8391-737bb26b5baa)

## Esquemas

![FIS_Horizons_Schemas](https://github.com/user-attachments/assets/e07e6c3b-07ff-4e3f-9419-1176008e98dd)
. Características del microservicio
El microservicio de Publications hace uso de servicios externos por los cuales guarda los datos en la nube, gestiona una cola de mensajes y autentica a los usuarios. Estos servicios son los definidos a continuación:
1. MongoDB (Base de Datos)
MongoDB es el motor de base de datos NoSQL empleada para guardar información vinculada al módulo de Publications (publicaciones, comentarios y reacciones) de los usuarios.
También hemos integrado Mongo Atlas, lo que permite que los datos se almacenen directamente en los servidores de Mongo en la nube. Contamos con un enlace en nuestro archivo .env que nos facilita el acceso a la cuenta específica donde se encuentran los datos. Además, hemos establecido dos bases de datos distintas: una para desarrollo y otra para pruebas, como se muestra en la imagen.



## Características del microservicio
El microservicio de Publications hace uso de servicios externos que le permiten guardar sus datos en la nube, gestionar una cola de mensajes y autenticar a los usuarios. Estos servicios son los definidos a continuación:

### 1. MongoDB (Base de Datos)
MongoDB es el motor de base de datos NoSQL empleada para guardar información vinculada al módulo de Publications (publicaciones, comentarios y reacciones) de los usuarios.
También hemos integrado Mongo Atlas, lo que permite que los datos se almacenen directamente en los servidores de Mongo en la nube. Contamos con un enlace en nuestro archivo .env que nos facilita el acceso a la cuenta específica donde se encuentran los datos. Además, hemos establecido dos bases de datos distintas: una para desarrollo y otra para pruebas, como se muestra en la imagen.

![FIS_Horizons_MongoAtlas](https://github.com/user-attachments/assets/d5942f47-1497-4107-a316-46476f75a447)

### 2. Kafka (Mensajería y Notificaciones)
Kafka es una plataforma de procesamiento de eventos que se utiliza para la transmisión de datos en tiempo real entre microservicios. El microservicio de Publications está configurado para emitir eventos relacionados con la creación, actualización y eliminación de publicaciones, comentarios y revisiones. Además, Kafka también se utiliza para la integración en tiempo real con otros microservicios como Logger y otros servicios relacionados.

Configuración de Kafka:

•	kafkaEnabled: true

•	kafkaBroker: localhost:9092 (PENDIENTE !! COMPROBAR SI ES EL QUE NOSOTROS TENEMOS)

•	kafkaTopic: logs

•	kafkaServiceName: publications

Este sistema de mensajería permite la comunicación asíncrona entre los microservicios de Publications, Logger y otros servicios, garantizando una integración fluida y en tiempo real. Los eventos generados, como la creación o modificación de reportes, son enviados a través de Kafka para su procesamiento y almacenamiento.

### 3. JWT (Autenticación y Autorización) 
El microservicio de Publications utiliza JSON Web Tokens (JWT) para manejar la autenticación y autorización de los usuarios. Esto garantiza que solo los usuarios autenticados y autorizados puedan crear, editar, o eliminar Publications (Comments y Reactions) dentro del sistema. El uso de JWT permite asegurar el acceso a los datos y funcionalidades del microservicio de manera segura.

Configuración de JWT:

•	Configuración JWT: jwtSecret: horizon-secret

Este enfoque proporciona un sistema robusto de control de acceso, asegurando que los datos sensibles sobre los datos de Publications (Comments y Reactions) estén protegidos y accesibles únicamente por usuarios con permisos específicos. Además, se verifica que el token sea válido antes de ejecutar cualquier operación sobre los datos de Publications, protegiendo así las funcionalidades críticas del sistema.

## Requisitos de microservicio básicos

### 1. API REST con Métodos HTTP Estándar y Manejo de Errores Personalizados 
Ambos microservicios ofrecen una API RESTful que emplea los métodos HTTP estándar: GET, POST, PUT y DELETE para interactuar con los recursos, como las analíticas, los usuarios y las notificaciones. Estos métodos están diseñados para permitir realizar las operaciones básicas de CRUD (Crear, Leer, Actualizar, Eliminar) de forma eficiente y clara.
Además, la API incluye un manejo robusto de errores utilizando códigos de estado HTTP específicos y errores personalizados, lo que facilita la identificación de problemas y mejora la experiencia del usuario.

### 2. Mecanismo de autenticación 
Ambos microservicios utilizan JWT (JSON Web Tokens) para verificar la identidad del usuario y aplicar restricciones. Esto permite un control granular del acceso a la API, garantizando la seguridad.

### 3. Frontend para realizar todas las operaciones de la API
El frontend es la interfaz visible que permite a los usuarios interactuar con la API. Es lo más intuitiva posible, de modo que no se requiera un alto nivel de conocimiento por parte del usuario.

### 4. Despliegue accesible desde la nube (PENDIENTE)

### 5. API accesible con versionado 
El versionado en la API asegura la compatibilidad a lo largo del tiempo y permite implementar cambios sin afectar a usuarios de versiones anteriores.En este proyecto, la API está versionada usando un esquema basado en el prefijo de la ruta, asegurando que los clientes puedan consumir recursos de manera predecible.

Ejemplo:
(PENDIENTE!!!!! )
•	El archivo de rutas analyticRoute.js y reportRoute.js en el microservicio analytics-Reports o el notificationRoute.js en el microservicio de notifications implementan el versionado explícitamente.

### 6. Documentación de operaciones API (petición y respuesta)
La documentación de operaciones de la API es crucial para que los desarrolladores puedan entender y consumir los recursos del sistema de manera correcta. En este proyecto, la documentación describe las peticiones y respuestas de los endpoints del microservicio de Publications (Comments y Reactions). Se detallan los tipos de datos que los usuarios deben enviar y esperar recibir, y se definen las respuestas de error adecuadas.

### 7. Persistencia con MongoDB o NoSQL 
La persistencia en una base de datos NoSQL, como MongoDB, permite almacenar y recuperar los datos de manera eficiente. En este proyecto, MongoDB se usa como la base de datos para persistir Publications, Comments y Reactions asociados a los usuarios. A continuación se detallan las evidencias de cómo se implementa la persistencia utilizando MongoDB. 

Ejemplo:
•	En el archivo connection.js se gestiona la conexión a MongoDB. Se incluye la opción de conectarse a una base de datos en memoria durante las pruebas, lo que permite realizar pruebas unitarias sin necesidad de depender de una base de datos persistente.

### 8. Validación pre-guardado en DB (ej. mongoose) (PENDIENTE, ¿esto es así?
La validación pre-guardado en la base de datos es una práctica crucial para asegurar que los datos cumplen con ciertos requisitos antes de ser persistidos. Se utiliza Mongoose, una librería de modelado de objetos para MongoDB, que permite implementar validaciones directamente sobre los esquemas de datos. Esto asegura que los datos sean correctos y consistentes antes de ser guardados en la base de datos. 
Ejemplo:
•	El archivo reportModel.js define el esquema de los reportes en MongoDB utilizando Mongoose. El esquema incluye validaciones para los campos como userId, type, resourceId y reason. Esto asegura que los datos almacenados en la base de datos cumplan con los requisitos esperados.

### 9. Código fuente en GitHub usando GitHub Flow
Todo el código del proyecto está subido a GitHub y se ha seguido Github flow. Además, se ha hecho uso de Github Actions para compilar código y probar los test

### 10. Imagen Docker del proyecto
Para este requisito, se ha utilizado Docker para empaquetar el microservicio de reportes y analíticas en una imagen contenedora. Docker permite crear un entorno aislado donde la aplicación puede ejecutarse sin depender de la infraestructura subyacente, lo que facilita la distribución y ejecución en diferentes entornos. La imagen Docker se construye a partir del archivo Dockerfile, y luego se sube a un repositorio (Docker Hub) mediante GitHub Actions, como se especifica en el archivo docker.yml.

### 11. Pruebas (positivas y negativas) funciones backend. (PENDIENTE DUDAS)
Para cumplir con este requisito, se ha implementado un conjunto completo de pruebas automatizadas que cubren tanto los casos de uso positivos como negativos para las funciones del backend. Las pruebas las hemos realizado con las funciones de testeo que trae nuevas NodeJS en lugar de utilizar librerías como Jest o similares, y hemos realizado diferentes paquetes de pruebas para cada recurso, contando con más de veinte. 

Estas pruebas aseguran que las funcionalidades del sistema respondan correctamente ante entradas válidas (pruebas positivas) y manejan adecuadamente los errores y condiciones inválidas (pruebas negativas).
Durante estas pruebas, se comprueban los componentes internos, es decir, no se accede a la base de datos para obtener los resultados. Por ello, se utilizan Mocks para simular el comportamiento.

(PENDIENTE DUDAS)
Ejemplos de pruebas creadas para funciones del backend:

Gestión de reportes:
•	Pruebas Positivas: Se garantiza que las Publications, Comments y Reactions se crean correctamente, y por tanto que los documentos anteriormente citados puedan ser obtenidos por su ID, y que se devuelven las respuestas correctas con el formato esperado.
•	Pruebas Negativas: Se verifica que, si se intenta crear un documento (Publication, Comment o Reaction) con datos inválidos o si se intenta acceder a uno de este tipo de documento se informe que no existe y que el sistema devuelva un código de error apropiado (400, 404, etc.).

(PENDIENTE DUDAS)
### 12. Pruebas de integración con la base de datos
Se ha implementado un conjunto robusto de pruebas de integración para garantizar la correcta interacción entre el backend y la base de datos. Para ello, se ha utilizado MongoDB Memory Server, que proporciona un entorno de base de datos MongoDB en memoria, ideal para realizar pruebas sin afectar una base de datos real. Estas pruebas cubren los escenarios de creación, lectura, actualización y eliminación de Publications, Comments y Reactions, asegurando que la integración con la base de datos sea correcta.

Ejemplo:
•	(PENDIENTE DUDAS) En report.test.js se validan pruebas como, por ejemplo, que un reporte se agrega correctamente a la base de datos cuando se envía una solicitud POST con datos válidos. También se prueban la obtención, actualización y eliminación de reportes para asegurar que estas operaciones interactúan correctamente con la base de datos.

## Requisitos de microservicio avanzados

### 1. Implementar un frontend con rutas y navegación
Se ha implementado un frontend que gestiona las diferentes rutas de cada microservicio, de manera que se cree una interfaz de usuario intuitiva y por la que se puede navegar para acceder a las diferentes funciones que ofrece nuestro microservicio.

### 2. Implementar cachés o algún mecanismo para optimizar el acceso a datos de otros recursos
Se incluyen minuciosamente formas de optimización de acceso a datos desde los estados del frontend, de forma que cada vez que hay una escritura, no se vuelve a hacer una petición GET a la API, si no que se actualiza el estado en el frontend con la información escrita (POST, PUT, DELETE).

### 3. Implementar un mecanismo de autenticación basado en JWT o equivalente
Como se ha comentado anteriormente, se ha utilizado JWT como mecanismo de autenticación y autorización. Esta herramienta nos permite restringir el uso de ciertas funciones para aquellos usuarios que no cumplan determinados requisitos.

## Requisitos de aplicación avanzados

### Hacer uso de un sistema de comunicación asíncrono mediante un sistema de cola de mensajes para todos los microservicios.
### Se ha utilizado Kafka como sistema de comunicación asíncrono.
### Disponer el API REST documentado con swagger (OpenAPI).

## Vídeo de demostración 
[Enlace al vídeo]( https://uses0-my.sharepoint.com/:v:/g/personal/luiderol_alum_us_es/EUidxg-8jAJNohhtYK9NPnsB6t02kRD3m5rIaCc79W1xww)

