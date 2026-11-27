# Advent of Code

This repository contains Python solutions for [AoC](https://adventofcode.com) for years 2020 - 2025.

## Input Script

The [`data.py`](data.py) script can be used to automatically fetch the daily input. This script depends on `python-dotenv` to read your cookie from a `.env` file:

```sh
# .env

SESSION_ID=371fe5f3a0bb53914c8f8e97adfe06a7
```

1. After signing in, open any input page (eg. [adventofcode.com/2025/day/1/input](https://adventofcode.com/2025/day/1/input))
2. Obtain your `session` cookie from your browser's developer tools

Running this script will fetch the input file (timezone agnostically) and open a Python file and the data file in your `$EDITOR`.
