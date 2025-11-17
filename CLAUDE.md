# CLAUDE.md - AI Assistant Guide for Scripts Repository

## Repository Overview

This is a **scripts repository** designed to hold useful utility scripts for various purposes. The repository is currently in its early stages and follows a simple, organized structure.

**Repository Type**: Utility Scripts Collection
**License**: GPL-3.0
**Current State**: Minimal setup with initial commit
**Primary Purpose**: Collection of reusable scripts for automation, utilities, and tools

## Repository Structure

```
scripts/
├── .git/                    # Git version control
├── .gitattributes          # Git configuration (LF normalization)
├── LICENSE                 # GPL-3.0 License
├── README.md               # Basic repository description
└── CLAUDE.md              # This file - AI assistant guide
```

### Expected Future Structure

As the repository grows, consider organizing scripts in this structure:

```
scripts/
├── bash/                   # Bash shell scripts
├── python/                 # Python scripts
├── automation/             # Automation scripts
├── utilities/              # General utility scripts
├── tools/                  # Development tools
├── README.md              # Overview and usage
└── docs/                  # Additional documentation
```

## Development Workflows

### Adding New Scripts

When adding new scripts to this repository:

1. **Organization**:
   - Group scripts by language or purpose in subdirectories
   - Use clear, descriptive filenames (e.g., `backup-database.sh`, `csv-to-json.py`)
   - Avoid generic names like `script.sh` or `util.py`

2. **Script Requirements**:
   - Include a shebang line (e.g., `#!/bin/bash`, `#!/usr/bin/env python3`)
   - Make scripts executable with `chmod +x`
   - Add comprehensive header comments explaining purpose, usage, and requirements
   - Include error handling and validation
   - Document dependencies and prerequisites

3. **Documentation**:
   - Add usage examples in script header comments
   - Update README.md with script descriptions
   - Include parameter/argument documentation
   - Document expected input/output formats

### Script Template Examples

#### Bash Script Template
```bash
#!/bin/bash
#
# Script Name: example-script.sh
# Description: Brief description of what this script does
# Usage: ./example-script.sh [options] <arguments>
# Author: [Name/Username]
# Created: YYYY-MM-DD
# Dependencies: Required commands/tools
#
# Options:
#   -h, --help     Show this help message
#   -v, --verbose  Enable verbose output
#
# Examples:
#   ./example-script.sh --help
#   ./example-script.sh -v input.txt

set -euo pipefail  # Exit on error, undefined vars, pipe failures

# Script implementation here
```

#### Python Script Template
```python
#!/usr/bin/env python3
"""
Script Name: example_script.py
Description: Brief description of what this script does

Usage:
    python3 example_script.py [options] <arguments>

Requirements:
    - Python 3.6+
    - pip install -r requirements.txt

Examples:
    python3 example_script.py --help
    python3 example_script.py --verbose input.txt

Author: [Name/Username]
Created: YYYY-MM-DD
"""

import argparse
import sys

def main():
    """Main function"""
    parser = argparse.ArgumentParser(description='Description')
    parser.add_argument('input', help='Input file')
    args = parser.parse_args()

    # Implementation here

if __name__ == '__main__':
    main()
```

## Git Workflow

### Branch Strategy

- **Development Branches**: Use descriptive branch names
  - Feature additions: `feature/script-name` or `add/functionality-description`
  - Bug fixes: `fix/issue-description`
  - AI-assisted work: Branches starting with `claude/` (as per current branch)

- **Commits**:
  - Use clear, descriptive commit messages
  - Format: `Add [script-name]: brief description` or `Fix [script-name]: issue description`
  - Examples:
    - `Add backup-database.sh: PostgreSQL backup automation`
    - `Fix csv-parser.py: handle empty rows correctly`
    - `Update README: add new scripts documentation`

### Pushing Changes

When pushing changes to remote:
```bash
git add <files>
git commit -m "Clear description of changes"
git push -u origin <branch-name>
```

**Note**: For AI-assisted sessions, branches must start with `claude/` and match the session ID to avoid 403 errors.

## Key Conventions

### Code Style

1. **Shell Scripts (Bash)**:
   - Use `set -euo pipefail` for safety
   - Quote variables: `"$variable"` not `$variable`
   - Use `[[` for conditionals instead of `[`
   - Follow Google Shell Style Guide principles

2. **Python Scripts**:
   - Follow PEP 8 style guidelines
   - Use type hints where appropriate (Python 3.6+)
   - Include docstrings for functions and modules
   - Use meaningful variable names

3. **General**:
   - Use consistent indentation (4 spaces for Python, 2 spaces for Bash)
   - Keep scripts focused on a single purpose
   - Prefer readability over cleverness
   - Add comments for complex logic

### File Permissions

- All executable scripts should have execute permissions: `chmod +x script.sh`
- Configuration files should be readable but not executable
- Sensitive data should never be committed (use `.gitignore`)

### Dependencies

- Document all external dependencies in script headers
- For Python scripts, maintain a `requirements.txt` if needed
- For system commands, check availability before use:
  ```bash
  if ! command -v jq &> /dev/null; then
      echo "Error: jq is required but not installed"
      exit 1
  fi
  ```

## AI Assistant Guidelines

### When Working on This Repository

1. **Understanding Context**:
   - This is a scripts collection, not an application
   - Scripts should be standalone and self-contained
   - Focus on reusability and clear documentation

2. **Adding New Scripts**:
   - Always include comprehensive header documentation
   - Add usage examples in comments
   - Implement proper error handling
   - Make scripts executable
   - Update README.md with new script information

3. **Code Quality**:
   - Follow language-specific best practices
   - Use shellcheck for bash scripts
   - Use linters (pylint, flake8) for Python
   - Test scripts before committing

4. **Security Considerations**:
   - Never commit credentials, API keys, or secrets
   - Validate and sanitize user inputs
   - Be cautious with file operations and permissions
   - Avoid command injection vulnerabilities
   - Use parameterized queries for database operations

5. **Documentation**:
   - Keep README.md updated with all available scripts
   - Document any non-obvious behavior
   - Include prerequisites and setup instructions
   - Provide clear usage examples

### Common Tasks

#### Adding a New Script Category

1. Create directory: `mkdir -p category-name`
2. Add README in category: `category-name/README.md`
3. Update main README.md with category description
4. Add scripts to category with proper documentation

#### Updating Existing Scripts

1. Read the entire script first
2. Understand the current behavior and purpose
3. Make changes while preserving existing functionality
4. Test the modified script
5. Update documentation if behavior changes
6. Commit with clear description of changes

#### Creating Documentation

1. Keep it concise but complete
2. Include practical examples
3. Document edge cases and limitations
4. Update as scripts evolve

## Testing and Validation

### Before Committing Scripts

1. **Syntax Check**:
   - Bash: `bash -n script.sh` or use `shellcheck`
   - Python: `python3 -m py_compile script.py`

2. **Execution Test**:
   - Run with various inputs
   - Test error conditions
   - Verify output format

3. **Permissions**:
   - Ensure execute permissions are set
   - Verify file is readable by others if intended to be shared

## License Compliance

All scripts in this repository are licensed under **GPL-3.0**:
- You are free to use, modify, and distribute
- Modifications must also be GPL-3.0
- Include license header or reference in significant scripts
- Respect copyleft requirements

## Resources and References

### Useful Tools

- **shellcheck**: Bash script linting - https://www.shellcheck.net/
- **pylint**: Python code analysis
- **black**: Python code formatter
- **shfmt**: Shell script formatter

### Style Guides

- Google Shell Style Guide: https://google.github.io/styleguide/shellguide.html
- PEP 8 Python Style Guide: https://pep8.org/
- Bash Best Practices: https://bertvv.github.io/cheat-sheets/Bash.html

## Quick Reference

### File Organization Checklist

- [ ] Script has descriptive filename
- [ ] Shebang line is present
- [ ] Execute permissions set (`chmod +x`)
- [ ] Header documentation complete
- [ ] Usage examples included
- [ ] Error handling implemented
- [ ] Dependencies documented
- [ ] README.md updated
- [ ] Tested and working

### Git Checklist

- [ ] Working on correct branch (follows naming convention)
- [ ] Changes are committed with clear message
- [ ] No sensitive data included
- [ ] Ready to push to remote

---

**Last Updated**: 2025-11-17
**Repository State**: Initial setup phase
**Next Steps**: Begin adding useful scripts with proper organization and documentation
