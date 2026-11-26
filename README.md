# Danube-r: Ride-Hailing Platform

A full-stack ride-hailing platform, similar to Uber, with three clients: a **Spring Boot** backend, an **Angular** web app and a native **Android** app. Passengers book and track rides in real time, drivers manage incoming rides, and admins monitor rides and handle user requests.

## Features

**Passengers**
- Book a ride with a price estimate, using map-based address search (OpenStreetMap / Nominatim)
- Track the ride live on a map (Leaflet)
- Save favorite routes, view ride history and leave reviews
- Panic button for emergencies during a ride

**Drivers**
- Register with vehicle details
- Accept incoming ride requests from a driver dashboard
- Submit profile changes, which go to an admin for approval

**Admins**
- Track active rides live
- Approve or reject driver profile changes
- Block users and view ride history and reports

**Across the platform**
- Real-time chat between passengers, drivers and admins over **WebSockets (STOMP)**, on web and Android
- Real-time notifications
- JWT authentication with email verification and password reset

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Java, Spring Boot, Spring Security, JWT, WebSocket/STOMP, JPA, MySQL, email |
| Web | Angular, TypeScript, Leaflet |
| Mobile | Android (Java) |

## Repository structure

```
backend/   Spring Boot REST + WebSocket API
web/       Angular client
mobile/    Android client
```

## Running locally

1. **Backend:** create a MySQL database, set the connection in `backend/uber/Uber/src/main/resources/application.properties`, then run the Spring Boot app (`./mvnw spring-boot:run`).
2. **Web:** `cd web`, `npm install`, `ng serve`, then open http://localhost:4200
3. **Mobile:** open `mobile/` in Android Studio and run it on an emulator or a device.

## Team

- Luka Prlinčević
- Anđela Bulatović
- Marko Milutin
