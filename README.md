# 🎓 ISET Clubs

A **Symfony 7.4** web application for managing university student clubs, events, recruitment campaigns, applications, memberships, and complaints (*réclamations*).

---

## ✨ Features

### 🔐 Authentication & Security
- **Registration & Admin Approval**: New users register via `/register` and must be approved by an administrator (`isApproved`) before they can log in (`UserChecker`).
- **Email OTP Verification**: Both registration and login require a 6-digit one-time passcode (OTP) sent via email, valid for 10 minutes (`AppAuthenticator`, `OtpController`, `OtpCheckSubscriber`).
- **Role-Based Access Control**: Supports `ROLE_USER`, `ROLE_PRESIDENT`, `ROLE_RESPONSABLE`, and `ROLE_ADMIN`.

### 🏛️ Clubs & Memberships
- **Club Directory**: Browse validated clubs (`/club`), view club details (`/club/{id}`), and submit new club proposals (`/club/new`, pending admin approval; the creator is assigned as `President`).
- **Join & Leave**: Authenticated users can request to join a club (`/club-member/join/{id}`) or leave it (`/club-member/leave/{id}`).
- **Club Dashboard (`/mon-club`)**: Approved club members can view their club's events, members, and recruitment campaigns. Club `President` and `Responsable` roles can approve or reject pending membership requests.

### 📅 Events & Feedback
- **Event Discovery**: Browse validated events (`/evenement/`) and view event details (`/evenement/{id}`).
- **Event Creation**: Club members can create events (`/evenement/create`) with an uploaded image; new events start as `pending` until validated by an admin.
- **Participation & Feedback**: Users can register to participate in events (`/evenement/{id}/participer`) and submit ratings and reviews (`Feedback`).

### 💼 Recruitment & Applications (*Candidatures*)
- **Recruitment Offers**: Browse validated recruitment campaigns (`/recrutement/`) and view details (`/recrutement/{id}`). Club managers can create, edit, and delete offers.
- **Apply with CV**: Authenticated users can apply to a recruitment offer (`/candidature/postuler/{id}`) with a motivation message and a PDF CV upload, and track their applications at `/candidature/mes-candidatures`.
- **Application Review**: Admins, Presidents, and Responsables can review and approve/reject applications at `/candidature/manage`. Approving an application automatically adds the applicant as an approved club member.

### 📋 Complaints (*Réclamations*)
- **Submit & Track**: Authenticated users can submit complaints (`/reclamation/new`) and view the status of their own submissions (`/reclamation/`).

### 🛠️ Admin Dashboard (`/admin`)
Protected by `ROLE_ADMIN`, the admin panel provides:
- Overview statistics and pending-item counters.
- **Users**: Approve, reject, or delete user accounts (`/admin/users`).
- **Clubs & Members**: Validate or reject new clubs (`/admin/clubs`) and pending memberships (`/admin/club-members`).
- **Events & Recruitments**: Validate or reject submitted events (`/admin/events`) and recruitment offers (`/admin/recrutements`).
- **Complaints**: Resolve or reject user complaints (`/admin/reclamations`).

---

## 🧱 Tech Stack

- **Backend**: PHP `>= 8.2`, Symfony `7.4`, Doctrine ORM `3.6`, Doctrine Migrations `3.7`
- **Security & Mail**: Symfony Security Bundle, Symfony Mailer (`symfony/google-mailer`), Symfony Messenger
- **Frontend**: Twig, Bootstrap `5.3`, Bootstrap Icons, Tabler Icons, Symfony AssetMapper (`@hotwired/stimulus`, `@hotwired/turbo`), custom `assets/css/iset-theme.css`
- **Database**: MySQL / MariaDB (default in `.env`) or PostgreSQL `16` (configured in `compose.yaml`)
- **Testing**: PHPUnit `11.5`, Symfony BrowserKit & CSS Selector

---

## 🗄️ Data Model

The Doctrine schema (`src/Entity/`) consists of:

| Entity | Description |
| :--- | :--- |
| `User` | User account, roles, profile picture, approval & OTP verification state |
| `Club` | Club profile, domain, logo, website (`wbsite`), and validation status |
| `ClubMember` | Membership link between `User` and `Club` with `role` and `status` |
| `Evenement` | Club event with dates, location, image, and validation status |
| `Participation` | Registration linking a `User` to an `Evenement` |
| `Feedback` | User rating and review on an `Evenement` |
| `Recrutement` | Club recruitment campaign with requirements, deadline, and status |
| `Candidature` | User application for a `Recrutement` with reference number (`no`) and CV filename |
| `Reclamation` | User complaint with subject, message, and resolution status |

---

## 📁 Project Structure

```text
iset-clubs/
├── assets/                 # JS entrypoints, Stimulus controllers, and custom CSS (iset-theme.css)
├── bin/                    # Symfony console and PHPUnit binaries
├── config/                 # Bundle, package, security, and routing configuration
├── migrations/             # Doctrine database migrations
├── public/                 # Web root (index.php) and uploaded media (uploads/)
├── src/
│   ├── Controller/         # Application, club, event, recruitment, and admin controllers
│   ├── Entity/             # Doctrine ORM entities
│   ├── EventSubscriber/    # OtpCheckSubscriber enforcing OTP verification
│   ├── Form/               # Symfony Form types
│   ├── Repository/         # Doctrine repositories
│   └── Security/           # AppAuthenticator and UserChecker
├── templates/              # Twig templates organized by feature
└── tests/                  # PHPUnit test bootstrap and test suites
```

---

## 🚀 Getting Started

### Prerequisites
- PHP `>= 8.2` (with `ctype`, `iconv`, and PDO database extensions)
- [Composer](https://getcomposer.org/)
- MySQL / MariaDB (or Docker for PostgreSQL via `compose.yaml`)
- [Symfony CLI](https://symfony.com/download) (optional, for the local dev server)

### Installation

1. **Install PHP dependencies**
   ```bash
   composer install
   ```

2. **Configure environment variables**
   Create a `.env.local` file in the project root to override `.env` settings for your local environment:
   ```dotenv
   APP_ENV=dev
   APP_SECRET=change_this_to_a_random_secret

   # MySQL / MariaDB example:
   DATABASE_URL="mysql://root:@127.0.0.1:3306/iset_clubs?serverVersion=10.4.32-MariaDB&charset=utf8mb4"

   # Or PostgreSQL (with Docker compose.yaml):
   # DATABASE_URL="postgresql://app:!ChangeMe!@127.0.0.1:5432/app?serverVersion=16&charset=utf8"

   # Mailer (used for OTP verification emails):
   MAILER_DSN=gmail://your-email@gmail.com:your-app-password@default
   ```

3. **Create the database and run migrations**
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```

   *(Optional)* If using Docker for PostgreSQL:
   ```bash
   docker compose up -d
   php bin/console doctrine:migrations:migrate
   ```

4. **Ensure upload directories exist**
   Uploaded files are stored under `public/uploads/`:
   - `public/uploads/profiles`
   - `public/uploads/clubs`
   - `public/uploads/events`
   - `public/uploads/cvs`

5. **Start the development server**
   Using Symfony CLI:
   ```bash
   symfony server:start
   ```
   Or using PHP's built-in server:
   ```bash
   php -S 127.0.0.1:8000 -t public
   ```

   Then open `http://127.0.0.1:8000/home` in your browser.

---

## 🧪 Running Tests

Run the PHPUnit test suite with:
```bash
php bin/phpunit
```
