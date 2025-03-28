# Installation Guide 🚀

This guide provides step-by-step instructions for installing the Student Management System on different operating systems.

## Prerequisites

Before installing SMS, ensure you have the following:

- Python 3.11 or higher
- Git
- MySQL 8.0
- A text editor (VS Code recommended)
- Web browser (Chrome/Firefox recommended)

## Installation Steps

### Linux Installation 🐧

1. **Clone the Repository**
   ```bash
   git clone https://github.com/S4NKALP/Student-Management-System-In-Django.git
   cd Student-Management-System-In-Django
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**
   ```bash
   cp .env.example .env
   # Edit .env file with your configurations
   ```

5. **Initialize Database**
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

6. **Run Development Server**
   ```bash
   python manage.py runserver
   ```

### Windows Installation 🪟

1. **Clone the Repository**
   ```powershell
   git clone https://github.com/S4NKALP/Student-Management-System-In-Django.git
   cd Student-Management-System-In-Django
   ```

2. **Create Virtual Environment**
   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```powershell
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**
   ```powershell
   copy .env.example .env
   # Edit .env file with your configurations
   ```

5. **Initialize Database**
   ```powershell
   python manage.py migrate
   python manage.py createsuperuser
   ```

6. **Run Development Server**
   ```powershell
   python manage.py runserver
   ```

### Docker Installation 🐳

1. **Build and Run with Docker Compose**
   ```bash
   docker-compose up --build
   ```

2. **Create Superuser in Docker**
   ```bash
   docker-compose exec web python manage.py createsuperuser
   ```

## Post-Installation Steps

1. Access the admin interface at `http://localhost:8000/admin`
2. Log in with your superuser credentials
3. Start adding initial data (courses, staff, etc.)

## Common Installation Issues

### MySQL Issues
- Ensure MySQL service is running
- Check MySQL credentials in .env file
- Verify MySQL user has proper permissions

### Virtual Environment Issues
- Make sure Python is in system PATH
- Use correct activation command for your shell
- Check Python version compatibility

### Dependencies Issues
- Update pip: `python -m pip install --upgrade pip`
- Install wheel package: `pip install wheel`
- Check system requirements for specific packages

## Next Steps

- Read the [Configuration Guide](Configuration-Guide) for detailed setup
- Check [First Time Setup](First-Time-Setup) for initial system configuration
- Review [Common Issues](Common-Issues) if you encounter problems

---

> **Need Help?** Create an issue on our [GitHub repository](https://github.com/S4NKALP/Student-Management-System-In-Django/issues) if you encounter any installation problems. 