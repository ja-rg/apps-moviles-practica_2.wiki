# API de Registro y Autenticación de Usuarios

Este servicio REST se utiliza para gestionar el **registro** y el **inicio de sesión** de los usuarios a través de dos endpoints principales: `register.php` y `login.php`. A continuación, se describen los detalles de cada endpoint.

---

## Registro de Usuarios

### Endpoint
- **URL**: `http://monsterballgo.com/api/register.php`
- **Método**: `POST`

### Parámetros
Se deben enviar los siguientes parámetros en el cuerpo de la solicitud (form-data o x-www-form-urlencoded):

| Parámetro   | Tipo   | Descripción                              |
|-------------|--------|------------------------------------------|
| `token`     | String | Token de seguridad para validar la solicitud (en este caso: "code37"). |
| `id`        | String | Identificación única del usuario.         |
| `username`  | String | Nombre de usuario (debe ser único).       |
| `pass`      | String | Contraseña del usuario (se recomienda enviarla encriptada). |
| `firstname` | String | Primer nombre del usuario.                |
| `lastname`  | String | Apellido del usuario.                    |
| `email`     | String | Dirección de correo electrónico del usuario. |

### Ejemplo de Solicitud
```bash
POST http://monsterballgo.com/api/register.php

Body:
  token=code37
  id=124578999
  username=AAron99
  pass=d8578edf8458ce06fbc5bb76a58c5ca4
  firstname=Aaron
  lastname=Apellido
  email=aaron99@example.com
```

### Respuesta Exitosa
Si el registro es exitoso, el servicio devuelve un JSON con la siguiente estructura:

```json
{
    "username": "AAron99",
    "id": "124578999",
    "email": "aaron99@example.com"
}
```

### Respuesta en Caso de Error
En caso de que ocurra un error durante el registro, el servicio devuelve un JSON con detalles del error, que incluye el error de MySQL y la consulta fallida:

```json
{
    "error": "Descripción del error de MySQL",
    "query": "Consulta que falló"
}
```

---

## Inicio de Sesión

### Endpoint
- **URL**: `http://monsterballgo.com/api/login.php`
- **Método**: `POST`

### Parámetros
Se deben enviar los siguientes parámetros en el cuerpo de la solicitud (form-data o x-www-form-urlencoded):

| Parámetro   | Tipo   | Descripción                              |
|-------------|--------|------------------------------------------|
| `token`     | String | Token de seguridad para validar la solicitud (en este caso: "code37"). |
| `user`      | String | Nombre de usuario del usuario registrado. |
| `pass`      | String | Contraseña del usuario (se recomienda enviarla encriptada). |

### Ejemplo de Solicitud
```bash
POST http://monsterballgo.com/api/login.php

Body:
  token=code37
  user=aaron99
  pass=d8578edf8458ce06fbc5bb76a58c5ca4
```

### Respuesta Exitosa
Si el inicio de sesión es exitoso, el servicio devuelve un JSON con la información del usuario, como el nombre de usuario, ID, correo electrónico y otros detalles:

```json
{
    "username": "AAron99",
    "id": "124578999",
    "xp": "0",
    "email": "aaron99@example.com",
    "credits": "0",
    "firstname": "Aaaron",
    "lastname": "Apellido",
    "pfp_url": "http://monsterballgo.com/media/usr/default.png"
}
```

### Respuesta en Caso de Error
En caso de que las credenciales sean incorrectas o ocurra otro error, se devolverá una respuesta con el error correspondiente. Aunque este no ha sido especificado en el ejemplo, típicamente puede ser algo como:

```json
{
    "error": "Credenciales incorrectas"
}
```

---

## Notas
- **Seguridad**: La contraseña debe estar encriptada antes de enviarse en ambas solicitudes (`register.php` y `login.php`).
- **Manejo de Errores**: Es importante manejar los errores de la API correctamente para que el usuario reciba retroalimentación clara.
- **Formato de Solicitud**: Se recomienda utilizar `form-data` o `x-www-form-urlencoded` para enviar los parámetros a la API.