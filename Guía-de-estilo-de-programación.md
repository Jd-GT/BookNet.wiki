# Estándar adoptado

### Usamos PEP 8 como base, y automatizamos el formato con:
- Black (formateo de código Python)
- isort (orden de imports)
- Flake8 (linting)
- djLint (formato/lint de templates Django)

### ¿Cómo usarla en este proyecto?
1. Instala herramientas (en tu venv):
pip install black isort flake8 djlint pre-commit

2. .editorconfig (en la raíz) – unifica indentación/saltos:
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 4
trim_trailing_whitespace = true

[*.html]
indent_size = 2

3. .flake8 (en la raíz):
[flake8]
max-line-length = 88
extend-ignore = E203, W503
exclude = venv, .venv, migrations, __pycache__

4.pyproject.toml (para Black/isort)
[tool.black]
line-length = 88
target-version = ["py310"]

[tool.isort]
profile = "black"
line_length = 88

5. Pre-commit (opcional pero recomendado):
Crea .pre-commit-config.yaml:
repos:
  - repo: https://github.com/psf/black
    rev: 24.8.0
    hooks: [{id: black}]
  - repo: https://github.com/pycqa/isort
    rev: 5.13.2
    hooks: [{id: isort}]
  - repo: https://github.com/pycqa/flake8
    rev: 7.1.0
    hooks: [{id: flake8}]
  - repo: https://github.com/Riverside-Healthcare/djlint
    rev: v1.34.1
    hooks:
      - id: djlint
        args: [--profile=django, --reformat]

### Activar:
pre-commit install

Flujo antes de commitear:
isort .
black .
flake8
djlint shop/templates --reformat --lint

### Convenciones de estilo:
Python

- Líneas: 88 caracteres.
- Nombres:
  -módulos/paquetes: snake_case
  -clases: PascalCase
  -funciones/variables: snake_case
  -constantes: UPPER_SNAKE_CASE
-Imports: stdlib → terceros → locales (isort lo mantiene).
-Docstrings en funciones públicas. Ejemplo:
def add_to_cart(user, book_id):
    """Add one unit of the given book to the user's cart.

    Args:
        user (User): Authenticated user.
        book_id (int): Book id.

    Returns:
        CartItem: Updated or created cart item.
    """

### Templates (Django)
- Siempre extends 'shop/base.html'.
- Bloques mínimos: block title y block content.
- Indentación de 2 espacios en HTML.
- Evitar lógica compleja en templates: cálculos en vistas/modelos.
- Usar {% url 'name' %} y no hardcodear rutas.

### Mensajes de commit / PRs
- Commit en imperativo:
fix: corrige fallback de imagen en book_list
- PRs con descripción breve y, si aplica, screenshots.

