# Análisis de Código Estático y Sonar para Desarrollo Web en Entorno Servidor

El análisis de código estático consiste en examinar el código fuente sin ejecutarlo, con el objetivo de:

- Detectar errores comunes de programación
- Identificar problemas de seguridad
- Analizar la complejidad del código
- Evaluar el cumplimiento de buenas prácticas

Se realiza en etapas tempranas del desarrollo y permite mejorar la calidad y mantenibilidad del software.

## Introducción a Sonar

Sonar (SonarQube, SonarCloud y SonarLint) es un conjunto de herramientas para el análisis continuo de la calidad del código. Se integra en entornos de desarrollo y en la cadena de CI/CD.

```mermaid
graph TD
    A[SonarLint] --> B[SonarQube o SonarCloud]
    C[Repositorio de Codigo] --> B
    B --> D[Dashboard de Calidad]
```

- **SonarLint**: Plugin que analiza el código en tiempo real dentro del IDE.
- **SonarQube**: Plataforma autohospedada para análisis y reportes.
- **SonarCloud**: Versión en la nube de SonarQube.

## SonarLint en Eclipse

Instalación recomendada por Marketplace.

### Uso Básico

- El plugin analiza automáticamente los archivos al guardarlos.
- Se puede pedir análisis explícitos, seleccionando un proyecto y accediendo al menú pulsando el botón derecho del ratón
- Muestra advertencias y errores en el panel de "Problems".
- Se pueden ver sugerencias para mejorar el código directamente en el editor.

---

## SonarCloud

Una de las formas más eficaces de garantizar la **calidad del código** desde el inicio es mediante la **Integración Continua (CI)**, que permite automatizar tareas repetitivas como la compilación, ejecución de pruebas, empaquetado y análisis de calidad. SonarCloud permite realizar análisis automáticos desde distintas herramientas de CI del mercado, como GitHub Actions, GitLab CI/CD, Jenkins, Circle CI, Azure DevOps, etc.

## ¿Qué es un flujo de Integración Continua (CI)?

Un **flujo de CI** (Continuous Integration) es un proceso automatizado que se ejecuta cada vez que se produce un cambio en el código fuente de una aplicación, normalmente al hacer un *push* o *pull request* a un repositorio.

Las tareas típicas de un flujo CI incluyen:

- Compilación del código
- Ejecución de pruebas automáticas
- Empaquetado de la aplicación (build)
- Análisis de calidad y seguridad del código

Este proceso permite detectar errores de forma temprana y mantener la calidad del software de forma constante a lo largo del desarrollo.

## ¿Cómo se integra SonarCloud en un flujo de CI?

Cuando se utiliza **GitHub Actions** como sistema de CI, es posible incluir SonarCloud como un paso del flujo de trabajo. De este modo, **cada vez que se hace un push al repositorio, se desencadena un análisis automático del código**.

### El flujo típico con SonarCloud incluye:

- **Checkout del código** desde el repositorio.
- **Compilación** del proyecto para asegurarse de que se puede construir correctamente.
- **Ejecución de pruebas** automáticas para verificar que el código funciona como se espera.
- **Empaquetado del código** (por ejemplo, generar un `.jar`, `.war` o bundle de producción).
- **Análisis con SonarCloud**, que recopila métricas y muestra un informe detallado en su interfaz web.

Este análisis proporciona retroalimentación inmediata al equipo de desarrollo sobre la calidad del nuevo código incorporado.

---

## Ejemplos de Resultados de Análisis y su Interpretación

```mermaid
graph LR
    A[Análisis de Código] --> B[Errores Críticos]
    A --> C[Code Smells]
    A --> D[Vulnerabilidades]
    A --> E[Duplicaciones]
    B --> F[Corrección urgente]
    C --> G[Revisión técnica]
    D --> H[Corrección de seguridad]
    E --> I[Refactorización]
```

#### Código duplicado exacto

- **Ejemplo**: Dos métodos distintos tienen el mismo bloque de instrucciones.
- **Consecuencia**: Dificulta el mantenimiento. Cambios futuros deben replicarse.
- **Solución**: Extraer el bloque común en un método reutilizable.

#### Métodos demasiado largos

- **Consecuencia**: Código difícil de leer, probar y mantener.
- **Solución**: Dividir el método en funciones auxiliares con responsabilidades claras.

#### If anidados múltiples (alta complejidad ciclomática)

- **Ejemplo**:

```
if (a > 0) {
   if (b > 5) {
      if (c == 10) {
         // acción
      }
   }
}
```

- **Consecuencia**: Código propenso a errores y difícil de probar.
- **Solución**: Usar guard clauses, patrones como strategy, o simplificar condiciones.

#### Mal uso de excepciones

- **Ejemplo**:

```
try {
   ejecutar();
} catch (Exception e) {
   System.out.println("Error");
}
```

- **Consecuencia**: Oculta errores específicos, dificulta el diagnóstico.
- **Solución**: Capturar excepciones concretas (IOException, SQLException...).

####  Código muerto

- **Ejemplo**:

```
if (false) {
   ejecutar();
}
```

- **Consecuencia**: Aumenta el tamaño del código sin aportar funcionalidad.
- **Solución**: Eliminarlo.

## Buenas prácticas

- Activar SonarLint en todos los proyectos del entorno local
- Configurar SonarCloud en todos los proyectos con repositorio remoto
- Revisar los informes periódicamente y corregir problemas antes de hacer merge
- Establecer umbrales de calidad para no permitir builds con errores críticos

## Enlaces externos

- [Documentación oficial SonarLint](https://www.sonarsource.com/products/sonarlint/)
- [Documentación oficial SonarCloud](https://docs.sonarsource.com/sonarqube-cloud/)