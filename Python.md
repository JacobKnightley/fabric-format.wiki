Formatted via [Ruff](https://docs.astral.sh/ruff/) with sensible defaults:

- 140 character line width
- 4-space indentation
- Double quotes
- PEP 8 compliant

Magic commands (`%%sql`, `%run`, etc.) are preserved.

## Format Directives

### `fmt: off` / `fmt: on`

Disable formatting for a block of code:

```python
# fmt: off
matrix = [
    1, 0, 0,
    0, 1, 0,
    0, 0, 1,
]
# fmt: on
```

### `fmt: skip`

Skip formatting for a single statement:

```python
result = some_function(a, b,    c,d,  e)  # fmt: skip
```

See [Ruff's documentation](https://docs.astral.sh/ruff/formatter/#format-suppression) for more details.