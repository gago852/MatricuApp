---
name: 'Feature / tarea'
about: 'Nueva funcionalidad o mejora'
title: 'feat(frontend|backend): '
labels: ['enhancement']
---

<!-- Añade también la etiqueta de la capa afectada: frontend o backend. -->

## 🎯 Objetivo

<!-- Qué debe hacer esta feature y por qué aporta valor. 1-3 oraciones. -->

## Contexto

<!-- Stack relevante, módulo afectado, decisiones previas que importan. -->

## Criterios de aceptación

- [ ] <!-- AC 1 -->
- [ ] <!-- AC 2 -->
- [ ] Frontend: `pnpm lint` y `pnpm build` pasan
- [ ] Backend (si se toca): `./mvnw test` pasa con la base local levantada y el perfil `dev`

## Verificación manual

<!-- El frontend no tiene tests automáticos: describe cómo comprobarlo a mano. -->

1. <!-- paso 1 -->

## Notas de implementación

<!-- Pistas: archivos clave, patrón esperado, libs permitidas, restricciones. -->

## Archivos / módulos involucrados

```
frontend/src/...
backend/src/main/java/com/matricuapp/matricuapp_backend/...
```

## Definición de "done"

- [ ] PR hacia `dev` fusionado, con referencia a esta issue
- [ ] Rama eliminada
- [ ] Issue cerrada (`Closes #N` solo la cierra al llegar a `main`; si no, cerrar a mano)
