# Importancia del Testeo y los Tests Automáticos en el Desarrollo Web en el Servidor

## ¿Por qué es importante testear el código?

- Garantiza que el software **funciona correctamente**.
- Permite detectar errores **de forma temprana**, antes de llegar a producción.
- Facilita el **mantenimiento** y la **evolución** del código.
- Mejora la **confianza** en el desarrollo: si algo falla, los tests lo indican rápidamente.

---

## Tests Automáticos vs Tests Manuales



---

##  ¿Qué es un Test Unitario?

Un **test unitario** verifica el comportamiento de una **unidad mínima de código**, como un método o función, de forma **aislada**.

### Características:

- Prueba **una única cosa** a la vez.
- No depende de bases de datos ni servidores externos.
- Es **rápido y repetible**.

---

## Framework JUnit 5

JUnit 5 es el framework de referencia para hacer tests unitarios en Java.

### Componentes principales:

- **JUnit Platform**: motor de ejecución de los tests.
- **JUnit Jupiter**: API moderna con anotaciones y clases para escribir los tests.
- **JUnit Vintage**: compatibilidad con versiones anteriores.

---

### Algunas de las anotaciones más comunes:

| Anotación         | Descripción                                    |
|-------------------|------------------------------------------------|
| `@Test`           | Declara un método como test                    |
| `@BeforeEach`     | Se ejecuta antes de cada test                  |
| `@AfterEach`      | Se ejecuta después de cada test                |
| `@BeforeAll`      | Se ejecuta una vez antes de todos los tests    |
| `@AfterAll`       | Se ejecuta una vez al final                    |
| `@DisplayName`    | Nombre descriptivo del test                    |

---

## Ejemplo sencillo de test con JUnit 5

Supongamos que queremos probar una clase que suma números:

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
        int resultado = calc.sumar(2, 3);
        assertEquals(5, resultado);
    }
}
```


## ¿Qué es un Mock?
A veces, una clase necesita colaborar con otras clases para funcionar (por ejemplo, un servicio que accede a la base de datos o llama a una API externa). Si probamos esa clase directamente, estaremos probando también las dependencias, lo cual viola el principio de aislamiento de los tests unitarios.

Un mock es un objeto simulado que reemplaza una dependencia real. Permite:

- Aislar el código que se quiere testear.
- Simular distintos comportamientos de dependencias externas (errores, respuestas, etc.).
- Verificar si una función fue llamada, cuántas veces, y con qué argumentos.

## Librería Mockito (complementaria a JUnit 5)

Mockito es el framework más común en Java para crear mocks.

### Características principales:

- Crear objetos simulados fácilmente.
- Definir comportamientos esperados con when(...).
- Verificar interacciones con verify(...).

### Ejemplo de test con Mockito y JUnit 5

Supongamos que tenemos un ServicioUsuario que depende de un RepositorioUsuario.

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
    void testExisteUsuarioDevuelveTrueSiSeEncuentra() {
        RepositorioUsuario repoMock = mock(RepositorioUsuario.class);
        when(repoMock.buscarPorNombre("Laura")).thenReturn(new Usuario("Laura"));

        ServicioUsuario servicio = new ServicioUsuario(repoMock);
        assertTrue(servicio.existeUsuario("Laura"));
    }
}
```