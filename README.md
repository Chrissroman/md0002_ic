# MD002 — Infraestructuras de computación

Máster en Data Science (La Salle). Material de estudio y entregables de la asignatura.

## Estructura

```
md002_ic/
├── README.md                  este índice
├── .gitignore
├── material/                  apuntes y resúmenes por sesión/semana
└── submissions/               un entregable por carpeta
    └── e01_vm_apache/         Entregable 1
        ├── README.md
        ├── docs/              enunciado, plan_dev.md, documento final
        ├── assets/            plantillas y recursos
        ├── tests/
        ├── cache/             ISOs y descargas (no se versiona)
        └── evidence/          capturas y registros de ejecución (no se versiona)
```

## Entregables

| # | Carpeta | Tema | Estado |
|---|---|---|---|
| 1 | `submissions/e01_vm_apache/` | VirtualBox + Fedora + Apache | En desarrollo |

## Convenciones

- Una carpeta por entregable: `eNN_tema_corto`.
- Cada entregable se entiende solo: su `README.md` explica objetivo, ejecución y estado.
- `cache/` y `evidence/` no se versionan (ISOs, discos de VM, capturas, registros).
- Documento a entregar: `[AAMMDD]_[login].docx`.
- Sin dependencias entre entregables. Si dos comparten código, se crea `common/` entonces.
