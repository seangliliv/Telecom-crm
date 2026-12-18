# Telecom CRM

A full-stack Customer Relationship Management (CRM) application designed to manage telecom customer operations, subscriptions, billing, support tickets, and network status.

## Overview

Telecom CRM provides a centralized platform for managing telecom business operations through role-based interfaces for Super Admins, Administrators, and Users.

The application consists of:
- **Frontend:** React.js application with Vite.
- **Backend:** Django REST Framework API.
- **Database:** MongoDB using PyMongo, with SQLite configured for Django's default database.

## Features

### Authentication & Authorization
- User login and logout.
- JWT-based authentication.
- Role-based interfaces for Super Admin, Admin, and User.
- Protected frontend routes.

### Customer Management
- Create, view, update, and delete customers.
- Manage customer information.
- View customer-related services and billing.

### Subscription & Plan Management
- Manage telecom service plans.
- Create and manage customer subscriptions.
- Track subscription information.

### Billing & Invoice Management
- Create and manage invoices.
- View billing information.
- Manage transactions and payment methods.
- Customer billing history.

### Support Management
- Create and manage support tickets.
- Update ticket information.
- Add ticket messages.
- Customer support center.

### Network Management
- Monitor network status.
- Manage network status records.

### Dashboard & Reporting
- Admin dashboard.
- Super Admin dashboard.
- User dashboard.
- Customer growth charts.
- Revenue analysis.
- Reports and analytics.

### System Administration
- User and role management.
- System settings.
- Audit logs.
- Database management interface.

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | React.js 19 |
| Build Tool | Vite 6 |
| Styling | Tailwind CSS |
| Routing | React Router DOM |
| State Management | Redux Toolkit |
| HTTP Client | Axios |
| Backend | Python / Django 5.1.5 |
| API Framework | Django REST Framework |
| Authentication | Simple JWT |
| Password Hashing | bcrypt |
| Database Access | PyMongo |
| Database | MongoDB / SQLite |
| Notifications | React Toastify |
| Icons | Lucide React |

## System Architecture

```text
                  +----------------------+
                  |       Users          |
                  | Super Admin / Admin  |
                  |       Customer       |
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  |    React Frontend    |
                  |       Vite           |
                  |                      |
                  |  React Router        |
                  |  Redux Toolkit       |
                  |  Axios               |
                  +----------+-----------+
                             |
                       HTTP / JSON
                             |
                             v
                  +----------------------+
                  |  Django REST API     |
                  |                      |
                  | Authentication       |
                  | Customer Management  |
                  | Subscription         |
                  | Invoice & Billing    |
                  | Support Tickets      |
                  | Network Management   |
                  | System Settings      |
                  +----------+-----------+
                             |
                  +----------+-----------+
                  |                      |
                  v                      v
          +---------------+      +---------------+
          |    MongoDB    |      |    SQLite     |
          | Application   |      | Django Default|
          | Collections   |      | Database      |
          +---------------+      +---------------+
```

## Project Structure

```text
Telecom-crm/
│
├── crm-backend/
│   └── crmapp/
│       ├── crmapp/
│       │   ├── settings.py
│       │   ├── urls.py
│       │   ├── asgi.py
│       │   └── wsgi.py
│       │
│       ├── authentication/
│       ├── users/
│       ├── customers/
│       ├── plans/
│       ├── subscriptions/
│       ├── invoices/
│       ├── transactions/
│       ├── payment_methods/
│       ├── support_tickets/
│       ├── network_status/
│       ├── system_settings/
│       ├── audit_logs/
│       ├── database/
│       ├── utils/
│       │
│       ├── manage.py
│       └── requirements.txt
│
├── frontend/
│   ├── public/
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── features/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   ├── superadmin/
│   │   │   └── user/
│   │   │
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── store.js
│   │
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
│
└── README.md
```

## Prerequisites

Before installing the project, make sure you have:

- Git
- Python 3.11+
- Node.js and npm
- MongoDB
- Code editor (VS Code recommended)

## Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/seangliliv/Telecom-crm.git

cd Telecom-crm
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd crm-backend/crmapp
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows:**

```powershell
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt

pip install bcrypt certifi
```

### 3. Configure Environment Variables

Configure the following backend environment variables:

```env
SECRET_KEY=your-django-secret-key

MongoClient=your-mongodb-connection-string
```

Do not commit real credentials or secrets to GitHub.

### 4. Database Setup

Run Django checks:

```bash
python manage.py check
```

Apply migrations:

```bash
python manage.py migrate
```

### 5. Run Backend Server

```bash
python manage.py runserver 0.0.0.0:8000
```

Backend URL:

```text
http://localhost:8000
```

### 6. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Review `vite.config.js` and configure the API proxy to point to your backend.

For local development:

```javascript
target: 'http://127.0.0.1:8000'
```

Start the frontend:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

## API Endpoints

Base URL:

```text
http://localhost:8000
```

| Module | Endpoint |
|---|---|
| Authentication | `/auth/login/` |
| Users | `/api/users/` |
| Customers | `/api/customers/` |
| Plans | `/api/plans/` |
| Subscriptions | `/api/sub/` |
| Invoices | `/api/invoices/` |
| Transactions | `/api/transactions/` |
| Payment Methods | `/api/payment-methods/` |
| Support Tickets | `/api/tickets/` |
| Network Status | `/api/network/status/` |
| System Settings | `/api/settings/` |
| Audit Logs | `/api/audit-logs/` |

For detailed endpoint methods, request payloads, and response formats, refer to the corresponding backend application's `urls.py` and `views.py`.

## Authentication

The backend uses JWT authentication through Django REST Framework Simple JWT.

Example login request:

```http
POST /auth/login/
Content-Type: application/json
```

Request body:

```json
{
  "email": "user@example.com",
  "password": "your-password"
}
```

Successful authentication returns access and refresh tokens.

Use the access token in protected API requests:

```http
Authorization: Bearer <access-token>
```

## Testing

### Backend

```bash
cd crm-backend/crmapp

python manage.py check

python manage.py test
```

### Frontend

```bash
cd frontend

npm run lint

npm run build
```

Preview production build:

```bash
npm run preview
```

## Security & Production Considerations

Before deploying to production:

- Set Django `DEBUG = False`.
- Configure `ALLOWED_HOSTS`.
- Store secrets in environment variables.
- Restrict CORS to trusted frontend domains.
- Use HTTPS.
- Review JWT expiration, refresh, and logout handling.
- Verify role-based authorization on backend endpoints.
- Never expose MongoDB credentials in frontend code.
- Remove database files, virtual environments, and Python cache files from Git.
- Configure database backups and monitoring.
- Avoid logging passwords, tokens, and sensitive customer information.



## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request.
