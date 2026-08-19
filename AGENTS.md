# AGENTS.md — Mapa de navegación para agentes de IA

> Este archivo es el **punto de entrada** para cualquier agente que trabaje en este
> repositorio. NO es una biblia de reglas: es un **mapa**. Lee solo lo que
> necesites cuando lo necesites (divulgación progresiva).

---

## 1. Antes de empezar (obligatorio)

1. Lee `feature_list.json`. La feature objetivo es la que indique el
   humano; si no lo indica, la primera no-`done` / no-`blocked`. Toda
   feature nueva (`"sdd": true`) pasa por **Spec Driven Development** —
   ver `docs/specs.md` y §4 de este archivo.
2. Lee `docs/specs.md` antes de tocar cualquier spec o feature `sdd: true`.

## 2. Mapa del repositorio

| Archivo / carpeta            | Qué contiene                                                                | Cuándo leerlo |
|------------------------------|-----------------------------------------------------------------------------|---------------|
| `feature_list.json`          | Backlog con estado (`pending`/`spec_ready`/`in_progress`/`done`/`blocked`) y `assignee` por feature | Siempre, al empezar |
| `specs/<feature>/`           | `requirements.md` + `design.md` + `tasks.md` (Kiro-style) + `review.md` (veredicto del gate estructural) | Antes de implementar cualquier feature con `"sdd": true` |
| `CHANGELOG.md`               | Registro de features terminadas (Keep a Changelog)                          | Al cerrar una feature (`status: done`) |
| `docs/architecture.md`       | Qué significa "hacer un buen trabajo" en este proyecto                      | Antes de implementar |
| `docs/conventions.md`        | Reglas de estilo, nombres, estructura                                       | Antes de escribir código |
| `docs/specs.md`              | Proceso SDD: EARS notation, los 3+1 archivos, puerta de aprobación humana   | Antes de redactar o leer un spec |
| `.claude/agents/`            | Definiciones de subagentes (`leader`, `spec_author`, `implementer`, `reviewer`) | Si orquestas trabajo |
| código de la aplicación (`src/`, `app/`, ... según el proyecto) | Código real del producto | Para implementar |

No existe carpeta `progress/` en este kit: cómo llevas tu propio avance
mientras trabajas una feature (notas, tu propio agente, herramientas
externas) es cosa tuya — no se prescribe ni se audita.

## 3. Reglas duras (no negociables)

- **Una sola feature `in_progress` en todo el repositorio.** El trabajo es
  estrictamente secuencial: se termina una antes de arrancar la siguiente.
- **No declares una tarea `done` sin evidencia de que funciona.** Documenta
  la verificación (test, comando ejecutado, smoke test manual...) inline
  en la task correspondiente de `specs/<feature>/tasks.md` (campo
  `Evidencia:`) antes de cerrar.
- **La conformidad del código con `docs/` la garantiza quien lo escribe.**
  El reviewer es un gate estructural y no lee código.
- **No saltes la fase de spec.** Toda feature con `"sdd": true` debe pasar
  por `spec_author` y obtener aprobación humana antes de tocar código.
- **No saltes la puerta de aprobación humana.** El leader detiene el flujo
  en `spec_ready` y espera.
- **Al cerrar una feature (`done`), añade una línea a `CHANGELOG.md`**
  bajo `## [Unreleased]` — es el único registro de cierre que exige el kit.
- **Trabaja sobre la rama actual.** No crees branches ni worktrees por
  feature.
- **Deja el repositorio limpio** antes de cerrar la sesión (ver §5).
- **Si no sabes algo, busca en `docs/`** antes de inventarlo.

## 4. Flujo de trabajo (SDD)

```
pending → [spec_author] → spec_ready → ⏸ HUMANO APRUEBA → in_progress → [implementer → reviewer] → done
```

1. El leader identifica la feature objetivo con status `pending` y
   `"sdd": true`.
2. El leader lanza `spec_author` con el briefing de la feature (`id`,
   `name`, `acceptance`) en el prompt. El `spec_author` crea
   `specs/<name>/{requirements,design,tasks}.md`; el **leader** marca el
   status como `spec_ready`.
3. **Pausa.** El humano lee el spec en `specs/<name>/` y aprueba (o pide cambios).
4. Una vez aprobado, el leader cambia el status a `in_progress` y lanza `implementer`.
5. El implementer ejecuta `tasks.md` una a una, marcándolas `[x]` con su
   `Evidencia:` inline.
6. El reviewer (gate estructural) verifica trazabilidad `R<n>` ↔ evidencia
   y tasks completas leyendo solo `specs/<name>/{requirements,tasks}.md`;
   escribe veredicto en `specs/<name>/review.md`.
7. Si aprueba, el implementer marca `done` en `feature_list.json` y añade
   la entrada correspondiente a `CHANGELOG.md`.

## 5. Cierre de sesión (lifecycle)

Antes de terminar:

1. Si la tarea está acabada: marca `status: "done"` en `feature_list.json`.
2. Añade una línea a `CHANGELOG.md` bajo `## [Unreleased]`.
3. No dejes archivos temporales, ni código de debug, ni TODOs sin contexto.

## 6. Si te bloqueas

- Relee la sección relevante de `docs/`.
- Si la herramienta no hace lo que esperas, **no inventes un workaround**:
  marca `status: "blocked"` en `feature_list.json`, documenta el bloqueo en
  la sección `## Bloqueado` de `specs/<feature>/tasks.md` y para la sesión.
