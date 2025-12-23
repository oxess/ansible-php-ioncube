# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Ansible role for installing and configuring ionCube Loader for PHP. It supports Debian-based systems (Debian Bookworm/Trixie) and requires Ansible 2.12+. The role integrates with geerlingguy.php role.

## Supported PHP Versions

- 7.1, 7.2, 7.4 (via Sury repository)
- 8.1 (default in Debian Bookworm)
- 8.2, 8.3, 8.4 (via Sury repository)
- **PHP 8.0 is NOT supported by ionCube**

## Common Commands

### Linting
```bash
yamllint .
ansible-lint
```

### Testing with Molecule
```bash
# Run full test suite on all platforms
molecule test

# Test on a specific platform
molecule test --platform-name debian-bookworm-php71
molecule test --platform-name debian-bookworm-php72
molecule test --platform-name debian-trixie-php74
molecule test --platform-name debian-bookworm-php81
molecule test --platform-name debian-bookworm-php82
molecule test --platform-name debian-trixie-php84

# Development workflow (create and converge without destroying)
molecule create
molecule converge
molecule verify

# Clean up
molecule destroy
```

### Install Test Dependencies
```bash
pip install -r requirements-test.txt
ansible-galaxy role install geerlingguy.php
```

## Role Structure

- `defaults/main.yml` - Default variables (user-overridable)
- `vars/main.yml` - Internal variables (architecture mapping, supported versions)
- `vars/Debian.yml` - Debian-specific variables (auto-loaded by `ansible_os_family`)
- `tasks/main.yml` - Main task entry point (validation and orchestration)
- `tasks/install.yml` - Idempotent installation tasks
- `tasks/configure.yml` - Configuration deployment tasks
- `templates/ioncube.ini.j2` - ionCube INI configuration template
- `handlers/main.yml` - PHP-FPM restart handler
- `meta/main.yml` - Role metadata and Galaxy info
- `molecule/default/` - Molecule test scenario with 6-platform matrix

## Key Variables

- `ioncube_php_version` - PHP version (defaults to `php_version` from geerlingguy.php)
- `ioncube_enabled` - Enable/disable ionCube without removing
- `ioncube_install_dir` - Installation directory (default: /opt/ioncube)
- `ioncube_config_priority` - INI file priority (default: 00 to load before opcache)

## Linting Configuration

- **ansible-lint**: Uses `production` profile, skips `yaml[line-length]`
- **yamllint**: Max line length 120 (warning), allows `yes`/`no`/`on` for truthy values

## CI Pipeline

The GitHub Actions workflow runs:
1. **lint**: yamllint + ansible-lint
2. **security**: Checkov (Ansible framework) + Trivy config scan
3. **molecule**: Tests on all 6 PHP version/Debian combinations (requires lint to pass)
4. **publish**: Publish to Ansible Galaxy on version tags
