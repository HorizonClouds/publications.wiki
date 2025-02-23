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

## esquemas

![FIS_Horizons_Schemas](https://github.com/user-attachments/assets/e07e6c3b-07ff-4e3f-9419-1176008e98dd)


## Vídeo de demostración 

[Enlace al vídeo]( https://uses0-my.sharepoint.com/:v:/g/personal/luiderol_alum_us_es/EUidxg-8jAJNohhtYK9NPnsB6t02kRD3m5rIaCc79W1xww)

