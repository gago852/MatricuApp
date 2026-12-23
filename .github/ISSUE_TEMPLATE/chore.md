---
name: 'Chore / refactor'
about: 'Mantenimiento, refactor, actualización de deps, configuración o docs'
title: 'chore(frontend|backend): '
labels: ['chore']
---

<!-- Añade también la etiqueta que aplique: frontend, backend, dependencies o documentation. -->
<!-- Si no afecta a una capa concreta, deja el título como "chore: ". -->

## 🔧 Descripción

<!-- Qué hay que hacer: refactor, actualización de deps, configuración, docs... -->

## Motivación

<!-- Por qué ahora. Deuda técnica, seguridad, documentación desactualizada, etc. -->

## Alcance

<!-- Qué se toca y qué NO se toca. Importante para que Claude Code no se vaya por las ramas. -->

## Criterios de aceptación

- [ ] <!-- AC 1 -->
- [ ] Frontend (si se toca): `pnpm lint` y `pnpm build` pasan
- [ ] Backend (si se toca): `./mvnw test` pasa con la base local levantada y el perfil `dev`
- [ ] Sin cambios de comportamiento observable (si aplica)

## Restricciones

<!-- Versiones mínimas, compatibilidad requerida, archivos que NO modificar. -->

## Referencias

<!-- Links a docs, PRs relacionados, issues padre. -->

## Definición de "done"

- [ ] PR hacia `dev` fusionado, con referencia a esta issue
- [ ] Rama eliminada
- [ ] Issue cerrada (`Closes #N` solo la cierra al llegar a `main`; si no, cerrar a mano)
