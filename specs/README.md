# specs/

Cada feature con `"sdd": true` en `feature_list.json` obtiene una carpeta
aquí en cuanto sale de `pending`:

```
specs/<feature-name>/
├── requirements.md
├── design.md
└── tasks.md
```

La crea el subagente `spec_author`. Ver `docs/specs.md` para el proceso
completo. Esta carpeta empieza vacía — se llena a medida que se procesan
features.
