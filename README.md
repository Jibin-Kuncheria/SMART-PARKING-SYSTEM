# Smart Parking System

**Java Desktop Application | Parking and Vehicle Management**

## About

Smart Parking System is a desktop application developed to manage vehicle parking operations in an organized manner. It handles vehicle entry and exit, allocates parking slots according to vehicle type, generates parking tickets and calculates parking charges based on the parking duration.

The application provides a graphical interface for managing parking activities and maintaining parking records.

## Features

- Vehicle registration and management
- Parking slot allocation based on vehicle type
- Multi-floor parking management
- Vehicle entry and exit processing
- Parking ticket generation
- Duration-based parking fee calculation
- Parking transaction and revenue tracking
- Persistent local data storage

## Application Screenshots

### 1. Main Dashboard – Partially Occupied Parking
![Main Dashboard](screenshots/Dashboard.png)

### 2. Empty Parking Dashboard – All Slots Vacant
![Empty Parking Dashboard](screenshots/empty%20parking%20dashboard.png)

### 3. Active Tickets
![Active Tickets](screenshots/Active%20tickets.png)

### 4. Vehicle Entry
![Vehicle Entry](screenshots/Vehicle%20entry.png)

### 5. Vehicle Exit
![Vehicle Exit](screenshots/Vehicle%20exit.png)

### 6. Payment Successful
![Payment Successful](screenshots/Payment%20Successful.png)

### 7. Reports and Analytics
![Reports and Analytics](screenshots/Reports%20and%20Analytics.png)
## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Java 17 |
| User Interface | Java Swing |
| Build Tool | Maven |
| Data Storage | Java Object Serialization |
| Programming Paradigm | Object-Oriented Programming |

## Source Structure

The application is organized into separate Java classes, with each class handling a specific part of the parking system.

| Class | Responsibility |
|---|---|
| `Main` | Application entry point |
| `ParkingLot` | Overall parking management |
| `ParkingFloor` | Floor-level management |
| `ParkingSlot` | Individual slot management |
| `Vehicle` | Base vehicle representation |
| `Car` | Car-specific vehicle class |
| `Bike` | Bike-specific vehicle class |
| `VehicleType` | Vehicle type definition |
| `Ticket` | Parking ticket information |
| `LogEntry` | Parking activity records |

## Project Setup

### Requirements

- JDK 17 or later
- Maven
- Java-compatible IDE (Eclipse or IntelliJ IDEA)

### Running from an IDE

1. Clone this repository.
2. Import the project into your IDE as a Maven project.
3. Configure JDK 17 or later.
4. Locate `Main.java` under `src/main/java/com/smartparking/`.
5. Run the `Main` class.

### Running the JAR

If the packaged JAR is compatible with your Java environment:

```bash
java -jar SmartParkingSystem.jar
```

## Data Management

The current implementation uses Java Serialization to store application data locally. Objects are saved to and retrieved from a local data file, allowing parking information to persist between application sessions.

No external database server is required.

## Development Context

This project was developed as part of an academic Java programming project. It focuses on applying object-oriented programming, class relationships, file handling and graphical user interface development to a practical parking management scenario.

## Planned Improvements

- MySQL database integration
- Expanded reporting and parking analytics
- Additional administrative controls

---

**Project:** Smart Parking System  
**Platform:** Java Desktop  
**Status:** Academic Project
