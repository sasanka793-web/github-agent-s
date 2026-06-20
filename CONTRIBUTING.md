# Contributing to This Project

Thank you for considering contributing! By participating in this project, you agree to follow these guidelines to make the collaboration smooth and effective.

## How to Contribute

1. **Fork the repository**
   - Click the **Fork** button at the top right of the repo page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/repo-name.git
   cd repo-name
   ```
3. **Create a new branch**
   ```bash
   git checkout -b <feature-or-fix-name>
   ```
4. **Make your changes**
   - Follow the coding style guidelines (see below).
   - Add or update tests as appropriate.
5. **Commit your changes**
   ```bash
   git add .
   git commit -m "<type>(scope): <short description>"
   ```
   Use conventional commit messages (e.g., `feat(parser): add new token support`).
6. **Push to your fork**
   ```bash
   git push origin <feature-or-fix-name>
   ```
7. **Open a Pull Request**
   - Go to the original repository and click **New Pull Request**.
   - Provide a clear title and description, referencing any related issues (e.g., `Closes #42`).
   - Ensure the PR passes all CI checks.

## Code Style

- Use **black** for formatting and **ruff** for linting. The project is configured to run these tools in CI.
- Follow **PEP 8** naming conventions.
- Add type hints where possible; the project uses **mypy** for static type checking.

## Testing

- Write unit tests for new functionality using **pytest**.
- Keep test coverage above 80 %.
- Run tests locally before submitting a PR:
  ```bash
  pytest
  ```

## Documentation

- Update the README or relevant docstrings when adding features.
- If you add a new public API, include an entry in the project’s documentation section.

## Issues

- Search existing issues before opening a new one.
- Provide a clear, concise description, steps to reproduce (if a bug), and any relevant logs or screenshots.

## Pull Request Checklist

- [ ] My code follows the project’s style guidelines.
- [ ] I have added tests that cover my changes.
- [ ] All existing and new tests pass.
- [ ] I have updated documentation where necessary.
- [ ] I have signed the Contributor License Agreement (if required).

## Getting Help

If you have questions, feel free to comment on an issue or reach out via the project's discussion board.

---

Thank you for helping make this project better! 🎉
