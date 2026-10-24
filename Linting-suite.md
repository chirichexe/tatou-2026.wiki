Code | Tool | What it checks | Where it's active
-- | -- | -- | --
E | pycodestyle (errors) | PEP 8 style errors: indentation, spacing around operators, lines over 120 characters (line-length = 120), extra blank lines | Whole project
F | pyflakes | Logic errors: unused imports and variables, undefined names, f-strings without placeholders, accidental redefinitions | Whole project
W | pycodestyle (warnings) | Minor whitespace issues: trailing whitespace, blank lines containing spaces, tabs mixed with spaces | Whole project
I | isort | Import order and grouping (stdlib → third-party → local). known-third-party = ["rmap"] makes rmap count as external, so it isn't mistaken for the local test/rmap/ folder | Whole project
B | flake8-bugbear | Likely bugs: mutable default arguments, zip() without strict=, loop variables captured in closures, assert False | Whole project
UP | pyupgrade | Modern syntax for Python ≥ 3.11: Optional[X] → X \\| None, super(C, self) → super(), no unneeded __future__ imports | Whole project
S | flake8-bandit | Security: eval/exec, shell=True, weak crypto, hardcoded secrets, insecure pickle/yaml.load, insecure temp files | Whole project, with exceptions below
SIM | flake8-simplify | Simpler, more readable code (e.g. if/else that just returns True/False) | Whole project
C4 | flake8-comprehensions | Cleaner comprehensions: list(map(...)) → list comprehension, dict([...]) → dict comprehension | Whole project
RUF | Ruff-specific | Unused # noqa comments, mutable class or dataclass defaults, ambiguous Unicode characters | Whole project
S101 | bandit | assert statements | Off in test/** and fuzzing/**
S105 | bandit | Hardcoded password strings | Off in test/** and fuzzing/**
S106 / S107 | bandit | Hardcoded passwords as arguments or defaults | Off in test/**
S108 | bandit | Hardcoded temp paths (/tmp/...) | Off in test/**
S603 / S607 | bandit | subprocess calls that may run untrusted input; executables started by relative path | Off in test/**

