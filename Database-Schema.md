# Database Schema Documentation 📊

This document outlines the database structure of the Student Management System, including all models, their relationships, and key fields.

## Core Models

### Institute
The main entity representing the educational institution.

```python
class Institute:
    id: BigAutoField(primary_key=True)
    name: CharField(max_length=255)
    phone: CharField(max_length=255, optional=True)
    email: CharField(max_length=255, optional=True)
    address: CharField(max_length=255, optional=True)
    pan_no: CharField(max_length=255, optional=True)
    reg_no: CharField(max_length=255, optional=True)
    logo: ImageField(upload_to="image", optional=True)
    description: TextField(optional=True)
```

### Course
Represents academic courses offered by the institution.

```python
class Course:
    id: BigAutoField(primary_key=True)
    name: CharField(max_length=255)
    duration: IntegerField()
    duration_type: CharField(choices=["Year", "Semester"])
```

### Subject
Individual subjects within courses.

```python
class Subject:
    id: BigAutoField(primary_key=True)
    name: CharField(max_length=255)
    course: ForeignKey(Course)
    semester_or_year: IntegerField()
```

## User Models

### Student
Extended user model for students.

```python
class Student(AbstractUser):
    id: BigAutoField(primary_key=True)
    name: CharField(max_length=255)
    status: CharField(choices=["Active", "Leave", "Completed"])
    gender: CharField(choices=["Male", "Female", "Other"])
    birth_date: DateField()
    email: CharField(max_length=255)
    phone: CharField(max_length=255, unique=True)
    temporary_address: CharField(max_length=500)
    permanent_address: CharField(max_length=500)
    marital_status: CharField(choices=["Married", "Unmarried", "Divorced"])
    parent_name: CharField(max_length=255)
    parent_phone: CharField(max_length=255)
    citizenship_no: CharField(max_length=255)
    batches: ManyToManyField(Batch)
    image: ImageField(upload_to="student_image")
    course: ForeignKey(Course)
    current_semester: PositiveIntegerField(default=1)
    joining_date: DateField()
```

### Staff
Extended user model for staff members.

```python
class Staff(AbstractUser):
    id: BigAutoField(primary_key=True)
    name: CharField(max_length=255)
    phone: CharField(max_length=255, unique=True)
    designation: CharField(max_length=255)
    gender: CharField(choices=["Male", "Female", "Other"])
    birth_date: DateField()
    email: CharField(max_length=255)
    temporary_address: CharField(max_length=255)
    permanent_address: CharField(max_length=255)
    marital_status: CharField(choices=["Married", "Unmarried", "Divorced"])
    parent_name: CharField(max_length=255)
    parent_phone: CharField(max_length=255)
    citizenship_no: CharField(max_length=255)
    passport: CharField(max_length=255)
    image: ImageField(upload_to="staff_image")
    joining_date: DateField()
```

## Academic Management

### Batch
Groups of students in specific academic years.

```python
class Batch:
    id: BigAutoField(primary_key=True)
    name: CharField(max_length=255)
    year: IntegerField()
    course: ForeignKey(Course)
```

### Attendance
Records student attendance.

```python
class Attendance:
    id: BigAutoField(primary_key=True)
    date: DateField()
    subject: ForeignKey(Subject)
    batch: ForeignKey(Batch)
    staff: ForeignKey(Staff)
```

### AttendanceRecord
Individual attendance records for students.

```python
class AttendanceRecord:
    id: BigAutoField(primary_key=True)
    attendance: ForeignKey(Attendance)
    student: ForeignKey(Student)
    status: BooleanField()
```

## Leave Management

### Staff_leave
Staff leave requests and tracking.

```python
class Staff_leave:
    id: BigAutoField(primary_key=True)
    staff: ForeignKey(Staff)
    date: DateField()
    message: TextField()
    status: CharField(choices=["Pending", "Approved", "Rejected"])
```

### Student_Leave
Student leave requests and tracking.

```python
class Student_Leave:
    id: BigAutoField(primary_key=True)
    student: ForeignKey(Student)
    date: DateField()
    message: TextField()
    status: CharField(choices=["Pending", "Approved", "Rejected"])
```

## Feedback System

### StudentFeedback
Student feedback on courses and teaching.

```python
class StudentFeedback:
    id: BigAutoField(primary_key=True)
    student: ForeignKey(Student)
    subject: ForeignKey(Subject)
    feedback: TextField()
    rating: IntegerField()
    date: DateTimeField(auto_now_add=True)
```

### InstituteFeedback
General feedback about the institution.

```python
class InstituteFeedback:
    id: BigAutoField(primary_key=True)
    student: ForeignKey(Student)
    feedback: TextField()
    date: DateTimeField(auto_now_add=True)
```

## Notifications

### Notice
System-wide announcements and notices.

```python
class Notice:
    id: BigAutoField(primary_key=True)
    title: CharField(max_length=255)
    message: TextField()
    created_at: DateTimeField(auto_now_add=True)
    updated_at: DateTimeField(auto_now=True)
```

### FCMDevice
Firebase Cloud Messaging device tokens for push notifications.

```python
class FCMDevice:
    id: BigAutoField(primary_key=True)
    token: CharField(max_length=255)
```

## Relationships Overview

1. **Course - Subject**: One-to-Many
   - A course can have multiple subjects
   - Each subject belongs to one course

2. **Course - Student**: One-to-Many
   - A course can have multiple students
   - Each student belongs to one course

3. **Batch - Student**: Many-to-Many
   - Students can be in multiple batches
   - Batches can have multiple students

4. **Subject - Staff**: Many-to-Many
   - Staff can teach multiple subjects
   - Subjects can be taught by multiple staff

## Database Migrations

To apply database changes:
```bash
python manage.py makemigrations
python manage.py migrate
```

## Best Practices

1. Always create migrations before deploying changes
2. Use appropriate field types for data
3. Set proper constraints (unique, null, blank)
4. Use meaningful related_name in relationships
5. Keep model methods focused and documented

---

> **Note**: This schema represents the core structure. Additional models may be added as the system evolves. 