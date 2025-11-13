# Contributing to Event Processing Platform

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the project.

## Development Setup

1. Fork the repository
2. Clone your fork: `git clone <your-fork-url>`
3. Create a virtual environment: `python -m venv venv`
4. Activate it: `source venv/bin/activate` (or `venv\Scripts\activate` on Windows)
5. Install dependencies: `pip install -r requirements.txt`
6. Set up environment variables: Copy `.env.example` to `.env` and configure
7. Run tests: `pytest tests/ -v`

## Code Style

- Follow PEP 8 style guide
- Use Black for code formatting: `black app/ tests/`
- Use isort for import sorting: `isort app/ tests/`
- Type hints are encouraged
- Maximum line length: 100 characters

## Testing

- Write tests for all new features
- Maintain test coverage above 80%
- Run tests before submitting: `pytest tests/ -v --cov=app`

## Pull Request Process

1. Create a feature branch: `git checkout -b feature/your-feature-name`
2. Make your changes
3. Write/update tests
4. Ensure all tests pass
5. Update documentation if needed
6. Submit a pull request with a clear description

## Commit Messages

Use clear, descriptive commit messages:
- `feat: Add new analytics endpoint`
- `fix: Resolve event processing bug`
- `docs: Update API documentation`
- `test: Add tests for event service`

## Questions?

Feel free to open an issue for questions or discussions.

