# Buenas prácticas

A la hora de afrontar un nuevo desarrollo se recomienda seguir estos pasos:

1. Antes de empezar a codificar se debe tener claro **qué se necesita** y el **diseño que se va a realizar** (distribución de funciones por clases, patrones, etc.).

2. Todos los componentes desarrollados **deben ir acompañados de sus pruebas automatizadas**, por ahora todas del tipo unitarias ya que son las que se han trabajado en clase. Dependiendo de los resultados de las pruebas, se aplican las correcciones pertinentes. 

3. Para verificar la **cobertura de código** de las pruebas, se emplean herramientas de análisis, en este caso en local, y dependiendo de los resultados se ajustan las pruebas (modificar, añadir, dividir, etc.). 

4. Para evaluar la calidad general de la implementación, sea para detectar errores o prácticas no recomendadas, **se analiza el código con SonarLint en local** e interpretando el resultado, se aplican los cambios que se consideren oportunos. 

5. En caso de estar desarrollando mediante programación en parejas, como conductor se debe **escuchar y considerar las aportaciones del navegador**, y como navegador se debe **estar atento y detectar errores o malas prácticas** y saber comunicarlas de una manera constructiva.

6. Antes de integrar los evolutivos en la rama principal del proyecto se aplica la **revisión de código entre pares**, para disponer de una validación más, en este caso humana, la cual puede detectar problemas difícilmente detectables con las herramientas automáticas, tal y como se ha visto en clases anteriores.

7. Al realizar un pull request pidiendo una revisión o bien al integrar un código ya aceptado sobre la rama principal, se ejecuta un análisis en SonarCloud. Tanto los desarrolladores del evolutivo como los revisores deben usar el resultado de este análisis para la evaluación del código entregado, y tomar las decisiones correspondientes. Siempre que se considere que alguno de los problemas o consejos que devuelve Sonar es mejor no tenerlos en cuenta, se debe realizar una breve argumentación en la issue a partir de la que se ha creado la rama.