# Contributing to Kiro Powers

Thank you for your interest in contributing to Kiro Powers! This guide will help you get started.

## Getting Started

1. Fork the repository
2. Clone your fork locally
3. Create a new branch for your feature or fix

## Power Structure

Each power is a self-contained directory with the following structure:

```
powers/
└── my-power/
    ├── README.md           # Power documentation
    ├── power.json          # Power metadata and configuration
    ├── steering/           # Steering files (workflow guides)
    └── skills/             # Skill definitions
```

## Guidelines

### Naming Conventions

- Use lowercase kebab-case for power directory names (e.g., `aws-lambda`, `github-cli`)
- Use descriptive names that clearly indicate the power's purpose

### Documentation

- Every power must include a `README.md` with usage instructions
- Include examples where applicable
- Document any prerequisites or required configuration

### Testing

- Test your power locally before submitting a PR
- Verify that all steering files and skills load correctly
- Ensure no breaking changes to existing functionality

## Submitting Changes

1. Commit your changes with a clear, descriptive message
2. Push your branch to your fork
3. Open a Pull Request against the `main` branch of `kirodotdev/powers`
4. Provide a clear description of what your changes do and why

## Code of Conduct

Please be respectful and constructive in all interactions. We are committed to providing a welcoming and inclusive experience for everyone.
