# ¿Cómo funciona el backend de una web?

Imaginad que estáis en un equipo de desarrollo. Vuestro cliente es una tienda online que quiere que al hacer clic en "modificar dirección de facturación", se actualice la base de datos y envíe un correo electrónico a la dirección email del usuario con la confirmación de que se ha modificado la dirección de facturación de la cuenta. ¿Cómo creéis que debería estar organizado ese sistema en el servidor?​

**En grupos de tres:**

## Organización backend

Dibujad un esquema simple que represente cómo imagináis que se organiza el backend para gestionar esta funcionalidad.​

**Preguntas de reflexión:**

- ¿Dónde colocarías el código que recibe la petición del usuario?
- ¿Dónde implementarías la lógica que valida si hay stock disponible?
- ¿Dónde se realizaría la actualización de la base de datos?
- ¿Cómo probarías que todo funciona correctamente?
- ¿Qué problemas podrían surgir si todo ese código estuviera en un solo archivo?​

**Ejemplo de esquema:** 

```mermaid
sequenceDiagram
    Usuario->>Navegador: Botón guardar dirección
    Navegador->>Gestor de peticiones y respuestas: Petición POST guardar dirección
    Gestor de peticiones y respuestas->>BBDD: Persistir cambios
```

## Gestión de cambios:

Ahora imaginad que el cliente pide añadir campos nuevos en la dirección de facturación. Por ejemplo, se ha añadido el campo obligatorio de provincia cuando la dirección pertenece a España.

Haced una lista con todos los cambios que creéis que se deben realizar en la aplicación. 

**Preguntas de reflexión:**

- ¿Pueden estos cambios añadir errores nuevos en la aplicación?
- ¿Pueden estos cambios romper funcionalidades antiguas?
- ¿Qué se puede hacer para validar que no se haya roto nada?
- ¿Creéis que estos cambios se van a subir al repositorio git remoto sobre la rama principal del proyecto? ¿Por qué?


## Presentación:

Preparad una breve explicación (3-5 minutos) para compartir vuestras ideas con el resto de la clase.