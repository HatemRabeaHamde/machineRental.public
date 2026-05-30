# Machine Renter Backend

Machine Renter Backend is a Laravel API for a heavy-machine rental platform. It provides authentication, machine management, public marketplace endpoints, booking workflows, category management, role-based access control, email verification, OTP login, and admin reporting APIs.

This repository contains the backend service only. It is designed to be consumed by the React frontend application.

## Key Features

- User registration and login.
- Laravel Sanctum authentication.
- OTP login support.
- Email verification and resend verification flow.
- Role-based access for admin, company, and renter users.
- Public machine listing and machine details endpoints.
- Company machine CRUD workflows.
- Booking CRUD and booking status management.
- Category and sub-category management.
- Admin statistics and user management.
- API resources for consistent response transformation.
- Form requests for validation.

## Tech Stack

- PHP 8.2+
- Laravel 12
- Laravel Sanctum
- Eloquent ORM
- Laravel Mail
- Laravel Queue
- PHPUnit
- Laravel Pint

## Project Structure

```text
app/
├── Console/Commands/          # Operational and diagnostic commands
├── Helpers/                   # Shared helper functions
├── Http/
│   ├── Controllers/           # API controllers
│   ├── Middleware/            # Auth, role, and verification middleware
│   ├── Requests/              # Form request validation
│   └── Resources/             # API response transformers
├── Mail/                      # Mailable classes
├── Models/                    # Eloquent models
├── Notifications/             # Notification classes
├── Providers/                 # Service providers
├── Services/                  # Business logic services
└── Traits/                    # Reusable response and integration helpers
```

## API Data Flow

```text
routes/api.php
  -> Controller
  -> Form Request validation
  -> Service
  -> Model / database
  -> API Resource
  -> JSON response
```

Controllers should stay thin. Validation belongs in Form Requests, business rules belong in Services, and response shape belongs in API Resources.

## Main API Areas

```text
POST   /register
POST   /login
POST   /otp/send
POST   /otp/login
GET    /machines/public
GET    /machines/public/{machine}
GET    /categories
GET    /sub-categories
GET    /profile
POST   /profile/update
POST   /change-password
apiResource /bookings
apiResource /categories
apiResource /admins
```

Protected endpoints use Sanctum authentication and role middleware where required.

## Environment Variables

Create a local `.env` from `.env.example` and fill values per environment. Never commit real secrets.

```env
APP_NAME="Machine Renter"
APP_ENV=local
APP_KEY=base64:generated_key
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=your_database_user
DB_PASSWORD=your_database_password

MAIL_MAILER=smtp
MAIL_HOST=your_mail_host
MAIL_PORT=587
MAIL_USERNAME=your_mail_username
MAIL_PASSWORD=your_mail_password
MAIL_ENCRYPTION=tls

QUEUE_CONNECTION=database
SESSION_DRIVER=database
```

Use separate `.env` files or deployment-level environment settings for development, staging, and production.

## Installation

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
```

## Development

Run the Laravel API server:

```bash
php artisan serve
```

Run the queue worker when testing queued mail or background work:

```bash
php artisan queue:listen
```

The project also includes a combined development script:

```bash
composer run dev
```

## Tests

```bash
composer test
```

or:

```bash
php artisan test
```

## Code Style

```bash
./vendor/bin/pint
```

## Example: Thin Controller Pattern

Controllers should coordinate the request and response only. Business logic belongs in services.

```php
public function store(BookingStoreRequest $request): JsonResponse
{
    $booking = $this->bookingService->create(
        $request->user(),
        $request->validated()
    );

    return response()->json([
        'success' => true,
        'data' => new BookingResource($booking),
    ], 201);
}
```

## Example: Form Request Validation

Validation is kept outside controllers so the API fails fast and returns predictable errors.

```php
public function rules(): array
{
    return [
        'machine_id' => ['required', 'exists:machines,id'],
        'start_date' => ['required', 'date'],
        'end_date' => ['required', 'date', 'after_or_equal:start_date'],
    ];
}
```

## Example: Resource Transformation

Resources keep the response contract stable even if database structure changes later.

```php
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'title' => $this->title,
        'daily_rate' => $this->daily_rate,
        'availability_status' => $this->availability_status,
    ];
}
```

## Dependency Injection & Routing

- Laravel's service container is used to inject dependencies into controllers and services.
- API routes are registered in `routes/api.php`.
- Protected routes use `auth:sanctum`.
- Role-sensitive routes use the role middleware.
- Public read endpoints are separated from authenticated management endpoints.

## Security Notes

- Do not commit real `.env` files.
- Do not publish database dumps or private infrastructure files.
- Store secrets in the deployment environment, not in code.
- Use Sanctum tokens or secure httpOnly cookie-based auth depending on the deployment model.
- Keep authorization checks on the backend even when the frontend hides actions.
- Restrict admin and company routes with middleware.
- Rotate compromised mail, database, or third-party credentials immediately.
- Disable debug mode in production.

## Performance Notes

- Use eager loading for relation-heavy listing endpoints.
- Keep expensive work such as emails and notifications in queues.
- Paginate public marketplace and dashboard listing APIs.
- Cache stable lookup data such as categories where appropriate.
- Use API Resources to avoid over-returning model data.

## Deployment Checklist

- `APP_ENV=production`
- `APP_DEBUG=false`
- Valid `APP_KEY`
- Production database credentials configured outside the repository
- Queue worker configured
- Scheduler configured if scheduled jobs are added
- Storage link configured when serving uploaded files
- HTTPS enforced at the web server or proxy layer

## Public Repository Safety

This README uses placeholder values and sanitized code snippets. Keep real API domains, credentials, tokens, SMTP settings, database backups, private keys, and production infrastructure details out of public repositories.
