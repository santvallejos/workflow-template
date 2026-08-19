# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repositorio

Esto **no** es una aplicación — es un kit portable (`harness-sdd-template`) que contiene un flujo
reutilizable de orquestación multi-agente + Spec Driven Development (SDD), extraído y generalizado a
partir de un proyecto concreto (`notes-cli`). No hay código fuente, sistema de build, linter ni suite de
tests aquí, y no los habrá — el kit excluye a propósito todo lo específico de stack (no incluye
`CHECKPOINTS.md`, ni `init.sh`, ni `tests/`), porque eso asume un lenguaje/framework que un proyecto
destino podría no usar.

No hay comandos de build/lint/test que correr en este repo. Cuando un proyecto adopta el kit, ese
proyecto destino define su propia forma de verificación en su `docs/architecture.md` /
`docs/conventions.md` ya rellenos.

## Estructura del repositorio

- `README.md` — cómo adoptar este kit en un proyecto nuevo (renombrar archivos `*.template.*`, rellenar
  los `<...>`, dejar el resto tal cual).
- `CLAUDE.md.template` — se convierte en el `CLAUDE.md` del proyecto destino. Fuerza el rol `leader` en
  la sesión (orquestador puro, nunca implementa).
- `AGENTS.md` — mapa de navegación para agentes en el proyecto *destino* (divulgación progresiva: lee
  solo lo que necesites, cuando lo necesites).
- `docs/specs.md` — el proceso SDD: notación EARS para requirements, estructura de spec en tres archivos,
  puerta de aprobación humana.
- `docs/architecture.md.template`, `docs/conventions.md.template` — se rellenan por proyecto destino;
  definen qué significa "buen trabajo" y "verificación" ahí. El reviewer evalúa código contra esto.
- `feature_list.template.json` — esquema de backlog con máquina de estados y campo `assignee` por
  feature.
- `CHANGELOG.md.template` — registro de features terminadas (formato Keep a Changelog); único artefacto
  de cierre que exige el kit.
- `.claude/agents/{leader,spec_author,implementer,reviewer}.md` — las cuatro definiciones de subagentes
  (se dejan tal cual al adoptar; independientes del stack).
- `specs/<feature-name>/{requirements,design,tasks}.md` — creados por `spec_author`, una carpeta por
  feature con `"sdd": true` en cuanto sale de `pending`; `review.md` lo agrega el `reviewer`.

No hay carpeta `progress/` en este kit: la evidencia de verificación vive inline en
`specs/<name>/tasks.md`, y cómo cada dev/agente lleva su propio avance mientras implementa una feature
no lo prescribe el kit.

## El flujo multi-agente SDD

Cuatro roles, cada uno con mandato acotado y sin solaparse:

```
pending → [spec_author] → spec_ready → ⏸ HUMANO APRUEBA → in_progress → [implementer → reviewer] → done
```

- **leader** (orquestador) — descompone trabajo, lanza subagentes vía la herramienta `Agent`, nunca
  edita código de aplicación, nunca marca una feature `done`, nunca salta la puerta de aprobación
  humana entre `spec_ready` e `in_progress`. Es el **único dueño de `feature_list.json`** salvo el
  cierre a `done`: escribe `pending → spec_ready`, `spec_ready → in_progress` y el `blocked` que le
  reporte el `spec_author`.
- **spec_author** — escribe exactamente `specs/<name>/{requirements,design,tasks}.md` para una feature
  `pending` con `"sdd": true`, en EARS estricto (`docs/specs.md`), y para. Recibe la feature (`id`,
  `name`, `acceptance`) en el briefing del leader, así que **no abre `feature_list.json`** ni fija
  ningún status; solo lee `docs/specs.md` + `docs/architecture.md`. Sin tool `Bash`. Nunca toca código
  de aplicación.
- **implementer** — trabaja una feature a la vez desde su spec ya aprobado en `specs/<name>/`, ejecuta
  los items de `tasks.md` en orden, verifica cada uno y documenta la evidencia inline en la misma línea
  de la task (`Evidencia:`). Nunca marca una feature `done` él mismo (espera al reviewer); nunca inventa
  requirements que no estén en el spec. Al recibir aprobación, marca `done` en `feature_list.json` y
  añade la entrada correspondiente a `CHANGELOG.md`.
- **reviewer** — gate estructural. Aprueba o rechaza comprobando la trazabilidad `R<n>` ↔ evidencia y
  que todos los items de `tasks.md` estén `[x]`, leyendo **solo** `specs/<name>/{requirements,tasks}.md`.
  **No lee código de aplicación** ni `docs/`: la conformidad con `docs/architecture.md` y
  `docs/conventions.md` es responsabilidad exclusiva del `implementer`. Escribe el veredicto en
  `specs/<name>/review.md`.

Reglas duras para todos los roles: trabajo estrictamente secuencial — una sola feature `in_progress` en
todo el repo, siempre sobre la rama actual, sin branch ni worktree por feature (el `assignee` de
`feature_list.json` queda como registro de autoría, no de coordinación); ningún `done` sin evidencia de verificación documentada; no saltar la fase de spec para features
`"sdd": true`; no saltar la puerta de aprobación humana; al cerrar, añadir línea a `CHANGELOG.md`; los
subagentes escriben resultados en disco y devuelven al llamador solo una línea con la referencia al
archivo (regla anti teléfono-descompuesto) — nunca vuelcan el contenido completo en el chat.

## Trabajar en este repositorio

- Leer/editar suele limitarse a los archivos de plantilla de arriba — no hay una capa de "código de
  aplicación".
- Preserva los marcadores `<...>` y los sufijos `.template`; se rellenan solo cuando un proyecto destino
  adopta el kit, no en este repo.
- Mantén `docs/specs.md`, `AGENTS.md`, `.claude/agents/*.md` independientes del stack — no dejes que se
  cuele detalle específico de stack (se excluyó a propósito, según la tabla de exclusión del `README.md`).
