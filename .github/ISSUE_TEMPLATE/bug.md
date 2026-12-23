---
name: 'Bug fix'
about: 'Algo no funciona como debería'
title: 'fix(frontend|backend): '
labels: ['bug']
---

<!-- Añade también la etiqueta de la capa afectada: frontend o backend. -->
<!-- El repo es público: no pegues tokens JWT, contraseñas ni cadenas de conexión. -->

## 🐛 Descripción del bug

<!-- Qué ocurre vs. qué debería ocurrir. -->

## Pasos para reproducir

1. <!-- paso 1 -->
2. <!-- paso 2 -->
3. Ver error

## Comportamiento esperado

<!-- ... -->

## Comportamiento actual

<!-- ... -->

## Logs / stacktrace

```
pega aquí (consola del navegador, pestaña Network o logs de Render)
```

## Entorno

| Campo               | Valor                                              |
| ------------------- | -------------------------------------------------- |
| Capa                | <!-- frontend / backend / ambas -->                |
| Dónde ocurre        | <!-- local / producción (Netlify + Render) -->     |
| Navegador           | <!-- Chrome / Safari / Firefox + versión -->       |
| OS / plataforma     | <!-- macOS / Windows / Linux / Android / iOS -->   |
| Node / Java version | <!-- v24.x / 25 (solo si ocurre en local) -->      |
| Rama                | <!-- main / dev / fix/xxx -->                      |

## Posible causa

<!-- Si ya tienes hipótesis, escríbela. Acelera mucho a Claude Code. -->

## Archivos sospechosos

```
frontend/src/...
backend/src/main/java/com/matricuapp/matricuapp_backend/...
```

## Criterios de aceptación

- [ ] <!-- AC 1 -->
- [ ] El bug ya no se reproduce con los pasos de arriba
- [ ] Frontend: `pnpm lint` y `pnpm build` pasan
- [ ] Backend (si se toca): `./mvnw test` pasa con la base local levantada y el perfil `dev`

## Definición de "done"

- [ ] PR hacia `dev` fusionado, con referencia a esta issue
- [ ] Rama eliminada
- [ ] Issue cerrada (`Closes #N` solo la cierra al llegar a `main`; si no, cerrar a mano)
