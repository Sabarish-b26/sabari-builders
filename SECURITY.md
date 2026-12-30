# Security Policy

## Supported Versions

Only the latest commit on `main` receives security updates.

## Reporting a Vulnerability

Please **do not** open public GitHub issues for security vulnerabilities. Report issues privately via **GitHub Security Advisories** under the repository's **Security** tab, including affected file(s), reproduction steps, and potential impact.

## Static Site Security Notes

- **Web3Forms Access Key:** Keep `YOUR_WEB3FORMS_ACCESS_KEY` as a placeholder in version control; supply your live key only in your deployment configuration or a private fork.
- **Spam Protection:** Leave the hidden `botcheck` honeypot field intact inside `#contactForm` in `index.html`.
- **External Links:** Links opening in new tabs (`target="_blank"`) should include `rel="noopener noreferrer"`.
- **No Sensitive Secrets:** This is a client-side static site — never place private API keys, database credentials, or server tokens inside `index.html` or `js/*.js`.
