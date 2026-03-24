# CampusRez (Campus Reservation System)

Term Project for COMP 3304 - Software Design Patterns
Yaşar University - Computer Engineering

## About the Project
CampusRez is a system to help students book library study rooms and equipment easily. It helps prevent booking conflicts and provides different interfaces for students and facility managers. Our primary goal is to provide a seamless user experience while ensuring that university resources are utilized efficiently. We focus on creating a scalable system that can be easily adapted to different campus facilities in the future.

## Key Features
CampusRez offers a comprehensive set of features designed to streamline room and resource bookings across the campus. It provides a user-centric experience with distinct capabilities for both students and administrators.
**For Students:**
* View Availability: Check if rooms or workspaces are empty.
* Make Reservation: Book a room for a specific time.
* Manage Bookings: See current bookings and cancel them.

**For Facility Managers:**
* View Daily Reservations: See all bookings for the day.
* Manage Facilities: Close rooms or specific time slots when needed.

## Architecture & Design
We used software engineering principles to keep our code clean and easy to maintain:
* Layered Architecture: We separated our web application (UI), business logic, and database.
* Facade Design Pattern: We used a `CampusRezFacade` class to prevent tightly coupled code. The frontend only talks to this Facade using the `book_workspace()` method. The Facade handles the complex backend services (`AuthService`, `FacilityService`, and `BookingService`) behind the scenes.

## Tech Stack
* Language: Python / C# / JavaScript / C++
* Architecture: Layered Architecture
* Design Pattern: Facade Pattern (GoF)
* Version Control: Git & GitHub

## Team Members
* Veysel Kan
* Muratcan Kazıl
* Burak Çetin
