# student_project

Django Assignment: Student Management System

# Objective:

# Build a Student Management System using Django that includes authentication, CRUD operations, search functionality, server-side validation, and admin customization.
# 1. Project Setup
• Create a Django project named: student_project
• Create an app named: students
• Configure templates and static files properly

# 2. Student Model Requirements
# Create a Student model with the following fields:
• Full Name (CharField)
• Email (EmailField, unique=True)
• Phone (CharField)
• Course (CharField)
• Date of Admission (DateField)
• Created At (DateTimeField, auto_now_add=True)
• Implement __str__() method

# 3. Authentication System
• User Registration
• Login
• Logout
• Only logged-in users can add, edit, and delete students
• Use @login_required decorator

# 4. CRUD Operations
# Create Student:
• Form validation
• Success message after saving

# Read Students:
• Display students in table format
• Add search by name and course

# Update Student:
• Pre-filled form
• Success message after update

# Delete Student:
# • Confirmation page before deleting

# 5. Template Structure
# templates/
    base.html
    registration/login.html
    registration/register.html
    students/student_list.html
    students/student_form.html
    students/student_confirm_delete.html

    
# 6. URL Structure
/register/
/login/
/logout/
/students/
/students/add/
/students/edit/<id>/
/students/delete/<id>/

# 7. Extra Features (Choose Any Two)
• Pagination (5 students per page)
• Restrict deletion to superuser only
• Export students to CSV
• Dashboard with total student count

# 8. Validation Rules
• Email must be unique
• Phone must be 10 digits
• Name should not contain numbers
• Proper error messages in templates

# 9. Admin Customization
• Register Student model
• Add list_display
• Add search_fields
• Add list_filter

# 10. Submission Requirements
• GitHub repository
• README with setup instructions
• requirements.txt
• Project screenshots
