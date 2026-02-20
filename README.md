Task Management REST API
Project Overview
This is a simple Task Management REST API built using Laravel and Sanctum authentication.
Authenticated users can create, view, update, and delete their own tasks.


Tech Stack
Laravel
Laravel Sanctum
MySQL


Setup Instructions
Clone the repository
Run composer install
Copy .env.example to .env
Configure database credentials
Run php artisan migrate
Run php artisan serve


Authentication APIs
POST /api/register
POST /api/login
POST /api/logout


Task APIs (Authenticated)
POST /api/tasks
GET /api/tasks
GET /api/tasks/{id}
PUT /api/tasks/{id}
DELETE /api/tasks/{id}


Features
Sanctum token-based authentication
Form Request validation
API Resource formatting
Users can only access their own tasks
Proper HTTP status codes used