# Contributing to ColonyAI

Thank you for your interest in contributing to **ColonyAI**! We welcome bug reports, feature requests, documentation improvements, dataset calibration scripts, and pull requests from researchers and engineers.

## Reporting Bugs & Requesting Features

Please open an issue on [GitHub Issues](https://github.com/wi5nuu/colonyai/issues) and include:
- A clear description of the problem or enhancement.
- Steps to reproduce (for bugs), including Python/Node.js versions and OS.
- Expected vs. actual behavior and relevant logs (without sensitive credentials or private laboratory images).

For security vulnerabilities, please follow our responsible disclosure process in [`SECURITY.md`](./SECURITY.md) rather than opening a public issue.

## Development Workflow

1. Fork the repository and create a feature branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. Follow the setup instructions in [`docs/01-getting-started.md`](./docs/01-getting-started.md).
3. Run the automated test suites and linters before committing:
   ```bash
   # Backend tests & linting
   cd backend
   pytest tests/ -v
   bandit -r app/

   # Frontend tests
   cd ../frontend
   npm test
   ```
4. Commit your changes with clear, descriptive commit messages and open a Pull Request against `main`.

## Code of Conduct

All contributors and maintainers are expected to communicate respectfully, constructively, and inclusively in all project spaces.
