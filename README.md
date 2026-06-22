# Simple LMS - Advanced Features & Integration

Backend Learning Management System (LMS) berbasis Django Ninja yang dikembangkan untuk memenuhi tugas **Progress 4: Advanced Features & Integration** pada mata kuliah **Pemrograman Sisi Server**.

## Identitas Mahasiswa

| Keterangan | Data                               |
| ---------- | ---------------------------------- |
| Nama       | Iqbal Tegar Pratama                |
| NIM        | A11.2023.14969                     |
| Kelas      | Pemrograman Sisi Server (A11.4602) |

---

## Deskripsi Project

Simple LMS merupakan sistem pembelajaran online sederhana yang menyediakan fitur manajemen course, enrollment, progress tracking, authentication, authorization, caching, asynchronous task processing, serta monitoring layanan backend.

Fitur utama yang diimplementasikan:

* REST API menggunakan Django Ninja
* JWT Authentication
* Role-Based Access Control (RBAC)
* Redis Caching
* MongoDB Activity Logging
* Celery Background Tasks
* RabbitMQ Message Broker
* Flower Monitoring
* Rate Limiting
* Docker Compose Deployment

---

## Teknologi yang Digunakan

| Teknologi      | Fungsi                            |
| -------------- | --------------------------------- |
| Python 3.11    | Bahasa Pemrograman                |
| Django         | Backend Framework                 |
| Django Ninja   | REST API Framework                |
| PostgreSQL     | Relational Database               |
| Redis          | Caching dan Celery Result Backend |
| MongoDB        | Activity Logs dan Analytics       |
| RabbitMQ       | Message Broker                    |
| Celery         | Asynchronous Task Queue           |
| Flower         | Monitoring Celery                 |
| JWT            | Authentication                    |
| Swagger UI     | API Documentation                 |
| Docker Compose | Container Orchestration           |

---

## Arsitektur Sistem

```mermaid
flowchart LR

User --> Django

Django --> PostgreSQL
Django --> Redis
Django --> MongoDB
Django --> RabbitMQ

RabbitMQ --> CeleryWorker

CeleryWorker --> Redis
CeleryWorker --> MongoDB

CeleryBeat --> RabbitMQ

Flower --> CeleryWorker
```

---

## Docker Services

| Service       | Keterangan           |
| ------------- | -------------------- |
| web           | Django Application   |
| db            | PostgreSQL Database  |
| redis         | Redis Cache          |
| mongodb       | MongoDB Database     |
| rabbitmq      | Message Broker       |
| celery-worker | Celery Worker        |
| celery-beat   | Celery Scheduler     |
| flower        | Monitoring Dashboard |

---

## Fitur Utama

### Authentication

* Register User
* Login User
* JWT Access Token
* JWT Refresh Token
* User Profile

### Course Management

* Create Course
* Update Course
* Delete Course
* Course Listing
* Course Detail

### Enrollment

* Enroll Course
* My Courses
* Learning Progress

### Redis Caching

* Course List Cache
* Course Detail Cache
* Cache Invalidation

### MongoDB

* Activity Logs
* Learning Analytics
* Aggregation Reports

### Celery Tasks

* send_enrollment_email
* generate_certificate
* update_course_statistics
* export_course_report

### Monitoring

* RabbitMQ Management
* Flower Dashboard

### Security

* JWT Authentication
* RBAC Authorization
* Rate Limiting (60 Request/Minute)

---
