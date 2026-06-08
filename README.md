# Smart Parking System

An IoT-based Smart Parking System that monitors and manages real-time parking slot availability using hardware sensors, a backend API, and mobile and web applications.

## Features

- Real-time parking slot detection using IR obstacle sensors
- Live parking availability updates
- User authentication (Login & Registration)
- Mobile application with:
  - Home Dashboard
  - Live Parking Map
  - History & Reports
  - Profile Management
- Admin panel for notification management
- Continuous live tracking mode
- Real-time communication between hardware and applications

## Tech Stack

### Hardware
- Arduino
- ESP32
- IR Obstacle Sensors

### Software
- Flutter (Mobile App)
- React.js (Web Dashboard)
- Node.js (Backend API)
- MySQL (Database)

## Project Architecture

1. IR sensors detect vehicle occupancy.
2. Arduino/ESP32 collect sensor data.
3. Data is sent to the Node.js backend through APIs.
4. MySQL stores parking and user information.
5. Flutter and React applications display live parking availability.
6. Admin users can manage notifications and monitor the system.

## Highlights

- Developed a working IoT prototype with real hardware integration.
- Built complete frontend, backend, and database systems.
- Implemented real-time parking monitoring and tracking.
- Designed separate user and admin functionalities.
- Demonstrates end-to-end IoT and full-stack development.

## Future Enhancements

- Parking slot reservation system
- QR-based vehicle entry and exit
- Cloud deployment
- Push notifications
- Payment gateway integration
