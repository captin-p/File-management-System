# Security Policy

I consider security and responsible handling of documents essential to this project. This policy establishes the process for reporting and addressing suspected vulnerabilities in the Document Management System.

## Supported code

Security reports should identify the affected commit, branch, or release. The default branch is the primary target for security maintenance. I do not currently guarantee security updates for historical revisions, third-party forks, or customized deployments. Operators should evaluate updates and validate them in a separate environment before deploying them.

## Reporting a vulnerability

Do not publish suspected security vulnerabilities in public issues, pull requests, or discussions before they have been assessed.

If GitHub private vulnerability reporting is enabled, use the repository's [Security tab](https://github.com/captin-p/File-management-System/security) and select the private reporting option. If that option is unavailable, contact me privately through the contact information available on my [GitHub profile](https://github.com/captin-p). Do not post technical details publicly to request a contact method.

Please include the following information in your private report:

- Identify the affected revision and describe the relevant configuration or environment.
- Explain the suspected vulnerability, its prerequisites, and its potential impact.
- Provide minimal, reproducible steps using a system you own or are authorized to test.
- Include sanitized supporting evidence and suggested remediation, if available.

Do not access other users' documents, retain personal data, disrupt services, or test third-party deployments without authorization. Use synthetic data wherever possible.

## Assessment and coordinated disclosure

I will assess reports according to their reproducibility, severity, and impact, prioritizing issues that may expose sensitive documents, bypass authorization, or compromise application integrity. I aim to communicate progress and coordinate disclosure with reporters when a private communication channel is available.

The project does not currently offer a guaranteed response time, a formal security service-level agreement, or a paid bug bounty. Please allow a reasonable opportunity to investigate and remediate a vulnerability before public disclosure.

## Deployment responsibilities

The software is provided under the MIT License and does not constitute a security certification or a guarantee of regulatory compliance. Before using the system with confidential or personal information, operators must evaluate access controls, uploaded-file delivery, OCR processing, dependency risks, storage permissions, backups, and deployment configuration.

Use unique production credentials, disable debug mode, enforce HTTPS, restrict network exposure, and verify that document access cannot bypass application-level authorization. Keep Django, system packages, OCR tools, and container images updated. Never commit secrets, production records, or database backups to the repository.

Consult the deployment guidance in the [README](README.md) and perform an independent security review before a sensitive production deployment.

**Bright Konadu**  
Project maintainer
