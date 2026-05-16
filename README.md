# OurTracker - Intern Hours Tracking System

A modern, efficient, and user-friendly system designed for tracking intern hours, managing absences, and providing supervisors with real-time oversight of their team.

## 🚀 Tech Stack

- **Frontend**: Vanilla HTML5, CSS3, and JavaScript.
- **Backend**: PHP 8.x (with PDO for secure database interactions).
- **Database**: MySQL.
- **Authentication**: Google OAuth 2.0 integration for seamless and secure login.
- **CI/CD**: GitHub Actions for automated deployment to InfinityFree hosting.

## ✨ Key Features

### For Interns
- **Dynamic Hour Logging**: Easily log daily hours through an interactive calendar interface.
- **Absence Management**: Submit absence requests with reasons and track their approval status.
- **Visual Progress**: View total logged hours and monthly summaries at a glance.
- **Colleague Visibility**: See fellow interns in the same office/organization.

### For Supervisors
- **Centralized Dashboard**: Overview of all interns within the office, including pending absence requests.
- **Detailed Log Inspection**: View full historical logs for any specific intern.
- **Absence Approval System**: Review, approve, or reject intern absence requests in real-time.
- **Office Management**: Filtered views based on office and organization hierarchy.

### System-Wide Features
- **Smart Holiday System**: Automatically highlights Philippine holidays (fixed and movable) on the calendar.
- **Responsive Design**: Optimized for both desktop and mobile viewing.
- **Role-Based Access Control**: Secure separation between Intern and Supervisor functionalities.

## 🛠️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Tedeyy/Our-Tracker.git
   ```
2. **Database Setup**:
   - Import the provided SQL schema into your MySQL database.
3. **Configuration**:
   - Create a `.env` file based on the environment variables needed (DB credentials, Google OAuth client ID/secret).
4. **Local Development**:
   - Use XAMPP or any PHP-capable server to host the project locally.

---
*Built with ❤️ for efficient internship management.*
