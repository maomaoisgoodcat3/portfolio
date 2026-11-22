# Personal Portfolio

A personal portfolio and CV website built around a configurable content system. Visitors can browse public profile information, projects, links, skills, and an AI-powered chatbot, while an authenticated administrator manages content and monitors chatbot activity.

The project is a monorepo with a Next.js and TypeScript frontend and a FastAPI backend powered by PostgreSQL.

## User Background

![Public user interface](docs/images/user_background.png)

The public interface presents the owner's profile and portfolio content in a clean, dark, high-contrast layout.

- Displays an avatar and personal identity in a fixed sidebar.
- Includes public links, contact actions, biography, projects, skills, and other portfolio blocks.
- Keeps private or administrative content hidden from the public site.
- Provides a Reveal action for protected contact information.
- Includes a chatbot for questions about the public portfolio.

## Login

![Administrator login](docs/images/login.png)

The administration area has a dedicated sign-in page for the administrator. There is no public account registration flow.

- Accepts the administrator email and password.
- Continues into a separate verification step after credentials are submitted.
- Returns the same generic login error for failed sign-in attempts.
- Restricts administrative APIs to authenticated administrators.

## Login TOTP

![Microsoft Authenticator TOTP verification](docs/images/login_topt.png)

Administrators complete login with an additional verification code.

- The TOTP field accepts a Microsoft Authenticator code or a recovery code.
- Two-factor authentication is required after the password step.
- TOTP and recovery codes are processed without exposing secrets or sensitive authentication details.
- The verification step protects the administrative dashboard from password-only access.

## Admin Background

![Administrator dashboard](docs/images/admin_background.png)

The admin dashboard provides a central interface for managing portfolio content.

- Shows a save confirmation after administrative changes.
- Includes a logout action.
- Provides a form for creating a new content block.
- Supports block types such as `about`, `profile`, `links`, and `skills`.
- Allows administrators to set title, content, tags, and visibility.
- Offers advanced JSON editing for detailed block configuration.

## List Box

![Content block list](docs/images/list_box.png)

The block list gives the administrator a complete overview of the content structure.

- Displays every block in its configured position.
- Shows the block type and public/admin visibility.
- Supports moving blocks up or down.
- Provides Edit and Delete actions for each block.
- Shows public blocks such as Profile, Facebook, Bio, Skills, and AI domains.
- Creates new blocks through the page-level Create action.

## Edit Box

![Content block editor](docs/images/edit_box.png)

Each block can be edited through a dedicated panel.

- Displays the block type, title, tags, and visibility.
- Shows the block's current position in the portfolio layout.
- Allows title and tag values to be updated.
- Supports public or admin-only visibility.
- Provides a Save block action.
- Includes advanced JSON editing for custom configuration.

## Chatbox Control

![Chatbox monitoring panel](docs/images/chatbox_control.png)

The chatbot control panel lets the administrator monitor agent usage and errors.

- Shows whether the chatbot is enabled.
- Displays the current daily usage against the configured daily limit.
- Lists chat timestamps, language, questions, character counts, and refusal/error status.
- Records model timeout and failed-request errors.
- Helps administrators identify slow or failed conversations.
- Uses anonymized operational data for monitoring.

## Architecture

| Area | Technology |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Authentication | Argon2id, TOTP, recovery codes, secure sessions, CSRF protection |
| AI | RAG chatbot with public portfolio data |
| Local development | Docker Compose |
| Deployment | Vercel and GitHub Actions |

## Getting Started

### Requirements

- Python 3.12
- Node.js and npm
- Docker with Docker Compose
- PostgreSQL through the provided Docker service

### Backend

Create the local environment configuration in `be/.env` from `be/.env.example`, then start the database and API:

```bash
docker compose up --build
```

The API is available at `http://127.0.0.1:8000`.

### Frontend

From the repository root:

```bash
cd fe
npm install
npm run dev
```

The website is available at `http://127.0.0.1:3000`.

## Repository Layout

```text
be/                  FastAPI backend
fe/                  Next.js frontend
content/             Public content source files
docs/                Planning and project conventions
docker-compose.yml   Local PostgreSQL and API services
```
