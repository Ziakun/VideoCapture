# VideoCapture Agent Instructions

- Отвечай пользователю на русском языке, если пользователь явно не попросил другой язык.

## Mandatory repository rules

Before any implementation, bug fix, refactoring, performance work, architectural change, test/script creation or technical-documentation change, read and follow:

1. `rules/architecture.txt`;
2. `rules/style.txt`.

When the task is a full implementation/performance audit, also read `rules/audit.txt`.

When the task is repository-wide inventory, reorganization or decomposition, also read `rules/decomposition.txt`.

The `rules/` folder is self-contained. Every rule-file reference must point to a file that actually exists in this repository. Do not create historical alias files to hide a broken reference; correct the canonical reference itself.

For performance-sensitive capture/media work, measure before changing defaults and verify the real execution path. Preserve deterministic resource cleanup, bounded queues and platform-specific behavior unless the requested task explicitly changes them.
