# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.2.x   | :white_check_mark: |
| 1.1.x   | :x:                |
| < 1.1   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability, please report it responsibly.

### How to Report

1. **DO NOT** create a public GitHub issue for security vulnerabilities
2. Email security concerns to: security@your-email.com
3. Include the following information:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

### Response Timeline

- **Initial Response**: Within 48 hours
- **Status Update**: Within 7 days
- **Resolution Target**: Within 30 days for critical issues

### Security Best Practices

When using mcp-huggingfetch:

1. **Token Security**
   - Never commit tokens to version control
   - Use environment variables for sensitive data
   - Rotate tokens regularly

2. **File System Security**
   - Validate all file paths
   - Use absolute paths when possible
   - Be cautious with user-provided paths

3. **Network Security**
   - Always use HTTPS for HuggingFace API calls
   - Verify SSL certificates
   - Be aware of proxy configurations

## Security Features

- Automatic token masking in logs
- Path traversal prevention
- Input validation on all user inputs
- Secure file permission handling

## Acknowledgments

We appreciate responsible disclosure and will acknowledge security researchers who help improve our project's security.