# Introducción al Framework Thymeleaf

## ¿Qué es Thymeleaf?

**Thymeleaf** es un **motor de plantillas** para Java muy utilizado en aplicaciones web desarrolladas con **Spring Boot**. Permite generar páginas HTML dinámicas en el servidor, integrando datos del backend directamente en las vistas.

---

## ¿Para qué se utiliza?

- Crear páginas web HTML desde el servidor.
- Integrar datos del controlador en la vista.
- Usar estructuras de control (if, each, etc.) directamente en HTML.
- Reutilizar fragmentos de HTML (layouts, headers, footers...).
- Generar contenido dinámico de forma segura y eficiente.

---

## Ejemplos de sintaxis básica de Thymeleaf

### Inserción de texto

```html
<p th:text="${mensaje}">Texto por defecto</p>
```

## Iteración (bucle)

```html
<tr th:each="cliente : ${listaClientes}">
    <td th:text="${cliente.nombre}">Nombre</td>
</tr>
```


## Condicional

```html
<p th:if="${cliente.vip}">¡Cliente VIP!</p>
```

## Ejemplo de una plantilla

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Listado de Clientes</title>
</head>
<body>
    <h1>Clientes registrados</h1>
    <table>
        <tr>
            <th>Nombre</th>
            <th>Email</th>
        </tr>
        <tr th:each="cliente : ${clientes}">
            <td th:text="${cliente.nombre}">Nombre</td>
            <td th:text="${cliente.email}">Email</td>
        </tr>
    </table>
</body>
</html>
```

---


## Ventajas de Thymeleaf

- Sintaxis intuitiva que se parece al HTML estándar.
- Buena integración con Spring Boot.
- Permite previsualizar plantillas sin necesidad del servidor.
- Fácil de aprender para quienes ya conocen HTML.

---

## Enlaces

- [Página oficial Thymeleaf](https://www.thymeleaf.org/)
