# Análisis del código mediante SonarLint

## SonarLint

Para practicar con la herramienta SonarLint y empezar a interpretar sus análisis, en grupos de 4:

- Interpretad los problemas reportados por SonarLint.
- Ordenad según vuestro criterio los problemas detectados por SonarLint por gravedad, de más a menos grave.
- ¿Estáis de acuerdo con todos los errores o problemas que lista SonarLint?
- Para los 5 errores que hayáis considerado más graves, proponed una solución. No la implementéis, solo explicadla.

Ahora estudiad el código del proyecto y decidid si hay más problemas de diseño de los que ha detectado SonarLint. Si es así haced una lista.

- ¿Por qué creéis que estos problemas no han sido detectados?
- Proponed una solución, pero de nuevo no la implementéis.

Finalmente, poned en común vuestro análisis con el resto del grupo.

## SonarCloud

Tras haber trabajado con SonarLint en local y haber observado el análisis automático del proyecto Antipattern mediante SonarCloud en GitHub Actions, elaborad una tabla comparativa en la que se recojan y comenten los siguientes aspectos:


### 🧩 Tabla comparativa: SonarLint vs SonarCloud

| Aspecto evaluado                | ¿Detectado por SonarLint? | ¿Detectado por SonarCloud? | Comentario / Reflexión                                   |
|--------------------------------|----------------------------|-----------------------------|----------------------------------------------------------|
| Variables no utilizadas        |                            |                             |                                                          |
| Malas prácticas en métodos     |                            |                             | ¿Qué se considera una mala práctica en este contexto?    |
| Código duplicado               |                            |                             | ¿Se cumple el umbral mínimo (10 líneas, 100 tokens)?     |
| Problemas de cobertura de tests|                            |                             | SonarLint no evalúa tests, SonarCloud usa informes de cobertura |
| Complejidad ciclomática        |                            |                             | Informa sobre métodos difíciles de entender o mantener   |
| Vulnerabilidades de seguridad  |                            |                             | Solo SonarCloud detecta vulnerabilidades de seguridad     |



Preguntas de reflexión grupal:

- ¿Qué tipo de errores ha sido más fácil de detectar con SonarLint? ¿Y con SonarCloud?
- ¿Creéis que estas herramientas detectan todos los errores importantes en un proyecto?
- ¿Qué limitaciones habéis observado en la detección de duplicaciones de código?
- ¿Qué rol creéis que deben jugar estas herramientas dentro de un equipo de desarrollo profesional?
- ¿Qué riesgos puede tener confiar únicamente en herramientas automáticas?

Finalmente, poned en común vuestro análisis con el resto del grupo.