# Spring Thyme Seddstarter Manager (STSM)

## Introducción

Descargad el proyecto [STSM](https://github.com/dawncoll/stsm) y arrancadlo en local.

Este proyecto implementa una aplicación web para gestionar bandejas de cultivo de semillas ("SeedStarters") y está sacado del **repositorio oficial de Thymeleaf** para el siguiente tutorial: [Thymeleaf + Spring Tutorial 3.1](https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html)

Entrad en la web del tutorial y jugad con la aplicación.

### Diagramas de clase del modelo


```mermaid
classDiagram
    class SeedStarter {
        +Long id
        +LocalDate datePlanted
        +boolean covered
        +Type type
        +List<Row> rows
        +List<Feature> features
    }

    class Row {
        +Long id
        +int numberOfSeeds
        +Variety variety
    }

    class Variety {
        +Long id
        +String name
    }

    class Type {
        <<enumeration>>
        +PLASTIC
        +WOOD
    }

    class Feature {
        <<enumeration>>
        +FERTILIZED
        +HEATED
        +COVERED
    }

    SeedStarter "1" --> "*" Row : rows
    Row "1" --> "1" Variety : variety
    SeedStarter "1" --> "*" Feature : features
    SeedStarter "1" --> "1" Type : type
```

### Funcionalidades principales del proyecto STSM

A continuación se definen las funcionalidades implementadas mediante diagramas de secuencia, describiendo el flujo principal de interacción entre el usuario, la vista, el controlador, el servicio y los repositorios:

#### Casos de uso principales

- Visualización del formulario de gestión de bandejas.
- Envío del formulario para crear una nueva bandeja (`SeedStarter`).
- Carga dinámica de variedades disponibles (`Variety`).
- Conversión de fechas y objetos personalizados (formatters).

---

#### Diagrama de secuencia

```mermaid
sequenceDiagram
    Usuario->>Vista: Solicita la página de gestión
    Vista->>Controlador: GET /seedstartermng
    Controlador->>Servicio: findAllSeedStarters()
    Servicio->>Repositorio: findAll()
    Repositorio-->>Servicio: Lista<SeedStarter>
    Servicio-->>Controlador: Lista<SeedStarter>
    Controlador-->>Vista: Modelo con datos (bandejas, variedades, etc.)
    Vista-->>Usuario: Formulario para introducir nueva bandeja
```

```mermaid
sequenceDiagram
    Usuario->>Vista: Rellena y envía el formulario
    Vista->>Controlador: POST /seedstartermng (formulario)
    Controlador->>Servicio: saveSeedStarter(SeedStarter)
    Servicio->>Repositorio: save()
    Repositorio-->>Servicio: SeedStarter guardado
    Servicio-->>Controlador: Confirmación
    Controlador-->>Vista: Redirección o renderización de vista con datos actualizados
    Vista-->>Usuario: Página actualizada con nueva bandeja añadida
```

### Notas adicionales

- El proyecto usa conversores personalizados para fechas y variedades (`DateFormatter`, `VarietyFormatter`).
- Los servicios inyectan los repositorios correspondientes y encapsulan la lógica de negocio.
- Se usa el enfoque Spring MVC con anotaciones `@Controller`, `@Service` y `@Repository`.

---

## Actividad

El cliente de la aplicación STSM ha pedido un evolutivo nuevo. Se debe ampliar la funcionalidad del sistema actual para permitir la gestión de variedades de semillas, añadiendo una nueva sección donde el usuario pueda:

- Visualizar todas las variedades existentes.
- Añadir nuevas variedades mediante un formulario.
- Eliminar variedades existentes.

### Contexto

En el código base se encuentra definida la entidad Variety, así como su repositorio VarietyRepository, pero no existe una interfaz de usuario ni controlador que permita gestionarlas. Este evolutivo parte de estas clases ya existentes para construir la funcionalidad **casi** completa (no se van a implementar eliminar ni modificar).

### Tareas a Realizar

**1. Controlador VarietyController.java**

- Crear un nuevo controlador en `thymeleaf.stsm.web.controller`.
- Mapeo base: `@RequestMapping("/varieties")`.
- Métodos:
    - `@GetMapping` para mostrar la lista de variedades.
    - `@PostMapping` para añadir una nueva variedad.

**2. Plantilla Thymeleaf: varietylist.html**

- Mostrar una tabla con todas las variedades actuales.
- Debajo, un formulario para añadir una nueva variedad.

**3. Servicio VarietyService.java**

- Métodos:
    - `List<Variety> findAll()`
    - `void save(Variety variety)`

**4. Ampliar la navegación**

- Incluir un enlace visible en la vista seedstartermng.html para acceder a la nueva funcionalidad.

### Diagramas nuevas funcionalidades

```mermaid
sequenceDiagram
    participant U as Usuario
    participant VC as VarietyController
    participant VS as VarietyService
    participant VR as VarietyRepository
    participant V as Vista (Thymeleaf)

    Usuario->>Vista: Solicitar listado de variedades (GET)
    Vista->>VarietyController: GET /varieties
    VarietyController->>VarietyService: findAll()
    VarietyService->>VarietyRepository: findAll()
    VarietyRepository-->>VarietyService: List<Variety>
    VarietyService-->>VarietyController: List<Variety>
    VarietyController-->>Vista: Renderizar varietylist.html con la lista
    VarietyController-->>Vista: Redirigir a /varieties
```

```mermaid
sequenceDiagram
    Usuario->>Vista: Completa el formulario y envía (POST)
    Vista->>VarietyController: POST /varieties (Variety)
    VarietyController->>VarietyService: save(variety)
    VarietyService->>VarietyRepository: save(variety)
    VarietyRepository-->>VarietyService: (confirmación)
    VarietyService-->>VarietyController: (confirmación)
    VarietyController-->>Vista: Redirigir a /varieties
```
