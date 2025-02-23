Welcome to the publications wiki!
# Equipo 2: Antonio Cabrero García y Luis Alfonso de Alarcón Roldán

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
![FIS_Horizons_Equipo](https://github.com/user-attachments/assets/bc5606e7-7232-4408-a6a3-60fef8affcdc)


## Diagrama de arquitectura
![FIS_Horizons_arquitectura](https://github.com/user-attachments/assets/8de48d6c-3d2f-4ef7-9e5d-08f7f8473296)

# Descripción de las APIs Rest del equipo 2
## publications (micro-servicio ; backend)
---

## Estructura del proyecto
Layout del proyecto, las partes en azul son los ficheros añadidos/modificados de la plantilla.

```diff
.
├── src                          # Source code
│   ├── api
│   │   └── oas.yaml             # API documentation in OpenAPI format
│   ├── controllers 
│   │   └──@@ commentController.js @@
│   │   └── exampleController.js
│   │   └──@@ publicationController.js @@
│   │   └──@@ reactionController.js @@
│   ├── middlewares
│   ├── models
│   │   └──@@ commentModel.js @@     # Mongoose model (comentarios en publicación)
│   │   └── exampleModel.js      # Mongoose model (example provided)
│   │   └──@@ publicationModel.js @@ # Mongoose model (publicación)
│   │   └──@@ reactionModel.js @@    # Mongoose model (reacciones en general)
│   ├── requests
│   │   └──@@ comments.rest @@       # Peticiones REST (comentarios)
│   │   └──@@ publication.rest @@    # Peticiones REST (publicaciones)
│   │   └──@@ reactions.rest @@      # Peticiones REST (reacciones)
│   ├── routes
│   │   └──@@ commentRoute.js @@     # API route definitions
│   │   └── exampleRoute.js      # API route definitions
│   │   └──@@ publicationRoute.js @@ # API route definitions
│   │   └──@@ reactionRoute.js @@    # API route definitions
│   ├── services
│   │   └──@@ commentService.js @@
│   │   └── exampleModel.js
│   │   └──@@ publicationService.js @@
│   │   └──@@ reactionService.js @@
│   ├── test                     # Unit and integration tests
│   │   ├── example.test.js
│   │   └── setup.test.js
│   ├── utils
│   ├──@@ server.js @@               # Main server file
│   └── swagger.js               # Swagger setup for API documentation
├── Dockerfile                   # Docker configuration for containerization
├── LICENSE                      # License file
├── README.md                    # Documentation
├── nodemon.json                 # Nodemon configuration for auto-restarts
├── package.json                 # Project dependencies and scripts
└── projectstructurefoldersandfiles.md  # File detailing the folder structure
```

---

## API ENDPOINTS

### Publicaciones:

**`GET`**
- `/testPublication` :          Listar todas las publicaciones (pruebas)
- `/publications/:id` :         Recupera una publicación por su ID
- `/publications/user/:user` :  Lista las publicaciones de un usuario
**`POST`**
- `/publications` :             Crea una publicación
**`PUT`**
- `/publications/:id` :         Modifica una publicación
**`DELETE`**
- `/publications/:id` :         Borra una publiación

### Comentarios (sobre publicaciones):
**`GET`**
- `/testcomments` :             Listar todos los comentarios (pruebas)
- `/comments/:id` :             Recupera un comentario por su ID
- `/comments/user/:user` :      Lista todos comentarios de un usuario, buscados por la id de usuario (user)
- `/comments/publication/:publication` Lista todos los comentarios de una publicación, buscados por la id de publicación (publication)
**`POST`**
- `/comments` :                 Crea un comentario
**`PUT`**
- `/comments/:id` :             Modifica un comentario
**`DELETE`**
- `/comments/:id` :             Borra un comentario

### Reacciones (sobre publicaciones XOR comentario):
**`GET`**
- `/testReaction` :             Listar todas las reacciones (pruebas)
- `/comments/:id/reactions` :   Lista todas las reacciones sobre un comentario, buscados por el id de comentario (id)
- `/publications/:id/reactions`:Lista todas las reacciones sobre una publicación, buscados por el id de publicación (id)
- `/user/:id/unseen` :          Lista todas las reacciones de un usuario, por id de usuario (id) **que no han sido visualizadas aún** para así ser consumido por la API de notification
**`POST`**
- `/comments/:id/reaction` :    Crea una reacción sobre un comentario, o la borra en el caso que ya exista, a modo de trigger
- `/publications/:id/reaction`: Crea una reacción sobre una publicación, o la borra en el caso que ya exista, a modo de trigger
**`PUT`**
- `/read/reaction/:id` :        Marca una reacción como **vista**, cambiando su **fecha de modificación** para tener constancia de cuándo se vio


---

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

By following these steps, you should have a functional Product Management microservice up and running. This example covers the setup for managing products, but you can use the same structure and process to build any other microservice for the HorizonClouds project or other MERN-based applications
