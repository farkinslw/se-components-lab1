# ER-модель: платформа онлайн-курсів

## Декларативна модель та діаграма (Mermaid)

```mermaid
erDiagram
    User ||--o| StudentProfile : has_student_profile
    User ||--o| InstructorProfile : has_instructor_profile
    InstructorProfile ||--o{ Course : teaches
    Course ||--|{ Module : contains
    Module ||--|{ Lesson : contains
    StudentProfile ||--o{ Enrollment : enrolls
    Course ||--o{ Enrollment : has
    StudentProfile ||--o{ Review : writes
    Course ||--o{ Review : receives

    User {
        string id
        string full_name
        string email
        date created_at
    }

    StudentProfile {
        string id
        string user_id
        date joined_at
    }

    InstructorProfile {
        string id
        string user_id
        string bio
    }

    Course {
        string id
        string instructor_id
        string title
        string level
    }

    Module {
        string id
        string course_id
        string title
        int sort_order
    }

    Lesson {
        string id
        string module_id
        string title
        int duration_minutes
    }

    Enrollment {
        string id
        string student_id
        string course_id
        date enrolled_at
        string status
        int progress_percent
    }

    Review {
        string id
        string student_id
        string course_id
        int rating
        string comment
        date created_at
    }
