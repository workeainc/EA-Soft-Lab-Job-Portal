# 🚀 EA Soft Lab Job Portal

<div align="center">

![EA Soft Lab](https://img.shields.io/badge/EA%20Soft%20Lab-Professional%20Software%20Development-blue?style=for-the-badge&logo=code&logoColor=white)

**A sister concern of EA Inc.**

*Professional Software Development & Consulting*

[![Website](https://img.shields.io/badge/Website-easoftlab.com-blue.svg)](https://www.easoftlab.com/)
[![GitHub](https://img.shields.io/badge/GitHub-workeainc-grey.svg)](https://github.com/workeainc)
[![Email](https://img.shields.io/badge/Email-contact@easoftlab.com-red.svg)](mailto:contact@easoftlab.com)

</div>

---

## 📋 **Project Overview**

**EA Soft Lab Job Portal** is a comprehensive, enterprise-grade job management system built with Django. This platform seamlessly connects talented professionals with innovative companies, providing a robust solution for job posting, application management, and talent acquisition.

### 🎯 **Key Features**

- **🔐 Dual Role System**: Separate interfaces for Employers and Job Seekers
- **🔍 Advanced Search**: Location and position-based job search functionality
- **📱 Responsive Design**: Mobile-first approach with Bootstrap 4
- **🛡️ Security**: Role-based access control and CSRF protection
- **📊 Analytics**: Application tracking and job management dashboard
- **⚡ Performance**: Optimized database queries and caching
- **🌐 Scalable**: Ready for production deployment on Heroku

---

## 🏗️ **Architecture**

### **Technology Stack**

| **Category** | **Technology** | **Version** |
|--------------|----------------|-------------|
| **Backend** | Django | 2.1.7 |
| **Database** | SQLite (Dev) / PostgreSQL (Prod) | - |
| **Frontend** | Bootstrap 4, jQuery | Latest |
| **Deployment** | Heroku, Gunicorn | - |
| **Static Files** | WhiteNoise | 4.1.2 |

### **System Architecture**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Django        │    │   Database      │
│   (Bootstrap)   │◄──►│   Backend       │◄──►│   (SQLite/      │
│   jQuery        │    │   (MVC)         │    │    PostgreSQL)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │
         ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│   Static Files  │    │   Media Files   │
│   (CSS/JS/IMG)  │    │   (Uploads)     │
└─────────────────┘    └─────────────────┘
```

---

## 🚀 **Quick Start**

### **Prerequisites**

- Python 3.7+
- pip (Python package manager)
- Git

### **Installation**

1. **Clone the repository**
   ```bash
   git clone https://github.com/workeainc/ea-soft-lab-job-portal.git
   cd ea-soft-lab-job-portal
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create superuser**
   ```bash
   python manage.py createsuperuser
   ```

6. **Start development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Open your browser and navigate to `http://127.0.0.1:8000`
   - Admin panel: `http://127.0.0.1:8000/admin`

---

## 👥 **User Roles & Features**

### **🔍 For Job Seekers (Employees)**

| **Feature** | **Description** |
|-------------|-----------------|
| **Registration** | Create account with personal details and preferences |
| **Job Search** | Advanced search by position, location, and category |
| **Job Browsing** | Browse all available jobs with pagination |
| **Job Application** | Apply to jobs with duplicate prevention |
| **Profile Management** | Edit personal information and preferences |
| **Application Tracking** | View application history and status |

### **🏢 For Employers**

| **Feature** | **Description** |
|-------------|-----------------|
| **Company Registration** | Create company account with business details |
| **Job Posting** | Create and publish detailed job listings |
| **Dashboard** | Comprehensive job management interface |
| **Applicant Management** | View and manage job applications |
| **Job Analytics** | Track application counts and job performance |
| **Job Status Control** | Mark jobs as filled or active |

---

## 📁 **Project Structure**

```
ea-soft-lab-job-portal/
├── 📁 accounts/                 # User authentication & management
│   ├── models.py               # Custom User model
│   ├── views.py                # Authentication views
│   ├── forms.py                # Registration & login forms
│   └── urls.py                 # Authentication URLs
├── 📁 jobsapp/                  # Core job management
│   ├── models.py               # Job & Applicant models
│   ├── views/                   # Organized view modules
│   │   ├── home.py             # Homepage & search
│   │   ├── employer.py         # Employer features
│   │   └── employee.py         # Employee features
│   ├── forms.py                # Job creation & application forms
│   ├── decorators.py           # Role-based access control
│   └── templatetags/           # Custom template tags
├── 📁 templates/                # HTML templates
│   ├── base.html               # Base template
│   ├── home.html               # Landing page
│   ├── accounts/               # Authentication templates
│   └── jobs/                   # Job-related templates
├── 📁 static/                   # Static assets
│   ├── css/                    # Custom stylesheets
│   ├── js/                     # JavaScript files
│   ├── img/                    # Images & icons
│   └── vendor/                 # Third-party libraries
├── 📁 jobs/                     # Django project settings
│   ├── settings.py             # Main configuration
│   ├── urls.py                 # Root URL configuration
│   └── wsgi.py                 # WSGI configuration
├── requirements.txt             # Python dependencies
├── Procfile                    # Heroku deployment config
└── manage.py                    # Django management script
```

---

## 🔧 **Configuration**

### **Environment Variables**

Create a `.env` file in the project root:

```env
SECRET_KEY=your-secret-key-here
DEBUG=True
DATABASE_URL=sqlite:///db.sqlite3
ALLOWED_HOSTS=localhost,127.0.0.1,your-domain.com
```

### **Database Configuration**

**Development (SQLite)**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```

**Production (PostgreSQL)**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'your_db_name',
        'USER': 'your_db_user',
        'PASSWORD': 'your_db_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

---

## 🚀 **Deployment**

### **Heroku Deployment**

1. **Install Heroku CLI**
   ```bash
   # Download from https://devcenter.heroku.com/articles/heroku-cli
   ```

2. **Login to Heroku**
   ```bash
   heroku login
   ```

3. **Create Heroku app**
   ```bash
   heroku create your-app-name
   ```

4. **Set environment variables**
   ```bash
   heroku config:set SECRET_KEY=your-secret-key
   heroku config:set DEBUG=False
   ```

5. **Deploy**
   ```bash
   git push heroku main
   heroku run python manage.py migrate
   heroku run python manage.py createsuperuser
   ```

### **Production Checklist**

- [ ] Set `DEBUG = False`
- [ ] Configure production database
- [ ] Set secure `SECRET_KEY`
- [ ] Configure `ALLOWED_HOSTS`
- [ ] Set up static file serving
- [ ] Configure email settings
- [ ] Set up SSL certificate
- [ ] Configure logging
- [ ] Set up monitoring

---

## 🧪 **Testing**

### **Run Tests**
```bash
python manage.py test
```

### **Test Coverage**
```bash
pip install coverage
coverage run --source='.' manage.py test
coverage report
coverage html
```

---

## 📊 **API Documentation**

### **Authentication Endpoints**

| **Endpoint** | **Method** | **Description** |
|--------------|------------|-----------------|
| `/accounts/employee/register` | POST | Employee registration |
| `/accounts/employer/register` | POST | Employer registration |
| `/accounts/login` | POST | User login |
| `/accounts/logout` | GET | User logout |

### **Job Management Endpoints**

| **Endpoint** | **Method** | **Description** |
|--------------|------------|-----------------|
| `/` | GET | Homepage with featured jobs |
| `/jobs` | GET | All jobs listing |
| `/jobs/<id>` | GET | Job details |
| `/search` | GET | Job search |
| `/employer/jobs/create` | POST | Create new job |
| `/apply-job/<job_id>` | POST | Apply for job |

---

## 🔒 **Security Features**

- **🔐 Custom Authentication**: Email-based login system
- **🛡️ Role-Based Access**: Separate permissions for employees and employers
- **🔒 CSRF Protection**: Cross-site request forgery prevention
- **🔐 Password Security**: Secure password hashing
- **🛡️ SQL Injection Protection**: Django ORM protection
- **🔒 XSS Protection**: Template auto-escaping
- **🛡️ Session Security**: Secure session management

---

## 📈 **Performance Optimization**

- **⚡ Database Optimization**: Efficient queries and indexing
- **📱 Responsive Design**: Mobile-first approach
- **🖼️ Image Optimization**: Compressed static assets
- **📦 Static File Compression**: WhiteNoise compression
- **🔄 Caching**: Template and database caching
- **📊 Pagination**: Efficient data loading

---

## 🤝 **Contributing**

We welcome contributions from the community! Please follow these guidelines:

### **Development Setup**

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Run tests: `python manage.py test`
5. Commit changes: `git commit -m 'Add amazing feature'`
6. Push to branch: `git push origin feature/amazing-feature`
7. Open a Pull Request

### **Code Standards**

- Follow PEP 8 Python style guide
- Write comprehensive docstrings
- Add tests for new features
- Update documentation as needed
- Use meaningful commit messages

---

## 📞 **Support & Contact**

<div align="center">

| **Channel** | **Link** | **Response Time** |
|-------------|----------|-------------------|
| **🌐 Website** | [www.easoftlab.com](https://www.easoftlab.com/) | 24 hours |
| **📧 Email** | [contact@easoftlab.com](mailto:contact@easoftlab.com) | 24 hours |
| **💬 Telegram** | [@emranulhsn](https://t.me/emranulhsn) | 2-4 hours |
| **📱 WhatsApp** | [+8801973772272](https://wa.me/8801973772272) | 2-4 hours |
| **🐛 Issues** | [GitHub Issues](https://github.com/workeainc/ea-soft-lab-job-portal/issues) | 48 hours |

</div>

---

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 **Acknowledgments**

- **Django Community** for the excellent framework
- **Bootstrap Team** for the responsive CSS framework
- **Font Awesome** for the beautiful icons
- **EA Inc.** for continuous support and guidance

---

<div align="center">

**Made with ❤️ by [EA Soft Lab](https://www.easoftlab.com/)**

*A sister concern of EA Inc.*

[![Website](https://img.shields.io/badge/Website-easoftlab.com-blue.svg)](https://www.easoftlab.com/)
[![GitHub](https://img.shields.io/badge/GitHub-workeainc-grey.svg)](https://github.com/workeainc)
[![Email](https://img.shields.io/badge/Email-contact@easoftlab.com-red.svg)](mailto:contact@easoftlab.com)

</div>
