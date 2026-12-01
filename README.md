Hospital Management API

A backend API for hospital management built with Django, Django REST Framework, and PostgreSQL.

Features

User registration and login with token authentication
Role-based users: Admin, Doctor, Patient
Doctor profile management
Patient profile management
Appointment booking
Appointment status update (pending, approved, cancelled, completed)
Django admin panel

Tech Stack

Python
Django
Django REST Framework
PostgreSQL
Token Authentication

Project Structure

accounts : User auth and roles
doctors : Doctor profiles and APIs
patients : Patient profiles and APIs
appointments : Appointment booking APIs
config : Project settings

API Endpoints

Auth
POST /api/auth/register/
POST /api/auth/login/

Doctors
GET /api/doctors/
POST /api/doctors/
GET /api/doctors//

Patients
GET /api/patients/
POST /api/patients/
GET /api/patients//

Appointments
GET /api/appointments/
POST /api/appointments/
GET /api/appointments//
PATCH /api/appointments//status/

Setup Instructions

1.Clone repository
git clone [github.com/maunta91/hospital-management-api.git](https://github.com/maunta91/hospital-management-api.git)
cd hospital-management-api

2. Create virtual environment
python -m venv venv

venv\Scripts\activate

3. Install dependencies
pip install django djangorestframework psycopg2-binary python-decouple

4. Create .env file in project root
SECRET_KEY=your-secret-key

DB_NAME=hospital_db

DB_USER=postgres

DB_PASSWORD=your_password

DB_HOST=localhost

DB_PORT=5434

5.Run migrations
python manage.py migrate

6.Create superuser
python manage.py createsuperuser

7. Run server
python manage.py runserver

API base: [127.0.0.1/api](http://127.0.0.1:8000/api/)
Admin: [127.0.0.1/admin](http://127.0.0.1:8000/admin/)

Example Auth Flow
Register:
POST /api/auth/register/{

"username": "patient1",

"email": "patient1@test.com",

"password": "test12345",

"role": "patient",

"phone": "9800000000"

}Login:POST /api/auth/login/{

"username": "patient1",

"password": "test12345"

}Use token header:Authorization: Token your_token_here