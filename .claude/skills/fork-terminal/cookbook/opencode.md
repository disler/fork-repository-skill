# Purpose

Create a new OpenCode agent to execute the command.

## Variables

DEFAULT_MODEL: opencode/kimi-k2.5-free
HEAVY_MODEL: opencode/glm-4.7-free
BASE_MODEL: opencode/minimax-m2.1-free
FAST_MODEL: opencode/big-pickle

## Instructions

- Before executing the command, run `opencode --help` to understand the command and its options.
- Always use interactive mode by running `opencode` with the project path (omit `run` subcommand)
- For the -m (model) argument, use the DEFAULT_MODEL if not specified. If 'fast' is requested, use the FAST_MODEL. If 'heavy' is requested, use the HEAVY_MODEL.
- OpenCode does not require permission bypass flags - it runs interactively by default
