## 1. Architecture Overview

The website will be developed as a full-stack Nuxt
application using TypeScript.

The frontend and backend will exist within a single
codebase. Server-side functionality will be provided
by Nitro without requiring a separate backend application.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Nuxt 4 | Full-stack application framework |
| TypeScript | Programming language |
| Vue | User interface |
| Vanilla CSS | Styling |
| Nuxt Content | Markdown content management |
| Nitro | Server-side functionality |
| Cloudflare D1 | Relational database |
| Drizzle ORM | Application database management |
| Nuxt SEO | Search engine optimisation |
| Resend | Transactional email |
| Cloudflare Turnstile | Spam protection |
| Cloudflare Web Analytics | Visitor analytics |
| Google Search Console | Search performance |
| Vitest | Automated testing |
| Cloudflare Workers | Hosting |
| GitHub | Version control and project management |

## 3. Database Architecture

Two separate Cloudflare D1 databases are planned.

### Content Database

Managed by Nuxt Content.

Responsibilities:

- Journal articles.
- Project content.
- Content indexing and querying.

Markdown files remain the source of truth for
content during phase 1.

### Application Database

Managed using Drizzle ORM.

Responsibilities:

- Contact submissions.
- Future administration data.
- Future CMS functionality.

Database schemas and migrations will be version-controlled.

## 4. Content Management

### Phase 1

Content is written in Markdown and maintained through Git.

Publishing content requires a new deployment.

### Phase 2

A custom administration dashboard may replace or extend
the Markdown-based content management workflow.

Content migration will be evaluated before implementation.

## 5. Contact Form

The contact submission process consists of:

1. Client-side validation.
2. Server-side validation.
3. Spam protection verification.
4. Database storage.
5. Email notification.
6. Success or error feedback.

HTML and custom server-side validation will be used
initially. Additional validation libraries may be
introduced when justified.

## 6. Hosting and Environments

The application will be deployed using Cloudflare Workers.

The existing website will remain available through
Cloudflare Pages until the replacement is ready.

Development environments:

- Local development.
- Preview or testing environment.
- Production environment.

Production and development data should remain separate.

## 7. Security

- Keep credentials outside the source repository.
- Use environment variables and Cloudflare secrets.
- Validate incoming server requests.
- Prevent SQL injection.
- Implement spam protection and appropriate rate limiting.
- Protect future administrative endpoints.
- Enable dependency vulnerability monitoring.
- Protect the main branch after initial setup.
- Never commit personal contact submissions.

## 8. Privacy

- Minimise personal data collection.
- Avoid unnecessary tracking cookies.
- Use privacy-conscious analytics.
- Provide a privacy policy.
- Define contact data retention requirements.
- Restrict access to personal information.

## 9. Testing

Automated tests will be introduced incrementally.

Testing priorities:

- Business logic.
- Input validation.
- Contact form functionality.
- Database operations.
- Critical server endpoints.

Manual testing will cover accessibility,
responsiveness and browser compatibility.

## 10. Infrastructure Costs

The project aims to operate within the free tiers
of the selected services.

Target recurring infrastructure cost: EUR 0 per month,
excluding domain registration and renewal.

Service limitations must be monitored.

## 11. Future Architecture

Potential phase 2 additions:

- Authentication.
- Protected administration dashboard.
- Custom content management system.
- Analytics API integrations.
- Additional validation tooling.
- Multilingual support.

Additional dependencies must solve an actual requirement.

## Related Documentation

- [Project Overview](Home)
- [Functional Requirements](Functional-Requirements)
- [Development Workflow & Roadmap](Development-Workflow-and-Roadmap)