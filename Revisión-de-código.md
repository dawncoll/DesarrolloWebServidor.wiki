# Revisión de Código en el Desarrollo de Aplicaciones Web

## ¿Qué es la revisión de código?

La **revisión de código** (_code review_) es una práctica de calidad en el desarrollo de software que consiste en revisar el código fuente escrito por otra persona antes de integrarlo en el proyecto principal. El objetivo no es solo detectar errores, sino mejorar la calidad del código, compartir conocimiento y mantener un estilo de programación coherente en todo el equipo.

### Beneficios de la revisión de código

- **Detección temprana de errores o bugs**
- **Fomenta la comunicación y el aprendizaje entre compañeros**
- **Mejora la legibilidad y el mantenimiento del código**
- **Favorece la transferencia de conocimiento**
- **Incrementa la calidad general del proyecto**

---

## ¿Cómo la llevaremos a cabo?

La revisión de código se puede hacer de muchas formas: presencialmente, con comentarios escritos, o utilizando herramientas colaborativas. En el desarrollo moderno, una de las formas más eficaces y extendidas es a través de **pull requests** en plataformas como GitHub.

---

## Implementación de la revisión de código mediante Pull Requests en GitHub

### ¿Qué es un Pull Request?

Un **pull request (PR)** es una solicitud para que el código que se ha desarrollado en una rama (branch) secundaria sea revisado y, si se aprueba, se fusione (merge) con la rama principal del proyecto (normalmente `main` o `develop`).

### Pasos para realizar una revisión con Pull Requests

1. **Crear una rama nueva**
   - Desde la rama principal, crear una rama nueva para implementar una funcionalidad o corrección.
   - Ejemplo:
     ```bash
     git checkout -b feature/crear-login
     ```

2. **Desarrollar la funcionalidad**
   - Añadir el nuevo código y realizar commits significativos y claros.

3. **Subir la rama al repositorio remoto**
   - Usar `git push` para subir la rama a GitHub:
     ```bash
     git push origin feature/crear-login
     ```

4. **Abrir un Pull Request desde GitHub**
   - Ir al repositorio en GitHub y hacer clic en **"Compare & pull request"**.
   - Añadir título y descripción clara del cambio.
   - Asignar revisores (compañeros/as del equipo).

5. **Revisión por parte del equipo**
   - Los revisores leen el código, hacen comentarios y sugieren mejoras.
   - El autor puede responder, corregir o discutir los cambios.

6. **Aprobación y fusión**
   - Cuando todo está correcto, se aprueba el PR y se realiza el merge.
   - GitHub permite hacerlo con un clic en **"Merge pull request"**.

7. **Eliminar la rama si ya no es necesaria**
   - GitHub ofrece la opción de borrarla automáticamente tras el merge.

---

## Buenas prácticas en los Pull Requests

- Revisar cambios limitados y bien enfocados (PR pequeños y concretos)
- Explicar bien qué se ha hecho y por qué, de forma constructiva y respetuosa
- Seguir las convenciones de estilo del equipo
- Los revisores deben usar herramientas de calidad
- Tratar los comentarios como una oportunidad para aprender



