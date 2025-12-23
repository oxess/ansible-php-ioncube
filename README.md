# Ansible Role: ionCube Loader

[![CI](https://github.com/oxess/ansible-php-ioncube/actions/workflows/ci.yml/badge.svg)](https://github.com/oxess/ansible-php-ioncube/actions/workflows/ci.yml)

Installs and configures [ionCube Loader](https://www.ioncube.com/loaders.php) for PHP on Debian-based systems. This role integrates seamlessly with [geerlingguy.php](https://github.com/geerlingguy/ansible-role-php) role.

## Requirements

- Ansible 2.12+
- Debian-based system (Debian Bookworm/Trixie)
- PHP installed (recommended: use with `geerlingguy.php` role)

## Supported PHP Versions

| PHP Version | Supported                             |
|-------------|---------------------------------------|
| 7.1         | Yes                                   |
| 7.2         | Yes                                   |
| 7.3         | Yes                                   |
| 7.4         | Yes                                   |
| **8.0**     | **NO** (ionCube skipped this version) |
| 8.1         | Yes                                   |
| 8.2         | Yes                                   |
| 8.3         | Yes                                   |
| 8.4         | Yes                                   |

> **Important:** PHP 8.0 is NOT supported by ionCube. If you need ionCube with PHP 8.x, use PHP 8.1 or later.

## Supported Architectures

- x86_64 (AMD64)
- aarch64 (ARM64)

## Role Variables

### User-Configurable Variables (defaults/main.yml)

| Variable                    | Default                                          | Description                                |
|-----------------------------|--------------------------------------------------|--------------------------------------------|
| `ioncube_php_version`       | `{{ php_version \| default('8.1') }}`            | PHP version to install ionCube for         |
| `ioncube_download_base_url` | `https://downloads.ioncube.com/loader_downloads` | ionCube download URL base                  |
| `ioncube_install_dir`       | `/opt/ioncube`                                   | Directory to install ionCube loaders       |
| `ioncube_cleanup_archive`   | `true`                                           | Remove downloaded archive after extraction |
| `ioncube_config_priority`   | `00`                                             | Config file priority (00 = load first)     |
| `ioncube_enabled`           | `true`                                           | Enable/disable ionCube loader              |
| `ioncube_restart_php_fpm`   | `true`                                           | Restart PHP-FPM after changes              |
| `ioncube_php_fpm_daemon`    | `php{{ version }}-fpm`                           | PHP-FPM service name                       |

## Dependencies

This role works best with:
- [geerlingguy.php](https://github.com/geerlingguy/ansible-role-php) - PHP installation
- [geerlingguy.php-versions](https://github.com/geerlingguy/ansible-role-php-versions) - PHP version management

## Example Playbook

### Basic Usage (with geerlingguy.php)

```yaml
---
- hosts: webservers
  become: true

  vars:
    php_version: "8.2"
    php_enable_php_fpm: true

  roles:
    - geerlingguy.php
    - oxess.php_ioncube
```

### Standalone Usage (PHP already installed)

```yaml
---
- hosts: webservers
  become: true

  vars:
    ioncube_php_version: "8.1"

  roles:
    - oxess.php_ioncube
```

### Multiple PHP Versions

```yaml
---
- hosts: webservers
  become: true

  tasks:
    - name: Install ionCube for PHP 7.4
      ansible.builtin.include_role:
        name: oxess.php_ioncube
      vars:
        ioncube_php_version: "7.4"

    - name: Install ionCube for PHP 8.2
      ansible.builtin.include_role:
        name: oxess.php_ioncube
      vars:
        ioncube_php_version: "8.2"
```

### Disable ionCube (without removing)

```yaml
---
- hosts: webservers
  become: true

  vars:
    ioncube_enabled: false

  roles:
    - oxess.php_ioncube
```

## How It Works

1. **Architecture Detection**: Automatically detects x86_64 or aarch64
2. **Download**: Downloads ionCube loaders archive from official source
3. **Installation**: Extracts and copies the appropriate `.so` file to `/opt/ioncube/`
4. **Symlink**: Creates symlink in PHP's extension directory
5. **Configuration**: Deploys `00-ioncube.ini` to all PHP SAPI conf.d directories
6. **Handler**: Restarts PHP-FPM if configured

The `00-` prefix ensures ionCube loads before other Zend extensions (like OPcache), which is required for proper operation.

## Verification

After installation, verify ionCube is working:

```bash
# Check PHP version includes ionCube
php -v

# Check ionCube extension is loaded
php -m | grep ionCube

# Get ionCube version
php -r "echo ioncube_loader_version();"
```

## Testing

This role is tested using Molecule with Docker:

```bash
# Install test dependencies
pip install -r requirements-test.txt

# Run full test suite
molecule test

# Test specific platform
molecule test --platform-name debian-bookworm-php81
molecule test --platform-name debian-trixie-php84

# Development workflow
molecule create
molecule converge
molecule verify
molecule destroy
```

### Test Matrix

| Platform              | Debian Version | PHP Version |
|-----------------------|----------------|-------------|
| debian-bookworm-php71 | Bookworm (12)  | 7.1         |
| debian-bookworm-php72 | Bookworm (12)  | 7.2         |
| debian-trixie-php74   | Trixie (13)    | 7.4         |
| debian-bookworm-php81 | Bookworm (12)  | 8.1         |
| debian-bookworm-php82 | Bookworm (12)  | 8.2         |
| debian-trixie-php84   | Trixie (13)    | 8.4         |

## Troubleshooting

### ionCube not loading

1. Check the config file exists:
   ```bash
   ls -la /etc/php/8.1/cli/conf.d/00-ioncube.ini
   ```

2. Verify the loader file exists:
   ```bash
   ls -la /opt/ioncube/ioncube_loader_lin_8.1.so
   ```

3. Check PHP error log for loading issues:
   ```bash
   php -v 2>&1 | grep -i error
   ```

### Wrong PHP version

Ensure `ioncube_php_version` matches your installed PHP:

```yaml
ioncube_php_version: "8.2"  # Must match actual PHP version
```

### PHP 8.0 not supported

ionCube does not support PHP 8.0. Upgrade to PHP 8.1 or later:

```yaml
php_version: "8.1"  # Use 8.1+, not 8.0
```

## License

MIT


## Author 

This Ansible Role was created by [Mikołaj Jeziorny](https://mikolaj-jeziorny.pl/) in 2025.
Contact with me or open an issue if you have any questions or suggestions.

