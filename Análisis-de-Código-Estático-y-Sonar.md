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
    A[SonarLint (IDE)] --> B[SonarQube o SonarCloud]
    C[Repositorio de Codigo] --> B
    B --> D[Dashboard de Calidad]
```

- **SonarLint**: Plugin que analiza el código en tiempo real dentro del IDE (como Eclipse).
- **SonarQube**: Plataforma autohospedada para análisis y reportes.
- **SonarCloud**: Versión en la nube de SonarQube, ideal para proyectos abiertos o pequeños equipos.

## SonarLint en Eclipse

Instalación recomendada por Marketplace.

### Uso Básico

- El plugin analiza automáticamente los archivos al guardarlos.
- Se puede pedir análisis explícitos, seleccionando un proyecto y accediendo al menú pulsando el botón derecho del ratón
- Muestra advertencias y errores en el panel de "Problems".
- Se pueden ver sugerencias para mejorar el código directamente en el editor.

## SonarCloud

**blablabla pendiente**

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

- Ejemplo: Dos métodos distintos tienen el mismo bloque de instrucciones.
- Consecuencia: Dificulta el mantenimiento. Cambios futuros deben replicarse.
- Solución: Extraer el bloque común en un método reutilizable.

#### Métodos demasiado largos

- Consecuencia: Código difícil de leer, probar y mantener.
- Solución: Dividir el método en funciones auxiliares con responsabilidades claras.

#### If anidados múltiples (alta complejidad ciclomática)

- Ejemplo:

```
if (a > 0) {
   if (b > 5) {
      if (c == 10) {
         // acción
      }
   }
}
```

- Consecuencia: Código propenso a errores y difícil de probar.
- Solución: Usar guard clauses, patrones como strategy, o simplificar condiciones.

#### Mal uso de excepciones

- Ejemplo:

```
try {
   ejecutar();
} catch (Exception e) {
   System.out.println("Error");
}
```

- Consecuencia: Oculta errores específicos, dificulta el diagnóstico.
- Solución: Capturar excepciones concretas (IOException, SQLException...).

####  Código muerto

- Ejemplo:

```
if (false) {
   ejecutar();
}
```

- Consecuencia: Aumenta el tamaño del código sin aportar funcionalidad.
- Solución: Eliminarlo.

## Buenas prácticas

- Activar SonarLint en todos los proyectos del entorno local
- Configurar SonarCloud en todos los proyectos con repositorio remoto
- Revisar los informes periódicamente y corregir problemas antes de hacer merge
- Establecer umbrales de calidad para no permitir builds con errores críticos

## Enlaces externos

- [Documentación oficial SonarLint](https://www.sonarsource.com/products/sonarlint/)
- [Documentación oficial SonarCloud](https://docs.sonarsource.com/sonarqube-cloud/)