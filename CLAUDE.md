# CLAUDE.md - AI Assistant Guidelines for WSL-Programs

This document provides guidance for AI assistants working with the WSL-Programs repository.

## Repository Overview

**WSL-Programs** is a community-powered documentation repository that tracks which programs work (and which don't) on the Windows Subsystem for Linux (WSL). It serves as a quick reference guide complementing the official [Microsoft BashOnWindows repository](https://github.com/Microsoft/BashOnWindows).

**License**: CC0 1.0 Universal (Public Domain)

## Repository Structure

```
WSL-Programs/
├── README.md           # Main documentation with program compatibility table
├── Program_Details.md  # Extended details for programs marked with "+"
├── Observations.md     # General WSL issues organized by severity
└── LICENSE             # CC0 Public Domain license
```

This is a **documentation-only repository** with no build system, tests, or CI/CD pipeline.

## File Descriptions

### README.md
The primary file containing:
- Project badges (Gitter chat, contributors, license)
- About section explaining the project purpose
- Contribution guidelines
- **The main program compatibility table** with 75+ programs

### Program_Details.md
Extended documentation for programs that need more detail than fits in the main table's "Notes" column. Programs with entries here are marked with a `+` suffix in the README table.

### Observations.md
Documents general WSL issues (not program-specific) organized by severity:
- **Major Issues**: System-breaking problems
- **Moderate Issues**: Significant problems
- **Minor Issues**: Quirks and inconveniences

## Key Conventions

### Program Table Format

The compatibility table in README.md uses this format:

| Column | Description |
|--------|-------------|
| Program Name | Official name; add `+` suffix if detailed in Program_Details.md |
| apt name | Package name if different from program name (leave blank otherwise) |
| Functionality rating | 0-5 scale (0 = doesn't work, 5 = works perfectly) |
| website | URL if program is not in standard APT repositories |
| Notes | Brief description of issues or special requirements |
| Windows Build # | The Windows build number where testing was performed |

### Rating Scale

- **5**: Works perfectly/as expected
- **4**: Works well with minor issues
- **3**: Partially functional
- **2**: Limited functionality
- **1**: Barely works
- **0**: Doesn't work at all

### Special Markers

- `+` after program name: Extended details available in Program_Details.md
- `?` in fields: Untested or uncertain information

## Contributing Guidelines

When adding or updating program entries:

1. **Test the program on WSL** before documenting
2. **Use the correct table format** with all columns
3. **Include the Windows Build number** if known
4. **Add a `+` suffix** to program names that need extended details
5. **Document extended details** in Program_Details.md for complex issues
6. **Keep notes concise** in the main table; use Program_Details.md for longer explanations

### Adding a New Program

Add a new row to the table in README.md following alphabetical order:

```markdown
program-name | apt-package | 4 | https://example.com | Brief notes about functionality | 14393
```

### Adding Extended Details

If a program needs more documentation:

1. Add `+` after the program name in README.md
2. Add an entry to the table in Program_Details.md:

```markdown
program-name | What works | What doesn't work
```

## Development Workflow

1. **Fork the repository**
2. **Test program(s) on WSL**
3. **Update appropriate markdown files**
4. **Submit a Pull Request**
5. **Maintainer reviews and merges**

## Common Tasks for AI Assistants

### Adding a program entry
1. Read README.md to understand current format
2. Find appropriate alphabetical position in the table
3. Add new row with all required columns
4. If extended notes needed, also update Program_Details.md

### Updating program information
1. Locate existing entry in README.md
2. Update relevant fields (rating, notes, build number)
3. If adding extended details, add `+` to name and update Program_Details.md

### Documenting a WSL issue
1. Determine severity (Major/Moderate/Minor)
2. Add to appropriate section in Observations.md

## Important Notes

- This is a **community-maintained** repository - accuracy varies
- Always include **Windows Build numbers** when known
- Keep the main table **scannable** - use Program_Details.md for lengthy explanations
- The repository uses **standard Markdown** syntax
- Contributions are made via **Pull Requests**

## Links

- [Official Microsoft BashOnWindows repo](https://github.com/Microsoft/BashOnWindows)
- [Markdown primer](https://help.gamejolt.com/markdown)
- [GitHub Pull Request documentation](https://help.github.com/articles/using-pull-requests/)
