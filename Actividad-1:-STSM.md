# Spring Thyme Seddstarter Manager (STSM)

Descargad el proyecto [STSM](https://github.com/dawncoll/stsm) y arrancadlo en local.

Este proyecto implementa una aplicación web para gestionar bandejas de cultivo de semillas ("SeedStarters") y está sacado del **repositorio oficial de Thymeleaf** para el siguiente tutorial: [Thymeleaf + Spring Tutorial 3.1](https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html)

Entrad en la web del tutorial y jugad con la aplicación

## :open_file_folder: Diagramas de clase del modelo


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

## Funcionalidades principales del proyecto STSM (Spring + Thymeleaf)

A continuación se definen las funcionalidades implementadas mediante diagramas de secuencia, describiendo el flujo principal de interacción entre el usuario, la vista, el controlador, el servicio y los repositorios:

### 📋 Casos de uso principales

- Visualización del formulario de gestión de bandejas.
- Envío del formulario para crear una nueva bandeja (`SeedStarter`).
- Carga dinámica de variedades disponibles (`Variety`).
- Conversión de fechas y objetos personalizados (formatters).

---

### 📈 Diagrama de secuencia (Mermaid)

```mermaid
sequenceDiagram
    participant Usuario
    participant Vista (HTML - Thymeleaf)
    participant Controlador (SeedStarterMngController)
    participant Servicio (SeedStarterService)
    participant Repositorio (SeedStarterRepository)

    Usuario->>Vista (seedstartermng.html): Solicita la página de gestión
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

## 📝 Notas adicionales

- El proyecto usa conversores personalizados para fechas y variedades (`DateFormatter`, `VarietyFormatter`).
- Los servicios inyectan los repositorios correspondientes y encapsulan la lógica de negocio.
- Se usa el enfoque Spring MVC con anotaciones `@Controller`, `@Service` y `@Repository`.

---


