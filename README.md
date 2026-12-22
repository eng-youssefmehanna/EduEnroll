# EduEnroll

A course platform for a group of schools. Admins manage schools, classes, students and course content. Students browse the catalog, enroll with one click and work through each course in order.

Built with **Laravel 12, Blade, MySQL and Bootstrap 5.3**.

<!-- Add your screenshots to docs/screenshots, then delete this line and the closing arrow below.
![Course catalog](docs/screenshots/catalog.png)
![Student dashboard](docs/screenshots/dashboard.png)
![Admin panel](docs/screenshots/admin.png)
-->

## The interesting part: the last seat

A course can have a limited number of seats. If one seat is left and two students click **Enroll** at the same moment, a simple "count, then insert" lets both of them in.

EduEnroll does the count and the insert inside one database transaction, and locks what it counts:

```php
DB::transaction(function () use ($student, $course) {
    $current = Enrollment::where('course_id', $course->id)
        ->lockForUpdate()
        ->count();

    if ($course->max_students !== null && $current >= $course->max_students) {
        throw new \Exception('This course is full.');
    }

    Enrollment::create([/* ... */]);
});
```

The second request waits for the first one to finish, then sees the updated count. A unique constraint on `(student_id, course_id)` covers the other case: the same student clicking twice.

The code is in [`EnrollmentService`](app/Services/EnrollmentService.php).

## Who can do what

| | Visitor | Student | Admin |
|---|:---:|:---:|:---:|
| Browse courses | ✓ | ✓ | ✓ |
| Enroll and open course content | | ✓ | ✓ |
| Manage schools, classes, students, courses and content | | | ✓ |
| See all enrollments | | | ✓ |

Course content can be a video link, a PDF link or text.

## How a request travels

```mermaid
flowchart LR
    R[Route] --> M[Middleware] --> F[Form Request] --> C[Controller] --> S[Service] --> E[Model] --> D[(MySQL)]
```

On the admin side, controllers stay thin: they take a validated request, call a service and return a response. Admin routes sit behind the `auth` and `isAdmin` middleware as a group, so no controller has to repeat the check.

## Data model

```mermaid
erDiagram
    SCHOOLS ||--o{ SCHOOL_CLASSES : has
    SCHOOL_CLASSES |o--o{ USERS : groups
    USERS ||--o{ ENROLLMENTS : makes
    COURSES ||--o{ ENROLLMENTS : receives
    COURSES ||--o{ COURSE_CONTENTS : contains

    SCHOOLS {
        uuid id PK
        string name UK
        text address
        string phone
    }
    SCHOOL_CLASSES {
        uuid id PK
        uuid school_id FK
        string name
        string grade_level
    }
    USERS {
        uuid id PK
        uuid class_id FK
        string name
        string email UK
        string password
        boolean is_admin
    }
    COURSES {
        uuid id PK
        string title
        text description
        string instructor_name
        int max_students
    }
    COURSE_CONTENTS {
        uuid id PK
        uuid course_id FK
        string title
        enum type
        text content_url_or_text
        int order
    }
    ENROLLMENTS {
        uuid id PK
        uuid student_id FK
        uuid course_id FK
        timestamp enrolled_at
    }
```

## Why I built it this way

- **UUIDs instead of 1, 2, 3.** Sequential IDs in a URL reveal how many records exist and make them easy to guess.
- **Rules live in the database too.** Class names are unique per school, content titles are unique per course, and a student can't enroll twice, even if a bug gets past the application code.
- **Every foreign key says what happens on delete.** Deleting a school removes its classes but keeps the students, who simply have no class. Deleting a course removes its content and enrollments.
- **One `users` table.** Students and the admin log in the same way, so an `is_admin` flag is simpler than keeping a second table in sync.

## Run it locally

You need PHP 8.4.1+, Composer, Node.js and MySQL 8.

```bash
git clone https://github.com/eng-youssefmehanna/EduEnroll.git
cd EduEnroll
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
```

Create an empty MySQL database called `edu_enroll`, then set these values in `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=edu_enroll
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

ADMIN_NAME="Admin"
ADMIN_EMAIL="admin@example.com"
ADMIN_PASSWORD="choose-a-strong-password"
```

```bash
php artisan migrate --seed
php artisan serve
```

Open http://localhost:8000. Log in with the admin details from `.env`, or register as a student.

## What I'd improve next

- **Lock the course row instead of the enrollment rows.** On a course with no enrollments yet, two simultaneous requests can deadlock. The limit still holds, but one student gets an error. The course row always exists, so it is the better thing to lock.
- **Test the enrollment flow**, starting with the "course is full" case.
- **Friendlier validation** when an admin reuses a class name or content title. The database already rejects it, but the form should explain why.
- **Controlled registration.** Anyone can sign up today, and an admin assigns the class afterwards. A real school would use invite codes.

---

Built by [Youssef Mehanna](https://github.com/eng-youssefmehanna)
