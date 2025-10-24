# ADR Nº: [001]
## Título: [Elección del lintern para el repositorio]

| Campo | Descripción |
|-------|--------------|
| **Fecha** | 2025-10-24 |
| **Estado** | Aprobado |
| **Contexto** | Surge de la necesidad de escoger un lintern para automatizar las comprobaciones en el repositorio |
| **Decisión** | Se utiliza Ruff por ser mucho más eficiente que el resto de candidatos |
| **Consecuencias (deuda técnica)** | Esta decisión implica que se va a implementar una gihub action para comprobar automaticamente la calidad del código subido al repositorio. Se mejora la calidad pero nos condiciona a usar Ruff  |
| **Alternativas consideradas** | También se analizaron: pylance, pylint, flake8, mypy  |
| **Razonamiento** | Se tomó esta decisión por ser infinitamente más eficiente que el resto de lintern analizados como puede verse en la [documentación](https://docs.astral.sh/ruff/) |
| **Impacto** | Se ven afectadas las github actions con la creación de una nueva. Además se modificará el README.md y contributing.md para notificar de esta decisión |
| **Autores / Revisores** | @jorgelopez-ugr |
| **Referencias** | [Artículo analizando linterns](https://cyberingeniero.medium.com/ruff-un-linter-para-python-con-el-poder-de-rust-36197efef99c) |
