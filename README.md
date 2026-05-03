# Laravel Task Manager

A robust, simple-to-use Task Manager application built with Laravel 11. It features user authentication provided by Laravel Breeze (Blade stack), SQLite for zero-configuration database management, and a clean interface styled with Tailwind CSS.

## Features
- **User Authentication:** Registration, Login, and secure session management via Laravel Breeze.
- **Task Management:** Create, Read, Update, and Delete (CRUD) operations for tasks.
- **Strict Authorization:** Users can only view, edit, or delete their own tasks. Unauthorized access is blocked with a `403 Forbidden` response.
- **Task Statuses:** Tasks can be marked as `pending` or `done`.
- **Responsive UI:** Built using standard Breeze Blade components and Tailwind CSS.

## Prerequisites
- PHP >= 8.2
- Composer
- Node.js and NPM
- SQLite (usually bundled with PHP)

## Setup Instructions

Follow these step-by-step instructions to get the project running on your local machine:

**1. Clone the repository**
```bash
git clone <your-repository-url>
cd "Laravel Task Manager"
```

**2. Install PHP dependencies**
```bash
composer install
```

**3. Install Node.js dependencies**
```bash
npm install
```

**4. Set up Environment Variables**
Copy the `.env.example` file to create your `.env` file:
```bash
cp .env.example .env
```
*(On Windows Command Prompt, use `copy .env.example .env`)*

**5. Generate the Application Key**
```bash
php artisan key:generate
```

**6. Database Setup**
The project uses SQLite by default. Run the database migrations to create the database file and necessary tables:
```bash
php artisan migrate
```
*(If prompted to create the database file, type `yes`)*

**7. Compile Frontend Assets**
In a new terminal window, compile the assets using Vite:
```bash
npm run dev
```

**8. Start the Local Development Server**
In another terminal window, serve the application:
```bash
php artisan serve
```

You can now access the application in your browser at [http://localhost:8000](http://localhost:8000).

## Application Flow
1. Navigate to the application URL.
2. Click **Register** to create a new account, or **Log in** if you already have one.
3. Upon authentication, you will be redirected to the secure `/tasks` dashboard.
4. You can now start creating, updating, and managing your tasks.
