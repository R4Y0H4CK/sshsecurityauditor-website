# SSHSecurity-R4Y0H4CK Auditor — Official Website

Official website and technical publication hub for **[SSHSecurity-r4y0h4ck-auditor](https://github.com/R4Y0H4CK/SSHSecurity-r4y0h4ck-auditor)**, an open-source Python tool for remote SSH cryptographic security assessment and post-quantum readiness evaluation.

## Website

**Live website:** https://r4y0h4ck.github.io/sshsecurityauditor-website/

## About

This repository contains the static website for the SSHSecurity project.

The website provides information about the auditor's capabilities, technical methodology, assessment scope, limitations, and practical articles covering SSH cryptographic security.

It is maintained separately from the main Python application to keep the project's software development and public documentation independent.

## Main Project

**Repository:** https://github.com/R4Y0H4CK/SSHSecurity-r4y0h4ck-auditor

SSHSecurity evaluates SSH protocol security characteristics, including:

- Key exchange algorithms.
- Encryption ciphers and message authentication codes.
- SSH host-key algorithms.
- Compression configuration.
- Terrapin-related security indicators.
- Post-quantum cryptographic readiness.
- CVE intelligence and applicability assessment.

The auditor performs its initial remote assessment without Nmap, SSH credentials, or remote command execution.

## Website Structure

```text
docs/
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
└── articles/
    └── ssh-cryptographic-audit/
        ├── index.html
        └── images/
```

## Publishing

This website is hosted using GitHub Pages.

Publishing configuration:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/docs`

GitHub Pages automatically deploys updates pushed to the configured branch.

## Development

The website uses static HTML and CSS. It does not require a backend, database, Node.js, or a build framework.

To contribute locally:

```bash
git clone git@github.com:R4Y0H4CK/sshsecurityauditor-website.git
cd sshsecurityauditor-website
```

After making changes:

```bash
git add docs/ README.md
git commit -m "Update website content"
git push
```

## Scope and Disclaimer

This repository contains website content and documentation only. The SSH auditing functionality, detection logic, vulnerability assessment, and automated tests belong to the main SSHSecurity repository.

Technical findings should be interpreted according to the assessment methodology and documented limitations of the main project.

## License

See the [main SSHSecurity repository](https://github.com/R4Y0H4CK/SSHSecurity-r4y0h4ck-auditor) for project licensing information.
