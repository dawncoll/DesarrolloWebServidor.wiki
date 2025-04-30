# Pruebas en el Desarrollo Web en el Entorno Servidor

## Índice

1. [Tests](#tests)
2. [Tests unitarios](#tests-unitarios)
3. [Automatización y ejecución de tests](#automatización-y-ejecución-de-tests)
4. [Framework JUnit 5](#framework-junit-5)
5. [Framework Mockito](#framework-mockito)
6. [JUnit 5 y Mockito en Spring Boot (uso de anotaciones)](#junit-5-y-mockito-en-spring-boot-uso-de-anotaciones)

---

## Tests

Realizar pruebas en el software permite verificar que las funcionalidades se comportan como se espera, detectar errores de forma anticipada y asegurar la calidad del código a lo largo del tiempo.

### Beneficios clave:

- Garantiza que el software **funciona correctamente**.
- Detecta errores **antes de llegar a producción**.
- Permite hacer **refactorización segura**.
- Mejora la **documentación del comportamiento esperado**.

---

## Tests unitarios

Un **test unitario** comprueba el funcionamiento de una parte muy concreta del programa, generalmente una **función o método individual**, de forma **aislada** de otras dependencias.

### Características:

- Rápidos y fáciles de ejecutar.
- Proporcionan feedback inmediato.
- No dependen de bases de datos ni servidores externos.
- Son la base del enfoque **TDD (Test Driven Development)**.

### Comparativa:

| Tipo de prueba | Qué prueba                | Velocidad | Dependencias externas |
|----------------|---------------------------|-----------|------------------------|
| Unitario       | Función o clase individual | Alta      | No                     |
| Integración    | Múltiples componentes      | Media     | A veces sí             |
| Funcional/E2E  | Flujo completo del sistema | Baja      | Sí                     |

---

## Automatización y ejecución de tests

Los tests deben poder ejecutarse automáticamente en cualquier momento, por ejemplo:

- Antes de hacer un **commit**.
- Al integrar código en el repositorio (**CI/CD**).
- Al generar versiones del software.

### Herramientas para automatizar tests:

- **Maven** y **Gradle**: ejecución de tests como parte del ciclo de compilación.
- **GitHub Actions**, **GitLab CI**, **Jenkins**: ejecutan tests en cada push.
- **JaCoCo**, **SonarQube**: análisis de cobertura de código y calidad.

---

## Framework JUnit 5

**JUnit 5** es el framework estándar en Java para escribir y ejecutar pruebas unitarias.

### Componentes principales:

- **JUnit Platform**: motor para lanzar tests desde IDEs, consola, herramientas CI...
- **JUnit Jupiter**: API moderna para escribir tests con nuevas anotaciones.
- **JUnit Vintage**: compatibilidad con JUnit 3 y 4 (opcional).

### Anotaciones más comunes:

| Anotación         | Descripción                                    |
|-------------------|------------------------------------------------|
| `@Test`           | Declara un método como test                    |
| `@BeforeEach`     | Se ejecuta antes de cada test                  |
| `@AfterEach`      | Se ejecuta después de cada test                |
| `@BeforeAll`      | Se ejecuta una vez antes de todos los tests    |
| `@AfterAll`       | Se ejecuta una vez al final                    |
| `@DisplayName`    | Añade un nombre legible al test                |
| `@Disabled`       | Ignora un test temporalmente                   |

---

### Ejemplo sencillo con JUnit 5

```java
public class Calculadora {
    public int sumar(int a, int b) {
        return a + b;
    }
}
```

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class CalculadoraTest {

    @Test
    void testSumar() {
        Calculadora calc = new Calculadora();
        assertEquals(5, calc.sumar(2, 3));
    }
}
```

## Framework Mockito

Mockito permite crear objetos simulados (mocks) para aislar una unidad de código en un test.

### ¿Qué es un mock?
Un mock es un doble de prueba que reemplaza una dependencia real. Se puede configurar para devolver valores específicos o simular errores.

### ¿Por qué usar mocks?

- Aísla la clase bajo prueba de otras dependencias.
- Evita acceder a bases de datos, APIs, archivos...
- Permite comprobar si una función fue llamada y con qué argumentos.

### Características principales:

- `mock()`: crea un mock.
- `when(...)`.thenReturn(...): define comportamiento.
- `verify(...)`: verifica interacciones.

### Ejemplo con Mockito + JUnit 5

```java
public class ServicioUsuario {
    private RepositorioUsuario repositorio;

    public ServicioUsuario(RepositorioUsuario repositorio) {
        this.repositorio = repositorio;
    }

    public boolean existeUsuario(String nombre) {
        return repositorio.buscarPorNombre(nombre) != null;
    }
}
```

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.*;

public class ServicioUsuarioTest {

    @Test
    void testExisteUsuario() {
        RepositorioUsuario repoMock = mock(RepositorioUsuario.class);
        when(repoMock.buscarPorNombre("Laura")).thenReturn(new Usuario("Laura"));

        ServicioUsuario servicio = new ServicioUsuario(repoMock);
        assertTrue(servicio.existeUsuario("Laura"));
    }
}
```

## JUnit 5 y Mockito en Spring Boot (uso de anotaciones)

En aplicaciones basadas en **Spring Boot**, es habitual integrar **JUnit 5** con **Mockito** mediante anotaciones. Esto permite escribir pruebas limpias y legibles, aprovechando la inyección de dependencias simuladas.

---

### Anotaciones comunes

| Anotación             | Función                                                                 |
|-----------------------|-------------------------------------------------------------------------|
| `@ExtendWith(...)`    | Activa una extensión de JUnit 5, como `MockitoExtension`                |
| `@Mock`               | Declara un mock (objeto simulado) para una dependencia                  |
| `@InjectMocks`        | Inyecta automáticamente los mocks en la clase bajo prueba               |
| `@SpringBootTest`     | Carga el contexto completo de Spring Boot (no necesario para tests unitarios) |


---

### Ejemplo completo en Spring Boot

#### Clase de servicio

```java
@Service
public class ServicioUsuario {
    @Autowired
    private RepositorioUsuario repositorio;

    public boolean existeUsuario(String nombre) {
        return repositorio.buscarPorNombre(nombre) != null;
    }
}
```

```java
@Repository
public interface RepositorioUsuario {
    Usuario buscarPorNombre(String nombre);
}
```


```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.mockito.Mockito.when;
import static org.junit.jupiter.api.Assertions.assertTrue;

@ExtendWith(MockitoExtension.class)
public class ServicioUsuarioTest {

    @Mock
    private RepositorioUsuario repositorio;

    @InjectMocks
    private ServicioUsuario servicio;

    @Test
    void testExisteUsuario() {
        when(repositorio.buscarPorNombre("Laura")).thenReturn(new Usuario("Laura"));

        boolean resultado = servicio.existeUsuario("Laura");
        assertTrue(resultado);
    }
}
```

---

## Enlaces de referencia

- [Guía de usuario oficial de JUnit 5](https://junit.org/junit5/docs/current/user-guide/)
- [Página oficial Mockito](https://site.mockito.org/)