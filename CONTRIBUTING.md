# Contributing to the Document Management System

Thank you for your interest in improving the Document Management System (DMS). I maintain this project with an emphasis on maintainability, responsible document handling, clear documentation, and reproducible development. I welcome constructive contributions that advance these objectives.

## Scope of contributions

Contributions may address application defects, document organization, search, OCR processing, accessibility, organizational permissions, automated tests, deployment documentation, and developer experience. Before undertaking a significant architectural change, open an issue explaining the problem, the proposed solution, the alternatives considered, and the expected impact. This allows us to agree on the direction before implementation begins.

## Development workflow

1. Fork the repository, clone your fork, and configure the development environment using the instructions in the [README](README.md).
2. Create a descriptive branch from the latest version of the default branch.
3. Implement a focused change and update relevant documentation and tests.
4. Run Django's system checks and automated tests in an isolated development environment.
5. Commit your changes using a clear message that explains their purpose.
6. Push the branch to your fork and open a pull request against the default branch.

Run the following commands after configuring the development database and installing the dependencies:

```bash
python manage.py check
python manage.py test
python manage.py makemigrations --check --dry-run
```

Include the required migration files when you change Django models. Use PostgreSQL to validate changes that depend on PostgreSQL-specific behavior, and use synthetic documents and accounts in tests.

## Engineering standards

- Follow the existing project structure and Django conventions. Prefer readable, focused functions and descriptive names.
- Preserve authorization checks in application views, APIs, document retrieval, and organizational boundaries. Do not rely on hidden interface elements as an access control mechanism.
- Validate untrusted inputs and uploaded files. Avoid exposing document contents, credentials, personal information, or other sensitive material in logs, examples, or tests.
- Keep dependencies justified and document changes to configuration, database schemas, or deployment behavior.
- Add meaningful regression tests for bug fixes and explain any limitations in test coverage.

## Pull request expectations

Describe the problem, the implementation, the tests performed, and any migration or deployment implications. Include screenshots for relevant user interface changes, using fictional data. Keep unrelated refactoring out of the pull request.

I review contributions for correctness, security, maintainability, compatibility, and alignment with the project's purpose. A submission does not guarantee acceptance. I may request revisions or decline changes that introduce unnecessary complexity or unacceptable risks.

## Reporting issues

Use [GitHub Issues](https://github.com/captin-p/File-management-System/issues) for reproducible defects and feature proposals. Include the environment, affected revision, reproduction steps, expected behavior, and actual behavior. Do not include private documents or credentials.

Report suspected vulnerabilities privately in accordance with the [Security Policy](SECURITY.md), rather than through a public issue.

## Licensing and community conduct

By submitting a contribution, you confirm that you have the right to submit it under the project's [MIT License](LICENSE). Disclose any third-party material and its applicable license. All participation is subject to the [Code of Conduct](CODE_OF_CONDUCT.md).

**Bright Konadu**  
Project maintainer
