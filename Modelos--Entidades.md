### Importante:
Se usara la librería [Mongoose](https://mongoosejs.com/) por lo que todos los (modelos - entidades) tendrán el campo ``id``  tipo ObjectId 

### Usuario ``user``
```javascript
{
  fullName: {
    type: String,
    required: true,
  },
  typeDocument: {
    type: String,
    required: true,
    enum: ['C.C', 'T.I', 'T.E']
  },
  documentNumber: {
    type: String,
    required: true,
    unique: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  },
  password: {
    type: String,
    required: true,
  },
  username: {
    type: String,
    required: true,
    unique: true
  },
  address: {
    type: String,
    required: true,
  },
  avatar_url: {
    type: String,
    required: true,
  },
  role: {
    type: String,
    required: true,
    enum: ['ADMIN_ROLE', 'STUDENT_USER']
  },
  status: {
    type: Boolean,
    default: true
  },
  created_at: {
    type: Datetime,
    default: now()
  },
  modified_at: {
    type: Datetime,
    default: now()
  },
}
```
***
### Artículo ``article``
Los artículos son los medios para contar quiénes somos.

```javascript
{
  tittle: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  userId: {
    type: ObjectId,
  },
  status: {
    type: Boolean,
    default: true
  },
  created_at: {
    type: Datetime,
    default: now()
  },
  modified_at: {
    type: Datetime,
    default: now()
  },
}
```
***

### Noticia ``novelty``
Se le asignó el nombre *novelty* ya que la palabra [new](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new) es reservada en el lenguaje `` JS ``.

```javascript
{
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  imgUrl: {
    type: String,
    required: true,
  },
  userId: { //autor
    type: ObjectId,
    required: true,
  },
  status: {
    type: Boolean,
    default: true
  },
  created_at: {
    type: Datetime,
    default: now()
  },
  modified_at: {
    type: Datetime,
    default: now()
  },
}
```
***
### Curso ``course``

```javascript
{
  name: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  // Duración semanas
  duration: {
    type: Number,
    required: true,
  },
  maxCapacity: {
    type: Number,
    required: true,
  },
  minCapacity: {
    type: Number,
    required: true,
  },
  status: {
    type: Boolean,
    default: true
  },
  created_at: {
    type: Datetime,
    default: now()
  },
  modified_at: {
    type: Datetime,
    default: now()
  },
}
```
***

### Carrera ``career``

```javascript
{
  name: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  cohort: {
    type: String,
    required: true,
  },
  duration: { // Por semana
    type: Number,
    required: true,
  },
  maxCapacity: {
    type: Number,
    required: true,
  },
  minCapacity: {
    type: Number,
    required: true,
  },
  coursesList: {
    type: Array, // Lista de objectId de cursos
    required: true,
  },
  usersList: {
    type: Array, // Lista de objectId de usuarios
    required: true,
  },
  status: {
    type: Boolean,
    default: true
  },
  created_at: {
    type: Datetime,
    default: now()
  },
  modified_at: {
    type: Datetime,
    default: now()
  },
}
```