# First Time Setup Guide 🎯

This guide will walk you through the initial setup of the Student Management System after installation.

## Prerequisites

Ensure you have:
- Completed the [Installation Guide](Installation-Guide)
- Configured your [Environment Variables](Environment-Variables)
- Access to the superuser account created during installation

## Initial Configuration Steps

### 1. Access Admin Panel 👨‍💼

1. Start the development server:
   ```bash
   python manage.py runserver
   ```

2. Visit `http://localhost:8000/admin`
3. Log in with your superuser credentials

### 2. Configure Academic Settings 🏫

1. **Add Academic Year**
   - Navigate to Academic Years
   - Click "Add Academic Year"
   - Set start and end dates
   - Mark as current if applicable

2. **Add Courses**
   - Navigate to Courses
   - Click "Add Course"
   - Fill in required details:
     - Course name
     - Course code
     - Duration
     - Description

3. **Add Subjects**
   - Navigate to Subjects
   - Click "Add Subject"
   - Associate with courses
   - Assign staff members

### 3. User Management 👥

1. **Add Staff Members**
   - Navigate to Staff
   - Click "Add Staff"
   - Fill in personal details
   - Assign subjects
   - Set permissions

2. **Add Students**
   - Navigate to Students
   - Click "Add Student"
   - Fill in personal details
   - Assign to course
   - Generate student ID

3. **Configure User Roles**
   - Review default permissions
   - Create custom groups if needed
   - Assign users to groups

### 4. System Settings ⚙️

1. **Email Configuration**
   - Test email settings
   - Configure email templates
   - Set up notification preferences

2. **Firebase Setup**
   - Verify Firebase connection
   - Configure authentication settings
   - Test push notifications

3. **Storage Configuration**
   - Set up media storage
   - Configure backup settings
   - Test file uploads

### 5. Initial Content Setup 📝

1. **Create Notice Board**
   - Add welcome message
   - Set up important announcements
   - Configure visibility settings

2. **Setup Attendance System**
   - Configure attendance periods
   - Set up attendance rules
   - Test attendance marking

3. **Configure Leave Management**
   - Set up leave types
   - Configure approval workflow
   - Test leave application process

## Verification Checklist ✅

- [ ] Superuser can access all features
- [ ] Staff members can log in
- [ ] Students can access their portal
- [ ] Email notifications are working
- [ ] File uploads are functioning
- [ ] Attendance system is operational
- [ ] Leave management is working
- [ ] Notice board is accessible

## Common First-Time Issues

### Login Issues
- Reset password if needed
- Clear browser cache
- Check user permissions

### Email Configuration
- Verify SMTP settings
- Test email templates
- Check spam settings

### File Upload Issues
- Check storage permissions
- Verify media directory setup
- Test different file types

## Next Steps

1. **Staff Training**
   - Schedule training sessions
   - Prepare user guides
   - Set up support system

2. **Student Onboarding**
   - Create welcome materials
   - Set up student orientations
   - Prepare help documentation

3. **System Monitoring**
   - Set up logging
   - Configure backups
   - Plan maintenance schedule

## Additional Resources

- [Admin Guide](Admin-Guide)
- [Staff Guide](Staff-Guide)
- [Student Guide](Student-Guide)
- [Troubleshooting Guide](Common-Issues)

## Support

If you encounter any issues during setup:
1. Check the [Common Issues](Common-Issues) page
2. Search existing [GitHub Issues](https://github.com/S4NKALP/Student-Management-System-In-Django/issues)
3. Create a new issue if needed

---

> **Note**: Keep your superuser credentials secure and create separate admin accounts for daily operations. 