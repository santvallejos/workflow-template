# workflow-template

> Kit portable e independiente del stack: orquestación multi-agente y flujo
> Spec Driven Development (SDD) para adoptar en cualquier proyecto.

## Qué NO incluye este kit (a propósito)

Tres piezas de verificación automática quedan fuera porque dependen del
proyecto o del stack:

| Excluido | Por qué se deja fuera |
|---|---|
| `CHECKPOINTS.md` (rúbrica de salud del proyecto) | Solo es útil hecha a medida: depende de las carpetas, capas y dependencias reales. Cada proyecto necesita la suya, si la quiere. |
| `init.sh` (verificación del entorno y tests) | Asume un lenguaje y un runner de tests. Un kit genérico no puede asumir un stack. |
| `tests/` (carpeta de tests obligatoria) | Igual que arriba: asume un framework de test concreto. |

Lo que sí incluye — porque no depende del stack — es el **flujo SDD**
(requirements → design → tasks → código, con puerta de aprobación humana)
y la **orquestación multi-agente** (leader / spec_author / implementer /
reviewer, con estado en disco y sin teléfono descompuesto).

Consecuencia directa de las exclusiones: el reviewer no exige un test
concreto para cada `R<n>`; exige **evidencia de verificación**, sea lo que
sea que eso signifique en tu proyecto (test automatizado, comando ejecutado
con su output documentado, verificación manual reproducible). Y "una
feature a la vez" no la fuerza ningún script: es una disciplina que el
`leader` y el `reviewer` vigilan a mano.

## Cómo adoptarlo en un proyecto nuevo

1. Copia el contenido de esta carpeta a la raíz del proyecto destino.
2. Renombra los archivos `*.template.*`:
   - `CLAUDE.md.template` → `CLAUDE.md` (raíz del proyecto)
   - `feature_list.template.json` → `feature_list.json`
   - `CHANGELOG.md.template` → `CHANGELOG.md`
   - `docs/architecture.md.template` → `docs/architecture.md`
   - `docs/conventions.md.template` → `docs/conventions.md`
3. Rellena los huecos marcados `<...>` en esos archivos: nombre del
   proyecto, capas reales del código, convenciones de estilo del lenguaje
   que uses, primera feature del backlog.
4. Deja `.claude/agents/`, `AGENTS.md`, `docs/specs.md` y `specs/` tal
   cual — son independientes del stack.
5. Arranca Claude Code en la raíz del proyecto destino y pide: «implementa
   la siguiente feature pendiente».

## Mapa de archivos

| Archivo / carpeta | Qué contiene | Requiere edición al adoptar |
|---|---|---|
| `CLAUDE.md.template` | Fuerza el rol `leader` en la sesión | Sí — copiar a la raíz como `CLAUDE.md` |
| `AGENTS.md` | Mapa de navegación para agentes | No |
| `feature_list.template.json` | Backlog con estado y `assignee` por feature | Sí — nombre de proyecto y features |
| `CHANGELOG.md.template` | Registro de features terminadas (Keep a Changelog) | Sí — copiar a la raíz como `CHANGELOG.md` |
| `.claude/agents/*.md` | Definición de los 4 subagentes | No |
| `specs/` | Un `<feature>/{requirements,design,tasks,review}.md` por feature `sdd: true` | Se llena solo, vía `spec_author`/`reviewer` |
| `docs/specs.md` | Proceso SDD: EARS, los archivos de spec, puerta humana | No |
| `docs/architecture.md.template` | Qué significa "buen trabajo" en tu proyecto | Sí — rellenar con tus capas reales |
| `docs/conventions.md.template` | Estilo, nombres, manejo de errores | Sí — rellenar con tu stack |

No hay carpeta `progress/` en este kit: cómo cada dev/agente lleva su
propio avance mientras implementa una feature no lo prescribe el kit.

## Flujo SDD

```
pending → [spec_author] → spec_ready → ⏸ HUMANO APRUEBA → in_progress → [implementer → reviewer] → done
```

El `spec_author` nunca toca código de aplicación. El `implementer` nunca
empieza sin spec aprobado. El `leader` nunca salta la pausa humana entre
`spec_ready` e `in_progress`. El `reviewer` nunca aprueba sin trazabilidad
`R<n>` ↔ evidencia.

## Trabajo en paralelo (opcional)

Varios devs/agentes pueden trabajar features distintas al mismo tiempo:

- Cada feature se toma editando su campo `assignee` en `feature_list.json`.
  No tomes ni reasignes una feature con `assignee` ajeno sin coordinarlo.
- Trabaja cada feature en su propio branch o `git worktree`
  (`feature/<name>`) — así `specs/<name>/` vive enteramente en esa branch
  y mergea sin fricción, por ser paths distintos a los de cualquier otra
  feature.
- La única fricción de merge real queda acotada a dos archivos
  compartidos: `feature_list.json` (edición quirúrgica del `status`/
  `assignee` de tu feature, nunca reformatear el JSON completo) y
  `CHANGELOG.md` (inserción bajo `## [Unreleased]`, conflictos triviales
  y ocasionales, resolubles a mano).
- Cómo cada quien gestiona el avance interno de su feature (notas propias,
  su propio agente, herramientas externas) queda fuera del alcance del
  kit.

## Verificación: responsabilidad del proyecto destino

Este kit no impone cómo verificar que el código funciona — eso lo defines
tú en `docs/architecture.md.template` / `docs/conventions.md.template` al
rellenarlos, o en hooks propios de `.claude/settings.json` si quieres
automatizarlo (no incluidos en este kit). Lo único que exige el flujo SDD
es que cada `R<n>` termine con evidencia documentada inline en
`specs/<feature>/tasks.md`, sea cual sea su forma, y que al cerrar la
feature quede una línea en `CHANGELOG.md`.
