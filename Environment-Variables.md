# Environment Variables Configuration Guide 🔧

This guide explains all the environment variables used in the Student Management System and how to configure them properly.

## Overview

Environment variables are used to configure various aspects of the system without modifying the code. These variables are stored in a `.env` file in the root directory of the project.

## Creating the .env File

1. Copy the example file:
   ```bash
   cp .env.example .env
   ```

2. Edit the `.env` file with your preferred text editor.

## Required Environment Variables

### Django Settings
```env
DJANGO_DEBUG=False
DJANGO_SECRET_KEY=your-secret-key-here
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
```

### Database Configuration
```env
# SQLite is the default database
# For MySQL, use these settings:
DB_ENGINE=django.db.backends.mysql
DB_NAME=sms_db
DB_USER=sms_user
DB_PASSWORD=your-secure-password
DB_HOST=localhost
DB_PORT=3306
```

### Email Configuration
```env
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
DEFAULT_FROM_EMAIL=noreply@studentmanagementsystem.com
```

### SMS Configuration
```env
SMS_API_KEY=your-sms-api-key
SMS_SENDER_ID=SMSSYS
```

### Cache Configuration
```env
CACHE_LOCATION=unique-snowflake
```

### Development Settings
```env
DEVELOPMENT_MODE=True
DJANGO_LOG_LEVEL=DEBUG
```

## Optional Environment Variables

### Security Settings
```env
SECURE_SSL_REDIRECT=False
SESSION_COOKIE_SECURE=False
CSRF_COOKIE_SECURE=False
```

### Static and Media Files
```env
STATIC_URL=/static/
MEDIA_URL=/media/
```

## Environment Variables by Feature

### User Authentication
- `DJANGO_SECRET_KEY`: Used for cryptographic signing
- `PASSWORD_RESET_TIMEOUT`: Password reset link timeout (in seconds)

### Email Notifications
- `EMAIL_BACKEND`: Email backend configuration
- `DEFAULT_FROM_EMAIL`: Default sender email address

### File Storage
- `MEDIA_URL`: URL prefix for user-uploaded files
- `STATIC_URL`: URL prefix for static files

## Security Considerations

1. **Never commit your `.env` file to version control**
2. Use strong, unique passwords for all credentials
3. Regularly rotate sensitive credentials
4. Use different values for development and production
5. Restrict access to the `.env` file on production servers

## Troubleshooting

### Common Issues
- "ImproperlyConfigured" error: Check if all required variables are set
- Email sending fails: Verify SMTP credentials
- Database connection error: Check DB credentials and host
- SMS sending fails: Verify SMS API credentials

### Validation
Run this command to verify your environment:
```bash
python manage.py check --deploy
```

## Best Practices

1. Use meaningful variable names
2. Document any custom variables
3. Keep sensitive values secure
4. Use different configurations per environment
5. Regularly review and update credentials

## Additional Resources

- [Django Settings Documentation](https://docs.djangoproject.com/en/stable/ref/settings/)
- [Django Email Documentation](https://docs.djangoproject.com/en/stable/topics/email/)
- [Django Security Best Practices](https://docs.djangoproject.com/en/stable/topics/security/)

---

> **Note**: Replace all placeholder values with your actual credentials before running the application. 