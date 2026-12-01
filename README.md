# Saima Thasleem — Cybersecurity Portfolio Website

A responsive, database-free personal cybersecurity portfolio website built for **Saima Thasleem** (`B.Tech – Artificial Intelligence and Data Science (AIDS)`, `Global Institute of Engineering and Technology`).

## Features

- **7 Dedicated Portfolio Views**:
  1. **Home / Hero (`/`)**: Introduction, headline (`Aspiring Cybersecurity Researcher | Ethical Hacking Enthusiast`), interactive terminal card, CTAs (`View My Projects`, `Download Resume`, `Contact Me`), and featured projects.
  2. **About Me (`/about`)**: Education, cybersecurity learning journey, completed courses, interests, and career goals.
  3. **Skills & Technologies (`/skills`)**: Category-filterable cards (`Programming`, `Cybersecurity`, `Security Concepts`, `Tools`, `AI`) using honest learning-stage indicators without invented percentage scores.
  4. **Ethical Hacking (`/ethical-hacking`)**: Responsible testing methodology strip and study areas covering Ethical Hacking Fundamentals, Web Application Security, Reconnaissance, Vulnerability Assessment, Bug Bounty Fundamentals, Security Testing, and Responsible Vulnerability Disclosure.
  5. **Security Tools (`/tools`)**: Cards for Burp Suite, Nmap, OWASP ZAP, Postman, Google Chrome Developer Tools, and Python.
  6. **Certifications & Courses (`/certifications`)**: Completed courses (`Cybersecurity`, `Ethical Hacking`, `Java Programming`, `Python with AI`) with dedicated placeholders for certificate images, providers, and completion dates.
  7. **Contact (`/contact`)**: Phone (`9003365088`), Email (`saimathasleem2008@gmail.com`), editable LinkedIn/GitHub placeholders, and a CSRF-protected, rate-limited, Zod-validated contact form.
- **No Database Required**: Portfolio content lives cleanly in `src/data/portfolioData.js`, and contact inquiries/audit events are appended to newline-delimited JSON logs (`logs/`).
- **Downloadable PDF Resume**: Served safely via `GET /api/resume/download` (`public/assets/Saima_Thasleem_Resume.pdf`).

## Quick Start

```bash
npm install
npm start
```

Open `http://127.0.0.1:3000` in your browser.

## Customizing Your Content

- **Update LinkedIn / GitHub / Projects**: Edit `src/data/portfolioData.js`.
- **Add Certificate Images, Providers & Dates**:
  1. Place certificate image files (e.g., `cybersecurity.png`) inside `public/assets/certificates/`.
  2. Update `provider`, `completionDate`, and `imageUrl` (e.g., `/assets/certificates/cybersecurity.png`) in `src/data/portfolioData.js`.
- **Replace Resume PDF**: Replace `public/assets/Saima_Thasleem_Resume.pdf` with your updated PDF, or run `npm run generate:resume` to regenerate the starter PDF from `src/data/portfolioData.js`.

## Running Tests

```bash
npm test
```

See [DEPLOYMENT.md](./DEPLOYMENT.md) for production HTTPS deployment and [SECURITY_TESTING.md](./SECURITY_TESTING.md) for verified security controls.
