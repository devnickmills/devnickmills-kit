# devnickmills-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m devnickmills_kit.cli --help
```

```python
from devnickmills_kit.core import DevnickmillsTool

tool = DevnickmillsTool()
print(tool)
```

## Layout

```
devnickmills_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 devnickmills
