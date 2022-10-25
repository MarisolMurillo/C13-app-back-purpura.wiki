Es recomendado mirar el cuadro resumen antes de realizar interacciones [formas de enviar y recibir datos en las peticiones](https://github.com/MarisolMurillo/C13-app-back-purpura/wiki/Formas-de-enviar-y-recibir-datos-en-las-peticiones/_edit).

### Usuarios ``/api/users``

N° | Servicio | Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | getUsers | ``/ ``| GET |   | ``from=0 lot=10``
2 | getDeletedUsers | ``/`` | GET |   | ``*status=false from=0 lot=10`` |  
3 | getUsersByRole | ``/role`` | GET | ``role`` | ``from=0 lot=10`` |  
4 | getUsersByCareer | ``/career`` | GET | ``career`` | ``from=0 lot=10`` |  
5 | getUsersByCourse | ``/course`` | GET | ``course`` | ``from=0 lot=10``
6 | getCurrentUser | ``/logged`` | GET |   |   |  
7 | getUserById | ``/id`` | GET | ``id`` |   |  
8 | getUserByDocNum | ``/docNum`` | GET | ``docNum`` |   |  
9 | addUser | ``/`` | POST |   |   | ``user``
10 | updateUser | ``/id`` | PUT | ``id`` |   | ``user``
11 | deleteUser | ``/id`` | DELETE | ``id``

* *Cada lista estará paginada con 10 unidades por defecto*

***
```JSON
{
  "user": {
    "fullName": "Nombres y apellidos",
    "typeDocument": "C.C",
    "documentNumber": "123456789",
    "email": "uncorreovalido@gmail.com",
    "password": "123456",
    "username": "Apodo o nickname",
    "address": "Cr 11 36 22 - Medellín",
    "avatar_url": "Una url de una imagen", // Por validar
    "role": "STUDENT_ROLE"
  }
}
```
***
```JSON
{
  "returnedUser": {
    "address": "Cr 11 36 22 - Medellín",
    "avatar_url": "La url de la imagen en cloudinary",
    "created_at": 123246543213,
    "documentNumber": "123456789",
    "email": "uncorreovalido@gmail.com",
    "fullName": "Nombres y apellidos",
    "id": "un id válido de Mongo",
    "modified_at": 456132465462,
    "role": "STUDENT_ROLE",
    "status": true,
    "typeDocument": "C.C",
    "username": "Apodo o nickname"
  }
}
```
***
### Autentificación ```/api/auth```

N° | Servicio | Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | login |``/login`` | POST |   |   | ``credentials``

***
```JSON
{
  "credentials": {
    "email/username": "emailvalido@gmail.com/nickname",
    "password": "123456",
  }
}
```
```JSON
{
  "response": {
    "token": "Un token válido"
  }
}
```
***
### Artículos ``/api/articles``

N° | Servicio | Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | getArticles | ``/`` | GET |   | ``from=0 lot=5`` |  
2 | getDeletedArticles | ``/`` | GET |   | ``*status=false from=0 lot=5`` |  
3 | getArticleById | ``/id`` | GET | ``id`` |   |  
4 | addArticle | ``/`` | POST |   |   | ``article``
5 | updateArticle | ``/id`` | PUT | ``id`` |   | ``article``
6 | deleteArticle | ``/id`` | DELETE | ``id``

* *Listas paginadas con 5 unidades por defecto*
***
```JSON
{
  "article": {
    "title": "Un título",
    "description": "Una descripción",
    "userId": "Un id válido Mongo de usuario"
  }
}
```
```JSON
{
  "returnedArticle": {
    "created_at": 123246543213,
    "description": "Una descripción",
    "id": "un id válido de Mongo",
    "modified_at": 456132465462,
    "status": true,
    "title": "Un título",
    "userId": "Un id válido Mongo de usuario"
  }
}
```
***

### Noticias  ```/api/novelties```

N° | Servicio | Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | getNovelties | ``/`` | GET |   | ``from=0 lot=5`` |  
2 | getDeletedNovelties | ``/`` | GET |   | ``*status=false from=0 lot=5`` |  
3 | getNoveltyById | ``/id`` | GET | ``id`` |   |  
4 | addNovelty | ``/`` | POST |   |   | ``novelty``
5 | updateNovelty | ``/id`` | PUT | ``id`` |   | ``novelty``

* *Listas paginadas con 5 unidades por defecto*
***
```JSON
{
  "novelty": {
    "title": "Un título",
    "description": "Una descripción",
    "imgUrl": "Una url de una imagen", // Por validar
    "userId": "Un id válido Mongo de usuario"
  }
}
```
```JSON
{
  "returnedNovelty": {
    "created_at": 123246543213,
    "description": "Una descripción",
    "id": "un id válido de Mongo",
    "imgUrl": "La url de la imagen en cloudinary",
    "modified_at": 456132465462,
    "title": "Un título",
    "userId": "Un id válido Mongo de usuario"
  }
}
```
***
### Cursos ``/api/courses``

N° | Servicio | Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | getCourses |`` /`` | GET |   | ``from=0 lot=5`` |  
2 | getDeletedCourses | ``/`` | GET |   | ``*status=false from=0 lot=5`` |  
3 | getCourseById | ``/id`` | GET | ``id`` |   |  
4 | addCourse | ``/`` | POST |   |   | ``course``
5 | updateCourse |   | ``/id`` | PUT | ``id`` |  
6 | deleteCourse |   | ``/id`` | DELETE | ``id``

* *Listas paginadas con 5 unidades por defecto*
```JSON
{
  "course": {
    "name": "Un nombre",
    "description": "Una descripción",
    "duration": 3,
    "maxCapacity": 30,
    "minCapacity": 15
  }
}
```
```JSON
{
  "returnedCourse": {
    "created_at": 123246543213,
    "description": "Una descripción",
    "duration": 3,
    "id": "un id válido de Mongo",
    "maxCapacity": 30,
    "minCapacity": 15,
    "modified_at": 456132465462,
    "name": "Un nombre"
  }
}
```
***
### Carreras ```/api/careers```

N° | Servicio | Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | getCareers | ``/`` | GET |   | ``from=0 lot=5`` |  
2 | getDeletedCareers | ``/`` | GET |   | ``*status=false from=0 lot=5``|  
3 | getCareerById | ``/id`` | GET | ``id`` |   |  
4 | addCareer | ``/`` | POST |   |   | ``career``
5 | updateCareer | ``/id`` | PUT | ``id`` |   | ``career``
6 | addUsersToCareerById | ``/addUsers/id`` | PATCH | ``id`` |   | ``users``
7 | removeUsersToCareerById | ``/removeUsers/id`` | PATCH | ``id`` |   | ``users``
8 | addCoursesToCareerById | ``/addCourses/id`` | PATCH | ``id`` |   | ``courses``
9 | removeCoursesToCareerById | ``/removeCourses/id`` | PATCH | ``id`` |   | ``courses``
10 | deleteCareer | ``/id`` | DELETE | ``id``

* *Listas paginadas con 5 unidades por defecto*

```JSON
{
  "career": {
    "name": "Un nombre",
    "description": "Una descripción",
    "cohort": "Año cohorte y número",
    "duration": 16,
    "maxCapacity": 30,
    "minCapacity": 15
  }
}
```
```JSON
{
  "retunedCareer": {
    "created_at": 123246543213,
    "cohort": "Año cohorte y número",
    "coursesList": [],
    "description": "Una descripción",
    "duration": 16,
    "id": "un id válido de Mongo",
    "name": "Un nombre",
    "maxCapacity": 30,
    "minCapacity": 15,
    "modified_at": 456132465462,
    "usersList": []
  }
}
```
```JSON
{
  "users": [
    {
      "id": "Un id válido Mongo de usuario"
    },
    {
      "id": "Otro id válido Mongo de usuario"
    }
  ]
}
```
```JSON
{
  "retunedCareer": {
    "created_at": 123246543213,
    "cohort": "Año cohorte y número",
    "coursesList": [],
    "description": "Una descripción",
    "duration": 16,
    "id": "un id válido de Mongo",
    "name": "Un nombre",
    "maxCapacity": 30,
    "minCapacity": 15,
    "modified_at": 456132465462,
    "usersList": [
      {
        "id": "Un id válido Mongo de usuario"
      },
      {
        "id": "Otro id válido Mongo de usuario"
      }
    ]
  }
}
```
```JSON
{
  "courses": [
    {
      "id": "Un id válido Mongo de curso"
    },
    {
      "id": "Otro id válido Mongo de curso"
    }
  ]
}
```
```JSON
{
  "retunedCareer": {
    "created_at": 123246543213,
    "cohort": "Año cohorte y número",
    "coursesList": [
      {
        "id": "Un id válido Mongo de curso"
      },
      {
        "id": "Otro id válido Mongo de curso"
      }
    ],
    "description": "Una descripción",
    "duration": 16,
    "id": "un id válido de Mongo",
    "name": "Un nombre",
    "maxCapacity": 30,
    "minCapacity": 15,
    "modified_at": 456132465462,
    "usersList": [
      {
        "id": "Un id válido Mongo de usuario"
      },
      {
        "id": "Otro id válido Mongo de usuario"
      }
    ]
  }
}
```