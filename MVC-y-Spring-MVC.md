# Patrón MVC y su Implementación en Spring MVC

Este documento forma parte del material de apoyo para el módulo **Desarrollo Web en Entorno Servidor** del ciclo formativo de grado superior en **Desarrollo de Aplicaciones Web**.

## 🔹 Introducción al Patrón MVC

El patrón **MVC** (**Modelo - Vista - Controlador**) es un modelo de arquitectura de software que separa una aplicación en tres componentes principales:

- **Modelo**: Gestiona los datos, la lógica de negocio y las reglas de la aplicación.
- **Vista**: Es la representación visual de los datos del modelo. La interfaz de usuario.
- **Controlador**: Recibe las entradas del usuario, las procesa (habitualmente mediante el modelo) y actualiza la vista.

```mermaid
graph LR
    A[Usuario] -->|Solicita acción| C(Controlador)
    C --> M(Modelo)
    M --> V(Vista)
    V -->|Muestra resultado| A
```

### ⚠️ Nota importante sobre el "Modelo" en frameworks modernos

Aunque en el concepto original de MVC el **Modelo** representa toda la lógica de negocio, en la práctica, la mayoría de frameworks modernos (como Spring MVC) utilizan el término "modelo" para referirse principalmente a **estructuras de datos** utilizadas para transferir información a las vistas.

La verdadera lógica de negocio suele estar encapsulada en capas inferiores (en arquitecturas por capas) o en servicios independientes (en arquitecturas de microservicios distribuidos).

Esta evolución permite una organización más clara y modular de las aplicaciones, favoreciendo su mantenimiento y escalabilidad.

---

## 🔹 Servlets en Java

Un **Servlet** es un componente Java del lado servidor que procesa peticiones y genera respuestas dinámicamente. Actúa como intermediario entre el navegador del cliente y las bases de datos o aplicaciones en el servidor.

- **Ciclo de vida de un Servlet**: carga, inicialización (`init`), procesamiento de peticiones (`service`), destrucción (`destroy`).
- **Propósito**: responder a peticiones HTTP, generar HTML, JSON u otro tipo de respuesta dinámica.

**Ejemplo básico de un Servlet:**

```java
@WebServlet("/HolaServlet")
public class HolaServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.getWriter().append("Hola, mundo desde Servlet");
    }
}
```

---

## 🔹 Desarrollo web antes del MVC

Antes de adoptar patrones como MVC, era habitual que el código que gestionaba la lógica de negocio y el código que generaba la interfaz de usuario estuviesen entremezclados.

**Ejemplo de código JSP sin separación de responsabilidades:**

```jsp
<%
    // Cálculo de negocio
    double precio = 100;
    double descuento = 0.1;
    double precioFinal = precio - (precio * descuento);
%>
<html>
<head><title>Factura</title></head>
<body>
<h1>Precio final: <%= precioFinal %> €</h1>
</body>
</html>
```

En este ejemplo:

- Se realiza el cálculo del precio (lógica de negocio).
- Se presenta el resultado (vista).

Todo en un mismo archivo, dificultando el mantenimiento, la reutilización y la prueba de las distintas partes del sistema.

---

## 🔹 Spring MVC y el Patrón MVC

**Spring MVC** es un marco de trabajo de Java que implementa el patrón MVC de forma robusta y extensible. Está incluido dentro del **Spring Framework**.

### ¿Cómo implementa Spring MVC el patrón MVC?

- **Modelo**: Se representa mediante clases Java que gestionan datos y reglas de negocio.
- **Vista**: Se genera habitualmente mediante tecnologías como JSP, Thymeleaf o incluso HTML+JavaScript.
- **Controlador**: Se representa con clases Java anotadas con `@Controller`, que reciben las peticiones HTTP.

### Front Controller y Dispatcher Servlet

Spring MVC aplica también el patrón **Front Controller** a través de un componente llamado **DispatcherServlet**.

- **DispatcherServlet**: actúa como único punto de entrada de todas las peticiones HTTP.
- Redirige las solicitudes al controlador correspondiente.
- Gestiona el flujo completo: recepción -> delegación -> generación de la vista.

```mermaid
flowchart TD
    A[Cliente] -->|Petición HTTP| DispatcherServlet
    DispatcherServlet --> HandlerMapping
    HandlerMapping --> Controlador
    Controlador --> Modelo
    Controlador --> Vista
    Vista -->|Renderiza respuesta| DispatcherServlet
    DispatcherServlet -->|Respuesta HTTP| A
```

### Flujo de trabajo en Spring MVC

1. El usuario realiza una petición.
2. **DispatcherServlet** recibe la petición.
3. **HandlerMapping** determina qué controlador debe gestionarla.
4. El **Controlador** procesa la lógica y devuelve un **Modelo** y el nombre de la **Vista**.
5. **DispatcherServlet** resuelve la vista final (HTML, JSON...) y la envía al cliente.

### Ejemplo de un controlador en Spring MVC

```java
@Controller
public class HolaControlador {

    @GetMapping("/hola")
    public String saludar(Model model) {
        model.addAttribute("mensaje", "Hola, mundo desde Spring MVC!");
        return "saludo"; // Nombre de la vista (por ejemplo, saludo.jsp o saludo.html)
    }
}
```

---

## 🔹 Recursos consultados

- [[Apuntes de DWES - apuntesfpinformatica.es](https://www.apuntesfpinformatica.es/apuntes-dwes)](https://www.apuntesfpinformatica.es/apuntes-dwes)
- [[DWES 21/22 - aitor-medrano.github.io](https://aitor-medrano.github.io/dwes2122/)](https://aitor-medrano.github.io/dwes2122/)
- [[Arquitectura Web - apuntesinformaticafp.com](https://www.apuntesinformaticafp.com/cursos/arquitectura_web.html#pagina-web)](https://www.apuntesinformaticafp.com/cursos/arquitectura_web.html#pagina-web)
- [[DWES - IOC XTEC](https://ioc.xtec.cat/materials/FP/Recursos/fp_daw_m07_/web/fp_daw_m07_htmlindex/index.html)](https://ioc.xtec.cat/materials/FP/Recursos/fp_daw_m07_/web/fp_daw_m07_htmlindex/index.html)
- [[Spring MVC Framework - GeeksForGeeks](https://www.geeksforgeeks.org/spring-mvc-framework/)](https://www.geeksforgeeks.org/spring-mvc-framework/)

---

✨ **¡Ahora ya conoces cómo el patrón MVC y Spring MVC estructuran las aplicaciones web de manera eficiente!**
