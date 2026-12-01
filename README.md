# College TechFest Management Website

A role-based web platform for managing a college technical festival. The website helps participants discover events and register, organizers manage the events assigned to them, and administrators manage the fest from one dashboard.


## 1. Project Overview

**Project name:** College TechFest Website  
**Stack:** PHP 8+, MySQL 8+, HTML5, CSS3, JavaScript, Bootstrap 5 (optional)  
**Architecture:** PHP server-rendered pages using a simple MVC-inspired structure  
**Local development:** XAMPP / WAMP / LAMP

### Goals
- Publish fest information, event details, schedules, venue information, and announcements.
- Allow students to create accounts, sign in, and register for events.
- Give organizers tools to manage assigned events and participants.
- Give administrators control over users, event categories, events, registrations, announcements, and site settings.
- Avoid duplicate registrations and unauthorized access through server-side validation and role checks.

### Scope (initial release)
- Authentication and role-based access
- Event catalog and event details
- Individual registration (team registration can be added in a later phase)
- Participant registration list for organizers
- Admin dashboard and CRUD operations
- Announcements
- Event schedule and venue information
- Responsive layout for phones, tablets, and desktops

### Out of scope for initial release
- Online payment gateway
- QR-based entry/check-in
- Team captain/team member workflows
- Live leaderboards and judging system
- Email/SMS/WhatsApp notifications (can be added later)

---

## 2. Roles and Responsibilities

| Role | Permissions | Responsibilities |
|---|---|---|
| Participant | View public events; register/cancel own registration; view own registrations | Keep registration information accurate; follow event rules; attend on time |
| Organizer | View/manage assigned events; view participants; update event status/details within permitted scope | Maintain event information; verify participant lists; coordinate event-day execution |
| Admin | Full access to users, organizers, events, categories, registrations, announcements, settings | Approve/publish events; assign organizers; maintain platform; monitor data and access |
| Developer / Project Lead | Repository, code review, releases, task assignment | Coordinate scope, review pull requests, maintain quality and release checklist |

**Security rule:** Do not rely on hiding a button in the UI. Every restricted page and action must verify the user's role on the server.

---

## 3. Features and Modules

### Public website
- Home page: fest branding, hero banner, featured events, countdown (optional), quick links
- About fest: description, team, sponsors, contact information
- Event listing: search/filter by category and date
- Event details: rules, description, date/time, venue, capacity, registration deadline, organizer contact
- Schedule: list of events by day/time
- Announcements: public news and updates

### Participant module
- Sign up, login, logout
- Participant profile
- Browse event catalog
- Register for an event
- See registration status and registered events
- Cancel registration (only if enabled and before deadline)

### Organizer module
- Organizer dashboard
- List of assigned events
- Update permitted event fields
- View registrations and participant details for assigned events
- Export participant list (CSV; optional)
- Mark registrations checked-in (future enhancement)

### Admin module
- Dashboard summary (users, events, registrations)
- User management and role changes
- Event categories CRUD
- Event CRUD and publishing controls
- Organizer assignment
- Registration management
- Announcement CRUD
- Audit/activity log (recommended)

---

## 4. Project Entities (Database Domain)

These are the core entities/tables and what each represents.

| Entity | Purpose | Important relationships |
|---|---|---|
| `users` | Accounts for participants, organizers, and admins | A user can create many registrations; organizers can be assigned to many events |
| `categories` | Event grouping, such as Coding, Robotics, Gaming, Design | A category has many events |
| `events` | Event information, rules, dates, capacity, venue, status | Each event belongs to one category and can have many registrations; may have multiple organizers |
| `event_organizers` | Join table linking events and organizer users | Many-to-many between events and organizers |
| `registrations` | Participant sign-up for an event | Links one participant to one event; unique participant/event pair |
| `announcements` | News and updates published by admins | Created by one admin user |
| `audit_logs` | Record important admin/organizer actions (recommended) | Actor is a user; log stores action and target details |


## 5. Database Design

### Entity relationship overview

```mermaid
erDiagram
    USERS ||--o{ REGISTRATIONS : submits
    CATEGORIES ||--o{ EVENTS : groups
    EVENTS ||--o{ REGISTRATIONS : receives
    USERS ||--o{ EVENT_ORGANIZERS : assigned
    EVENTS ||--o{ EVENT_ORGANIZERS : managed_by
    USERS ||--o{ ANNOUNCEMENTS : authors
    USERS ||--o{ AUDIT_LOGS : performs
```

### SQL database setup
Create a database in phpMyAdmin or run this script using MySQL CLI.

```sql
CREATE DATABASE college_techfest
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE college_techfest;

-- Accounts: participant, organizer, or admin.
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    email VARCHAR(190) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('participant','organizer','admin') NOT NULL DEFAULT 'participant',
    phone VARCHAR(25) NULL,
    college_department VARCHAR(120) NULL,
    student_roll_no VARCHAR(50) NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_users_role (role),
    INDEX idx_users_active (is_active)
) ENGINE=InnoDB;

CREATE TABLE categories (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;


CREATE TABLE events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    category_id BIGINT UNSIGNED NOT NULL,
    title VARCHAR(180) NOT NULL,
    slug VARCHAR(200) NOT NULL UNIQUE,
    short_description VARCHAR(500) NULL,
    description TEXT NOT NULL,
    rules TEXT NULL,
    event_date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    venue VARCHAR(180) NOT NULL,
    max_participants INT UNSIGNED NULL,
    registration_deadline DATETIME NULL,
    banner_path VARCHAR(255) NULL,
    status ENUM('draft','published','cancelled','completed') NOT NULL DEFAULT 'draft',
    created_by BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_events_category FOREIGN KEY (category_id) REFERENCES categories(id),
    CONSTRAINT fk_events_creator FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_events_date (event_date),
    INDEX idx_events_status (status),
    INDEX idx_events_category (category_id)
) ENGINE=InnoDB;


-- Organizers can be assigned to multiple events and events can have multiple organizers.
CREATE TABLE event_organizers (
    event_id BIGINT UNSIGNED NOT NULL,
    organizer_id BIGINT UNSIGNED NOT NULL,
    assigned_by BIGINT UNSIGNED NOT NULL,
    assigned_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (event_id, organizer_id),
    CONSTRAINT fk_eo_event FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE,
    CONSTRAINT fk_eo_organizer FOREIGN KEY (organizer_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_eo_assigned_by FOREIGN KEY (assigned_by) REFERENCES users(id)
) ENGINE=InnoDB;


CREATE TABLE registrations (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    event_id BIGINT UNSIGNED NOT NULL,
    participant_id BIGINT UNSIGNED NOT NULL,
    registration_code VARCHAR(30) NOT NULL UNIQUE,
    status ENUM('registered','cancelled','checked_in') NOT NULL DEFAULT 'registered',
    registered_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cancelled_at DATETIME NULL,
    CONSTRAINT fk_reg_event FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE,
    CONSTRAINT fk_reg_participant FOREIGN KEY (participant_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE KEY uq_participant_event (event_id, participant_id),
    INDEX idx_reg_event_status (event_id, status),
    INDEX idx_reg_participant (participant_id)
) ENGINE=InnoDB;


CREATE TABLE announcements (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(180) NOT NULL,
    body TEXT NOT NULL,
    visibility ENUM('public','participants','organizers') NOT NULL DEFAULT 'public',
    published_at DATETIME NULL,
    is_published BOOLEAN NOT NULL DEFAULT FALSE,
    created_by BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_announcement_creator FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_announcement_published (is_published, published_at)
) ENGINE=InnoDB;


CREATE TABLE audit_logs (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    actor_user_id BIGINT UNSIGNED NULL,
    action VARCHAR(100) NOT NULL,
    entity_type VARCHAR(80) NOT NULL,
    entity_id BIGINT UNSIGNED NULL,
    details JSON NULL,
    ip_address VARCHAR(45) NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_audit_actor FOREIGN KEY (actor_user_id) REFERENCES users(id) ON DELETE SET NULL,
    INDEX idx_audit_actor (actor_user_id),
    INDEX idx_audit_entity (entity_type, entity_id),
    INDEX idx_audit_created (created_at)
) ENGINE=InnoDB;
```

### Seed categories

```sql
INSERT INTO categories (name, description) VALUES
('Coding', 'Programming and software development competitions'),
('Robotics', 'Robotics, automation and hardware challenges'),
('Gaming', 'Competitive gaming events'),
('Innovation', 'Product, startup and innovation challenges'),
('Design', 'UI/UX, graphics and creative competitions');
```

### Create the first administrator safely
Do **not** store a plain-text password in SQL. Generate a hash with PHP and insert it.

```php
<?php
// Run once from a temporary local script, then delete that script.
$hash = password_hash('ChangeThisStrongPassword!', PASSWORD_DEFAULT);
echo $hash;
```

Copy the output hash into this query (replace the sample values):

```sql
INSERT INTO users (full_name, email, password_hash, role)
VALUES ('Fest Administrator', 'admin@example.com', 'PASTE_GENERATED_HASH_HERE', 'admin');
```

Delete the temporary hash-generation script and change the example password immediately. Never commit real credentials.

---

## 6. Suggested File & Folder Structure

```text
college-techfest/
├── README.md
├── .gitignore
├── config/
│   ├── config.example.php       # Example config; no real secrets
│   └── database.php             # PDO connection setup
├── database/
│   ├── schema.sql              # Table definitions
│   └── seed.sql                # Initial categories/sample data
├── public/                      # Web server document root
│   ├── index.php                # Public homepage/router entry
│   ├── assets/
│   │   ├── css/
│   │   │   ├── style.css
│   │   │   └── admin.css
│   │   ├── js/
│   │   │   ├── main.js
│   │   │   └── registration.js
│   │   ├── images/
│   │   └── uploads/               # Event images; validate uploads
│   ├── events/
│   │   ├── index.php              # Event catalog
│   │   └── show.php               # Event detail
│   ├── auth/
│   │   ├── login.php
│   │   ├── register.php
│   │   └── logout.php
│   ├── participant/
│   │   ├── dashboard.php
│   │   ├── my-registrations.php
│   │   └── register-event.php
│   ├── organizer/
│   │   ├── dashboard.php
│   │   ├── assigned-events.php
│   │   └── participants.php
│   └── admin/
│       ├── dashboard.php
│       ├── users/
│       ├── categories/
│       ├── events/
│       ├── registrations/
│       └── announcements/
├── app/
│   ├── controllers/
│   │   ├── AuthController.php
│   │   ├── EventController.php
│   │   ├── RegistrationController.php
│   │   └── AdminController.php
│   ├── models/
│   │   ├── User.php
│   │   ├── Event.php
│   │   ├── Category.php
│   │   └── Registration.php
│   ├── middleware/
│   │   ├── auth.php
│   │   └── role-check.php
│   ├── helpers/
│   │   ├── csrf.php
│   │   ├── validation.php
│   │   └── response.php
│   └── views/
│       ├── layouts/
│       ├── components/
│       ├── auth/
│       ├── events/
│       ├── participant/
│       ├── organizer/
│       └── admin/
└── docs/
    ├── wireframes.md
    ├── database-design.md
    └── testing-checklist.md
```

**Structure notes:**
- `public/` is the only directory that should be directly exposed by the web server.
- `app/` contains PHP application logic and templates. Keep it outside the public web root in production.
- `config/` contains configuration and database connection code. Do not commit actual secrets.
- `database/` contains version-controlled SQL scripts.
- `docs/` contains diagrams, UI notes, testing plans, and team decisions.
- For a small class project hosted on XAMPP, this layout can be simplified, but keep credentials and business logic out of public assets.

---

## 7. Database Connection (PDO)

Create `config/database.php`:


```php
<?php
$host = '127.0.0.1';
$db   = 'college_techfest';
$user = 'root';             // Local XAMPP default; use a dedicated DB user outside local development
$pass = '';                  // Local XAMPP default only; never use blank credentials in production
$charset = 'utf8mb4';

$dsn = "mysql:host=$host;dbname=$db;charset=$charset";
$options = [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
];

try {
    $pdo = new PDO($dsn, $user, $pass, $options);
} catch (PDOException $e) {
    // Log the actual error server-side. Do not expose DB details to visitors.
    error_log($e->getMessage());
    http_response_code(500);
    exit('Database connection failed.');
}
```

Use PDO prepared statements for all user-provided values. Do not concatenate user input into SQL.

---

## 8. Registration Logic (Rules to Enforce)

Before inserting a registration, check:
1. The user is logged in and has the `participant` role.
2. The event exists and is `published`.
3. Registration deadline has not passed.
4. Capacity has not been reached (if capacity is configured).
5. The participant is not already registered.
6. Use a transaction when checking capacity and inserting to reduce race-condition risk.
7. Generate a unique registration code on the server.
8. Validate CSRF token and use POST for state-changing actions.

The database unique constraint on `(event_id, participant_id)` is the final safeguard against duplicate registrations.


## 9. Security Checklist

- [ ] Use `password_hash()` and `password_verify()` for passwords.
- [ ] Regenerate session ID after login (`session_regenerate_id(true)`).
- [ ] Set secure session cookie options when HTTPS is enabled.
- [ ] Enforce roles on the server for every protected route/action.
- [ ] Use PDO prepared statements.
- [ ] Escape output with `htmlspecialchars()` to reduce XSS risk.
- [ ] Use CSRF tokens for forms that change data.
- [ ] Validate uploaded file extension, MIME type, size, and generated filename. Never trust the submitted filename.
- [ ] Keep secrets out of Git; use ignored local config/environment values.
- [ ] Use HTTPS in production.
- [ ] Do not display detailed SQL/PHP errors to users in production.
- [ ] Validate input on the server, even if JavaScript validation exists.
- [ ] Admin role changes and event deletion should require confirmation and be logged.

---

## 10. Project Task Breakdown (Issue Tracker)

Create these as GitHub Issues. Suggested labels: `frontend`, `backend`, `database`, `security`, `documentation`, `bug`, `priority:high`, `priority:medium`, `priority:low`.


### Phase 0 — Planning and Repository Setup
- [ ] **TFS-001:** Confirm fest name, theme, dates, logo, colors, and content owners.
- [ ] **TFS-002:** Confirm initial scope and freeze MVP feature list.
- [ ] **TFS-003:** Create GitHub repository and add README.
- [ ] **TFS-004:** Set branch strategy and issue labels.
- [ ] **TFS-005:** Install PHP, MySQL, Apache (XAMPP/WAMP/LAMP), and Git.
- [ ] **TFS-006:** Create project folder structure.
- [ ] **TFS-007:** Create database and run schema/seed scripts.
- [ ] **TFS-008:** Add `.gitignore` and configuration example.

### Phase 1 — UI Design and Public Pages
- [ ] **TFS-101:** Design desktop/mobile wireframes.
- [ ] **TFS-102:** Create global header, navigation, footer.
- [ ] **TFS-103:** Build homepage hero and featured events.
- [ ] **TFS-104:** Build About/Contact page.
- [ ] **TFS-105:** Build event listing page with category filters.
- [ ] **TFS-106:** Build event details page.
- [ ] **TFS-107:** Build schedule page.
- [ ] **TFS-108:** Build announcements display.
- [ ] **TFS-109:** Add responsive styling and accessibility basics.

### Phase 2 — Authentication and Accounts
- [ ] **TFS-201:** Participant sign-up form and validation.
- [ ] **TFS-202:** Secure login using password hash verification.
- [ ] **TFS-203:** Logout and session handling.
- [ ] **TFS-204:** Participant profile page.
- [ ] **TFS-205:** Server-side auth middleware/helper.
- [ ] **TFS-206:** Role authorization helpers.
- [ ] **TFS-207:** Password reset flow (optional MVP; email setup required).

### Phase 3 — Participant Features
- [ ] **TFS-301:** Participant dashboard.
- [ ] **TFS-302:** Browse/search/filter events.
- [ ] **TFS-303:** Event registration endpoint/page.
- [ ] **TFS-304:** Duplicate registration prevention.
- [ ] **TFS-305:** Capacity and deadline enforcement.
- [ ] **TFS-306:** My registrations page.
- [ ] **TFS-307:** Registration cancellation policy and action.
- [ ] **TFS-308:** Confirmation/registration code display.

### Phase 4 — Organizer Features
- [ ] **TFS-401:** Organizer dashboard.
- [ ] **TFS-402:** Show events assigned to current organizer only.
- [ ] **TFS-403:** Event details/edit form with permitted fields.
- [ ] **TFS-404:** Participant list for assigned event only.
- [ ] **TFS-405:** Search/sort/filter registrations.
- [ ] **TFS-406:** Export participant list to CSV (optional).

### Phase 5 — Admin Features
- [ ] **TFS-501:** Admin dashboard and metrics.
- [ ] **TFS-502:** User listing/search.
- [ ] **TFS-503:** Change roles/activate/deactivate accounts.
- [ ] **TFS-504:** Category CRUD.
- [ ] **TFS-505:** Event CRUD and validation.
- [ ] **TFS-506:** Publish/unpublish/cancel events.
- [ ] **TFS-507:** Assign organizers to events.
- [ ] **TFS-508:** Registration overview and management.
- [ ] **TFS-509:** Announcement CRUD and publishing.
- [ ] **TFS-510:** Log important admin actions.

### Phase 6 — Quality, Testing, and Launch
- [ ] **TFS-601:** Test sign-up/login/logout.
- [ ] **TFS-602:** Test all participant registration scenarios.
- [ ] **TFS-603:** Test capacity/deadline edge cases.
- [ ] **TFS-604:** Test organizer access restrictions.
- [ ] **TFS-605:** Test admin authorization.
- [ ] **TFS-606:** Test mobile, tablet, and desktop layouts.
- [ ] **TFS-607:** Check accessibility (labels, contrast, keyboard navigation).
- [ ] **TFS-608:** Review security checklist.
- [ ] **TFS-609:** Fix bugs and run regression testing.
- [ ] **TFS-610:** Deploy to hosting and configure production database.
- [ ] **TFS-611:** Prepare demo/admin accounts and handover guide.

---

## 11. Suggested Team Ownership

Adjust names based on the actual team. A person can own multiple areas in a small group, but every task should have exactly one accountable owner.

| Workstream | Owner role | Deliverables |
|---|---|---|
| Project coordination | Project lead | Scope, task board, weekly review, release checklist |
| UI/UX | UI designer / frontend lead | Wireframes, design system, responsive layouts |
| Public frontend | Frontend developer | Home, about, events, schedule, announcements |
| Authentication | Backend developer | Sign-up/login/logout, sessions, role checks |
| Event management | Backend developer | Event/category CRUD, organizer assignments |
| Registrations | Backend developer | Register/cancel, limits, duplicate protection |
| Database | Database owner | Schema, seed scripts, constraints, backups |
| QA | QA owner / all developers | Test plan, bug tickets, regression checklist |
| Deployment | Release owner | Hosting, environment config, deployment notes |

### Ownership rules
- Assign a named owner to each GitHub Issue.
- Each issue must include acceptance criteria before work starts.
- Keep tasks small enough to complete in 1–2 days when possible.
- A task is not complete until code is reviewed, tested, and merged.
- Document API/page behavior when it affects other workstreams.

---

## 12. Git and Collaboration Workflow

### Branch naming
- `main` — stable, deployable code
- `dev` — integration branch
- `feature/TFS-103-homepage`
- `fix/TFS-604-organizer-access`
- `docs/TFS-003-readme`

### Workflow
1. Pick an issue and assign yourself.
2. Pull latest `dev`.
3. Create a branch from `dev`.
4. Implement the task and test it locally.
5. Commit with the issue ID, e.g. `feat(TFS-303): add event registration`.
6. Open a Pull Request into `dev`.
7. Review at least one other teammate's code.
8. Fix feedback and merge.
9. Release from `main` after testing.

### Commit prefixes
- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation
- `style:` formatting/UI-only changes
- `refactor:` code restructuring without feature change
- `test:` tests
- `chore:` tooling/maintenance

---

## 13. Definition of Done

A task can be marked Done only when:
- [ ] Requirements and acceptance criteria are met.
- [ ] Code follows project conventions and is readable.
- [ ] Inputs are validated server-side.
- [ ] Protected actions have authorization checks.
- [ ] Errors and empty states are handled.
- [ ] Tested in relevant browsers and screen sizes.
- [ ] No secrets or debug output are committed.
- [ ] PR reviewed and merged.
- [ ] Documentation updated where needed.

---

## 14. MVP Acceptance Criteria

- [ ] Visitors can view published events without logging in.
- [ ] Participants can register, log in, and log out securely.
- [ ] A participant can register for a published event before its deadline.
- [ ] Duplicate registration is rejected.
- [ ] Event capacity is enforced if set.
- [ ] Participants can see their registrations.
- [ ] Organizers can only access events assigned to them.
- [ ] Admins can manage categories, events, users, organizers, registrations, and announcements.
- [ ] Role checks are enforced server-side.
- [ ] The website works at mobile and desktop widths.

---

## 15. Local Setup (XAMPP)

1. Install XAMPP with PHP and MySQL.
2. Start Apache and MySQL from XAMPP Control Panel.
3. Create the `college_techfest` database using phpMyAdmin.
4. Import `database/schema.sql`, then `database/seed.sql` (once those files are created from the SQL above).
5. Copy `config/config.example.php` to a local config file and set database credentials.
6. Configure Apache document root to point to the project's `public/` folder if possible.
7. Open the local site in a browser using your configured localhost URL.
8. Create the first admin account using the safe hash process described above.


## 16. `.gitignore` Starter

```gitignore
# Secrets and local configuration
config/config.local.php
.env
.env.*
!.env.example

# Dependencies
/vendor/

# Logs and temporary files
*.log
*.tmp

# User uploads: keep directory structure but not uploaded content
public/uploads/*
!public/uploads/.gitkeep

# OS/editor files
.DS_Store
Thumbs.db
.vscode/
.idea/
```

---

## 17. Recommended Future Enhancements

- Team-based event registrations
- QR code registration passes and check-in
- Email confirmation and reminder notifications
- Event attendance tracking
- Results, winners, certificates
- Sponsor management and sponsor display
- Gallery and event media
- Payment integration for paid events (if needed)
- Analytics and downloadable reports
- Audit log viewer for administrators

---

## 18. Documentation to Maintain

| Document | Owner | Update when |
|---|---|---|
| `README.md` | Project lead | Scope, setup, workflow, or features change |
| `docs/database-design.md` | Database owner | Schema or relationships change |
| `docs/wireframes.md` | UI/UX owner | Screen layout or navigation changes |
| `docs/testing-checklist.md` | QA owner | Test scenarios are added/changed |
| GitHub Issues/Projects | Every task owner | Status, assignee, blockers, and acceptance criteria change |


## 19. License

Add a license before publishing or reusing this project. For a student project, confirm with the college/team which license is appropriate.


## 20. Project Status

**Status:** Planning / MVP development  
**Current milestone:** Repository setup and database foundation  
**Next actions:** Create the repository, agree on branding and MVP scope, assign Phase 0 issues, create `database/schema.sql` and `database/seed.sql`, then begin UI/auth implementation.

