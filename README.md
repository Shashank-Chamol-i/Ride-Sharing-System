# Ride Sharing System

A ride-sharing prototype with a Java and Spring Boot backend and a standalone HTML frontend. Passengers can submit ride requests and drivers can view pending requests, accept or decline them, and move accepted rides through their lifecycle.

## Features

- Ride requests include pickup and drop-off locations, vehicle type, and price.
- The REST API supports accepting, declining, starting, and completing rides.
- Spring Data JPA persists ride and user records in MySQL.
- The backend includes a STOMP/WebSocket configuration and a driver notification service.
- Separate passenger and driver pages provide a simple interface for the prototype.

The repository also includes thread-based simulation code. Some driver simulation steps are placeholders, and the passenger timeout shown in the runnable is not persisted to the database.

## Stack

Java 17, Spring Boot 3.4, Spring Web, Spring Data JPA, MySQL, WebSocket, Maven, and HTML/JavaScript.

## Repository layout

```text
Project/
  ride-sharing-backend/   Spring Boot application and Maven wrapper
  frontend/
    index.html            Landing page
    login.html            Login page
    register.html         Registration page
    passanger/            Passenger page
    driver/               Driver page and simulation
```

## Run locally

Prerequisites are Java 17, MySQL, and Maven.

1. Clone the repository and enter the backend directory.

   ```bash
   git clone https://github.com/Shashank-Chamol-i/Ride-Sharing-System.git
   cd Ride-Sharing-System/Project/ride-sharing-backend
   ```

2. Create a local MySQL database. Configure the connection using `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` or the corresponding settings in `src/main/resources/application.properties`. For example, the JDBC URL can be `jdbc:mysql://localhost:3306/ride_sharing`. Use your own database credentials.

3. Start the backend.

   ```bash
   mvn spring-boot:run
   ```

   The frontend expects the backend at `http://localhost:8080`.

4. In a second terminal, from the repository root, serve the frontend.

   ```bash
   python -m http.server 5500 --directory Project/frontend
   ```

   Open [http://localhost:5500](http://localhost:5500).

## Ride endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/rides/request` | Create a ride request |
| GET | `/api/rides/driver/{driverId}` | List pending rides |
| POST | `/api/rides/{rideId}/accept?driverId={driverId}` | Accept a pending ride |
| POST | `/api/rides/{rideId}/decline` | Decline a pending ride |
| POST | `/api/rides/{rideId}/start` | Start an accepted ride |
| POST | `/api/rides/{rideId}/complete` | Complete a ride in progress |

The driver listing currently returns all pending rides. Ride request JSON uses snake_case fields such as `pickup_location`, `drop_location`, and `vehicle_type`.

Run tests from the backend directory with `mvn test`. The application context test may require a configured database.
