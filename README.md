# Encriptador / Desencriptador AES-256-CBC

![Tests](https://github.com/JulianH25/Yio/actions/workflows/tests.yml/badge.svg)
![Lint](https://github.com/JulianH25/Yio/actions/workflows/lint.yml/badge.svg)

Proyecto de encriptación y desencriptación usando AES-256-CBC, desarrollado para el curso USS-ICIFG003.

## Requisitos

- Python 3.8 o superior

## Instalación

```bash
pip install pycryptodome pytest typer[all] rich
```

## Uso

```bash
# Encriptar
python encriptador.py "texto a encriptar" "mi_llave_secreta"

# Desencriptar
python desencriptador.py "texto_encriptado" "mi_llave_secreta"
```

## Ejecutar tests

```bash
pytest
```

## Verificar formato

```bash
ruff format --check .
ruff check .
```
