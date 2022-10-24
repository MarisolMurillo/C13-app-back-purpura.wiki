## El usuario público (*sin rol*) puede:
* Ver las noticias
* Ver los artículos

***

## El usuario estudiante (*STUDENT_ROLE*) puede:
* Hacer todo lo del usuario público
* Hacer login en la app
* Hacer logout en la app
* Visualizar la ruta académica en la que se encuentra
* Visualizar los módulos de la ruta académica en la que se encuentra
* Modificar algunos de sus datos (Todos excepto nombre, tipo de documento y número de documento)

***

## El usuario administrador(*ADMIN_ROLE*) puede:
* Hacer todo lo del usuario estudiante
* Hacer login en la app
* Hacer logout en la app
* Gestionar (CRUD) usuarios (STUDENT_ROLE)
* Gestionar (CRUD) usuarios administrativos (ADMIN_ROLE)
* Gestionar (CRUD) noticias
* Gestionar (CRUD) artículos
* Gestionar (CRUD) carreras
* Gestionar (CRUD) módulos

(*La eliminación de los documentos será en modo soft delete*)