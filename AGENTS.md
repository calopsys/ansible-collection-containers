# AGENTS.md - Coding Agent Guidelines

This document provides guidance for AI coding agents working in this Ansible collection repository.

## Project Overview

This is the `calopsys.containers` Ansible collection. It installs and configures the Docker and Podman container engines. Collections are installed at:
```
~/git/ansible_collections/calopsys/containers
```

## Build/Lint/Test Commands

### Linting
```bash
make lint                    # Run ansible-lint with production profile
```

### Testing
```bash
make test.sanity             # Run ansible-test sanity
make molecule                # Run molecule tests for all roles
make molecule role=rolename  # Run molecule tests for a specific role
make test                    # Run lint, sanity, and molecule tests
```

### Running Molecule Commands

Molecule is used for integration testing. Tests are located in `extensions/molecule/` with shared configuration.

```bash
# Run full test sequence (destroy, create, prepare, converge, idempotence, verify, destroy)
make molecule role=rolename

# Run just the converge step (apply the role)
make molecule.converge role=rolename

# Run just the verify step
make molecule.verify role=rolename

# Test idempotency (run converge twice)
make molecule.idempotence role=rolename

# Create test instance
make molecule.create role=rolename

# Destroy test instance
make molecule.destroy role=rolename
```

Molecule uses **Lima** virtual machines for testing, through the `molecule-lima` driver. The **idempotence** step automatically runs the role twice to verify no changes occur on the second run.

### Building
```bash
make build                   # Build collection tarball in build/ directory
```

### Documentation
```bash
make docs                    # Generate docs for all roles (requires aar-doc)
make docs role=rolename      # Generate docs for a specific role
```

### Changelogs
```bash
make changelog.lint          # Lint changelog fragments
make changelog.release       # Generate changelog for release
make version v=X.Y.Z         # Prepare release X.Y.Z (see CONTRIBUTING.md, no commit, no tag)
```

### Cleanup
```bash
make clean                   # Remove build/ and .ansible/ directories
```

## Project Structure

```
.
├── .ansible-lint           # ansible-lint configuration
├── Makefile               # Build and test commands
├── galaxy.yml             # Collection metadata
├── changelogs/
│   ├── config.yaml        # antsibull-changelog configuration
│   └── fragments/         # Changelog fragments
├── extensions/
│   └── molecule/          # Molecule integration tests
│       ├── config.yml     # Global driver/provisioner config
│       └── <scenario>/    # Per-role molecule scenarios
│           ├── molecule.yml
│           ├── prepare.yml
│           ├── converge.yml
│           └── verify.yml
├── meta/
│   ├── runtime.yml        # Ansible version requirements
│   └── execution-environment.yml  # ansible-builder config
└── roles/
    └── <rolename>/        # Role directories
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── meta/
        │   ├── main.yml
        │   └── argument_specs.yml
        ├── README.md
        ├── tasks/
        └── templates/
```

## Code Style Guidelines

### YAML Files

- Always start YAML files with `---` document marker
- Use 2 spaces for indentation (no tabs)
- Keep lines under 160 characters (though longer lines are tolerated)
- Use `.yml` extension (not `.yaml`)

### Task Files

- Use FQCN (Fully Qualified Collection Names) for all modules:
  ```yaml
  ansible.builtin.debug:
  ansible.builtin.template:
  ansible.builtin.systemd_service:
  ```
- Quote task names:
  ```yaml
  - name: "Install the package."
    ansible.builtin.apt:
  ```
- Quote file paths in import/include statements:
  ```yaml
  ansible.builtin.import_tasks: "install.yml"
  ```

### Tags

Use consistent tag naming: `calopsys_<role>_<action>`

Example:
```yaml
tags: ["calopsys_docker_install"]
tags: ["calopsys_docker_configure"]
```

### Variable Naming

- Use `snake_case` for variable names
- Prefix variables with `calopsys_<role>_` (e.g., `calopsys_docker_compose_workdir`)
- Example: `calopsys_docker_compose_workdir`, `calopsys_docker_compose_wait_timeout`

### Conditionals

```yaml
- name: "Task with condition."
  ansible.builtin.debug:
    msg: "Conditional task"
  when: "calopsys_docker_config_daemon_template is defined and calopsys_docker_config_daemon_template | length > 0"
```

### Error Handling

- Use `failed_when` and `changed_when` for explicit control:
  ```yaml
  - name: "Check something."
    ansible.builtin.command: "some-command"
    register: result
    changed_when: "'changed' in result.stdout"
    failed_when: "result.rc != 0 and 'expected_error' not in result.stderr"
  ```

- Use `ignore_errors: true` sparingly and document why

### Comments

- Use `#` for comments in YAML
- Comment format for section headers:
  ```yaml
  # install tasks
  # configure tasks
  ```

### Linting Rules

The following ansible-lint rules are skipped (see `.ansible-lint`):
- `var-naming[no-role-prefix]` - Variables don't need role prefix
- `name[casing]` - Task name casing is flexible
- `name[template]` - Templates in task names are allowed
- `yaml[line-length]` - Line length limit not enforced

## Dependencies

Install required tools:
```bash
pipx install ansible-lint
pipx install antsibull-changelog
pipx install aar-doc
pipx install molecule
pipx inject molecule -e git+https://github.com/calopsys/molecule-lima@1.0.2#egg=molecule-lima
```

Ansible Core 2.20.0+ is required.

## Best Practices

1. Run `make lint` before committing
2. Run `make test.sanity` before pushing
3. Add changelog fragments for user-visible changes
4. Write molecule tests in `extensions/molecule/<scenario>/`
5. Update REFERENCE.md when changing role defaults or argument specs (run `make docs role=<name>`)
