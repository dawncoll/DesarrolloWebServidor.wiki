# Nuevos Casos de Uso para la Aplicación "Librería"

Actualmente, la aplicación solo dispone de las funcionalidades **listar autores** y **crear autores**. 

A lo largo de esta práctica se irán ampliando las funcionalidades implementadas. 

Cada nuevo evolutivo puede implicar modificar/crear plantillas de thymeleaf, añadir/modificar controladores, servicios, entidades, mappers, repositorios, etc. Antes de implementar se requerirá hacer un pequeño análisis de que implicaciones hay. También para cada funcionalidad se deberá de tener en cuenta las validaciones de los campos introducidos por los usuarios, los mensajes de error, etc.

Recordad de probar todos los códigos mediante pruebas unitarias y validar la cobertura de estas.

A continuación se detallan **posibles casos de uso adicionales** para desarrollar. En clase se pueden plantear de otras distintas:

---

## 1. Editar autor existente

**Descripción:** Permitir modificar los datos de un autor previamente registrado.

---

## 2. Listar libros 

**Descripción:** Mostrar todos los libros registrados en el sistema de manera paginada

---

## 3. Crear libro nuevo

**Descripción:** Permitir registrar un nuevo libro en el sistema.

---

## 4. Editar libro

**Descripción:** Modificar los datos de un libro existente.

---

## 5. Eliminar libro

**Descripción:** Eliminar un libro por su identificador.

---

## 6. Buscar libros por título o autor

**Descripción:** Añadir un formulario en el listado paginado de libros para buscar libros por título o autor.

---

## 7. Ver detalle de un libro

**Descripción:** Mostrar en una vista individual los detalles completos de un libro.

---

## 8. Buscar autores por nombre o apellido

**Descripción:** Añadir un formulario para buscar autores en el listado paginado de autores nombre o apellido.

---

## 9. Crear Editor nuevo

**Descripción:** Permitir registrar un nuevo editor en el sistema.

---

## 10. Editar Editor

**Descripción:** Modificar los datos de un editor existente.

---

## 11. Listar Editores

**Descripción:** Mostrar todos los editores registrados en el sistema de manera paginada

---

## 12. Relacionar Libro con la entidad Editor

**Descripción:** Eliminar el campo editor de cadena de texto de Libro y crear la nueva relación con Editor.

---

## 13. Buscar editores por nombre o título de libro editado

**Descripción:** Añadir un formulario para buscar editores  en el listado paginado de editores nombre  o título de libro editado.

---

## 14. Crear pedidos de libros

**Descripción:** Permitir registrar pedidos de libros de un clientes. 

---



##  Recordad

- Antes de empezar la implementación se debéis hacer un pequeño análisis para saber todas las partes que se ven afectadas:
    - Vistas, controladores, mappers, validadores, formateadores, servicios, repositorios, entidades, modelos, etc.
- Revisad que realmente la lógica de negocio no cuele a las capas de presentación: 
    - Las vistas y los controladores NO saben sobre lógica de negocio.
- Reutilizad formularios y fragmentos HTML cuando sea posible.
- Aplicad validaciones en los formularios siempre que sea necesario.
- Incorporad mensajes de éxito/error tras las operaciones.
- Y sobretodo... Probad y evaluad que vuestras implementaciones sean correctas.

