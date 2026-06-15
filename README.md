# DriveSphere - Car Rental Management System

## Overview

DriveSphere is a full-stack vehicle rental management application developed using Django. The platform enables users to calculate travel costs, select vehicles, create reservations, and manage existing bookings through a streamlined booking process.

The application integrates Google Maps services to provide route suggestions, distance calculation, travel time estimation, and dynamic pricing based on the selected journey and vehicle type.

---

## Features

### Vehicle Reservation

* Create new vehicle bookings
* Select pickup and drop-off locations
* Choose from multiple available vehicles
* View trip-based rental pricing

### Smart Route Calculation

* Location autocomplete using Google Maps
* Distance and travel time estimation
* Route-based fare calculation
* Dynamic pricing updates

### Booking Management

* View existing reservations
* Update booking information
* Change selected vehicle
* Cancel reservations

### Customer Booking Lookup

* Retrieve reservations using email address
* Manage all bookings associated with a customer account

---

## Technology Stack

### Backend

* Python
* Django

### Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap

### Database

* SQLite

### APIs & Services

* Google Maps Places API
* Google Maps Directions API
* Google Maps Distance Matrix API

---

## Project Structure

```text
project-root/
│
├── booking/
├── templates/
├── staticfiles/
├── mysite/
├── db.sqlite3
├── manage.py
└── requirements.txt
```

---

## Installation Guide

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/drivesphere.git
cd drivesphere
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

Windows

```bash
venv\Scripts\activate
```

Linux / macOS

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Google Maps API

Create your Google Maps API key and enable:

* Places API
* Directions API
* Distance Matrix API

Add the API key to the appropriate configuration file used by the project.

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Run Development Server

```bash
python manage.py runserver
```

Visit:

```text
http://127.0.0.1:8000/
```

---

## Application Workflow

### Step 1

Enter pickup and destination locations.

### Step 2

Allow Google Maps services to calculate the route, distance, and estimated travel time.

### Step 3

Browse available vehicles and compare rental prices.

### Step 4

Select a vehicle and complete the reservation process.

### Step 5

Manage, modify, or cancel bookings through the booking management section.

---

## Future Improvements

* Secure payment gateway integration
* User authentication and registration
* Email booking confirmation
* Booking history dashboard
* Vehicle availability tracking
* Promotional discount system

---

## Screenshots

Add updated screenshots after customizing the interface:

* Home Page
* Vehicle Fleet
* Route Selection
* Booking Details
* Vehicle Selection
* Booking Management

---

## Author

Your Name

GitHub:
https://github.com/samarthkhemuka

LinkedIn:
https://linkedin.com/in/samarth-khemuka-617790360
