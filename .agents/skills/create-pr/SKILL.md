---
name: create-pr
description: Crea un Pull Request en GitHub analizando los cambios locales, haciendo commit y push de la rama, y usando el servidor MCP de GitHub. Úsalo cuando el usuario pida crear, abrir o enviar un PR o pull request.
---

# Crear Pull Request

Sigue estos pasos en orden cada vez que el usuario pida crear un Pull Request:

1. **Verificar estado de Git:**
   - Ejecuta `git status` y `git branch --show-current` para revisar los archivos modificados y confirmar que no estás trabajando directamente sobre `main` o `master`.
   - Si estás en `main` o `master`, crea una rama nueva con un nombre descriptivo (por ejemplo, `feat/descripcion-corta` o `fix/descripcion-corta`).

2. **Analizar cambios y preparar el commit:**
   - Ejecuta `git diff` (y `git diff --staged` si hay cambios preparados) para entender exactamente qué se modificó.
   - Si hay cambios sin commitear, propón un mensaje de commit claro siguiendo *Conventional Commits* y pide confirmación al usuario antes de hacer `git add` y `git commit`.

3. **Subir la rama al remoto:**
   - Ejecuta `git push -u origin <nombre-de-la-rama>` para asegurar que la rama exista en GitHub.

4. **Redactar el contenido del PR:**
   - Busca si existe una plantilla en `.github/pull_request_template.md` y respétala si está presente.
   - Genera un **título conciso** y una **descripción estructurada** con:
     - Resumen de los cambios realizados.
     - Motivación o problema que resuelve.
     - Cómo probar los cambios.

5. **Crear el PR con el MCP de GitHub:**
   - Muestra al usuario el título, la rama base (por defecto `main`), la rama origen y el cuerpo del PR para su aprobación final.
   - Una vez aprobado, utiliza la herramienta `create_pull_request` del servidor MCP de GitHub para abrir el PR y devuelve el enlace directo al usuario.