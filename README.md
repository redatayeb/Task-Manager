# 🚀 Task Management System

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-20-red.svg)](https://angular.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> A modern, full-stack task management application built with Spring Boot and Angular 20


## 📋 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Screenshots](#screenshots)
- [What I Learned](#what-i-learned)

## ✨ Features

- ✅ **Full CRUD Operations** - Create, read, update, and delete tasks
- 🔍 **Advanced Filtering** - Filter by status, priority, and search by keywords
- 📊 **Statistics Dashboard** - Real-time task statistics and analytics
- ⏰ **Timeline Visualization** - Track task lifecycle with visual timeline
- 📱 **Responsive Design** - Mobile-first approach with Bootstrap 5
- 🎨 **Modern UI/UX** - Intuitive interface with smooth animations
- ⚡ **Real-time Updates** - Signal-based reactive state management
- 🚨 **Smart Notifications** - Overdue task detection and alerts

## 🛠️ Tech Stack

### Backend
- **Framework:** Spring Boot 3.x
- **Language:** Java 17
- **Database:** MySQL 8.x
- **ORM:** Spring Data JPA / Hibernate
- **Build Tool:** Maven
- **Architecture:** RESTful API, Service Layer Pattern

### Frontend
- **Framework:** Angular 20
- **Language:** TypeScript 5.x
- **State Management:** Angular Signals
- **UI Framework:** Bootstrap 5
- **Icons:** Font Awesome 6
- **HTTP Client:** Angular HttpClient with RxJS

### Development Tools
- Git & GitHub
- IntelliJ IDEA / VS Code
- Postman (API Testing)
- MySQL Workbench

## 🏗️ Architecture
```
┌─────────────────┐      HTTP/REST      ┌──────────────────┐
│                 │ ←─────────────────→ │                  │
│  Angular 20     │                     │  Spring Boot     │
│  Frontend       │                     │  Backend         │
│  (Port 4200)    │                     │  (Port 8080)     │
│                 │                     │                  │
└─────────────────┘                     └──────────────────┘
                                               ↕
                                        ┌──────────────────┐
                                        │                  │
                                        │  MySQL Database  │
                                        │                  │
                                        └──────────────────┘
```

## 🚀 Getting Started

### Prerequisites
- JDK 17+
- Node.js 18+
- MySQL 8.x
- Maven 3.x

### Backend Setup
```bash
# Clone repository
git clone https://github.com/your-username/task-manager.git
cd task-manager/backend

# Configure database
# Edit src/main/resources/application.properties

# Run application
./mvnw spring-boot:run
```

### Frontend Setup
```bash
cd frontend
npm install
ng serve
```

Visit `http://localhost:4200`

## 📚 API Documentation

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/{id}` | Get task by ID |
| POST | `/api/tasks` | Create new task |
| PUT | `/api/tasks/{id}` | Update task |
| DELETE | `/api/tasks/{id}` | Delete task |
| GET | `/api/tasks/status/{status}` | Get tasks by status |
| GET | `/api/tasks/search?keyword=` | Search tasks |

## 📸 Screenshots

[Add screenshots of your application]

## 📖 What I Learned

- Implementing RESTful API design principles
- Angular 20's signal-based reactive programming
- Spring Boot dependency injection and service layers
- Database schema design and JPA relationships
- Responsive web design with Bootstrap
- Error handling and user feedback patterns
- Git workflow and version control

## 👨‍💻 Author

**Your Name**
- LinkedIn: https://www.linkedin.com/in/reda-tayeb-a571b2294/
- Email: tayebreda62@gmailcom# 


## 🙏 Acknowledgments

- Spring Boot Documentation
- Angular Documentation
- Bootstrap Team

---

⭐ **Star this repository if you found it helpful!**
