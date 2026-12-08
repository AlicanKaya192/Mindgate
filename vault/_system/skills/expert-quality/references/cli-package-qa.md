# Python package and CLI tool checklist

Steps that need a package install or a network request are done each time with the user's permission, in a temporary folder, and by the main chat. The agent runs only in the local working tree.

## Package
| Check | How | Severity | Source |
|---|---|---|---|
| Install in a clean environment | New virtual environment, install, import, run the first example in the README (with permission, in a temporary folder) | High | pypa packaging tutorial |
| Build output | The wheel and sdist names and versions are right; LICENSE is in the archive | Medium | pypa |
| Metadata | `name`, `version`, `requires-python`, classifiers, `[project.urls]`, `readme`, `license` | Medium | pypa |
| Version consistency | Do the README, the package version, the git tag and the changelog give the same version | Medium | inference |
| README commands | Run every code block exactly as written in a temporary copy | High | inference (the README claim is the judgment criterion) |

## CLI
| Check | How | Severity | Source |
|---|---|---|---|
| Help | `--help` and `-h` on every subcommand; run without arguments, a short help and an example | High | cli-guidelines |
| Version | `--version` exists; `-v` is not the version | Medium | cli-guidelines |
| Wrong argument | A clear message and a suggestion; to stderr; a non-zero exit code | High | cli-guidelines |
| Success | Exit code 0; the main output on stdout, logs and errors on stderr | High | cli-guidelines |
| Color | No color when piped, when `NO_COLOR` is set or when `TERM=dumb` | Low | cli-guidelines |
| Interrupt | Ctrl-C exits at once, shows no traceback, leaves no half-written file | Medium | cli-guidelines |
| Secrets | Passwords or keys are not asked for through flags | Medium | cli-guidelines |
| Windows | Paths with spaces and non-ASCII characters; CRLF; console encoding | Medium | exploration heuristic |
