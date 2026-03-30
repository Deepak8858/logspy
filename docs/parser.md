# CLI Parser Documentation

## Overview

The CLI parser in Logspy is responsible for converting user-provided command line arguments into a structured format that the internal engine can process. It handles command parsing, flag validation, and default value assignment.

## Processing Flow

1. **Tokenization:**
   The parser first tokenizes `os.Args` into distinct commands, subcommands, and flag sets.

2. **Command Identification:**
   The parser matches the initial tokens against registered commands (e.g., `search`, `analyze`, `tail`).

3. **Flag Parsing and Validation:**
   For the identified command, the parser extracts the provided flags (e.g., `--file`, `--pattern`, `--regex`) and validates them against the expected types and constraints defined in the command's schema.

4. **Configuration Construction:**
   Finally, the parser constructs a configuration object containing the structured data and any inferred default values, which is then passed to the execution engine.

## The Working Process of the Function

When the main entry point invokes the parser:
- The `Parse()` function takes the raw string slice.
- It iterates through the tokens, separating positional arguments from flag key-value pairs.
- Errors are returned immediately if unknown flags are detected or if required arguments are missing.
- Upon success, it returns a populated `Config` struct ready for the application to consume.
