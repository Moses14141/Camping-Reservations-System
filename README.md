# 🏕️ Camping Reservations System  

A Java program that allows users to browse and book campsites at a National Park.  

---

## Features

- Browse all campgrounds and campsites  
- Make reservations with validation for dates, party size, and availability  
- View all existing reservations  
- Exit the program gracefully  

---

## Commands

- **list** – Lists all campgrounds and campsites  
- **reserve** – Make a booking, validate inputs, preview total cost, and confirm reservation  
- **my** – View all current reservations  
- **quit** – Exit the application  

Invalid commands will be handled gracefully with an error message.  

---

## Core Components

### Campsite
- Attributes: campsite ID, campground ID, name, max party size  
- Methods: validate party size, display details  

### Campground
- Attributes: campground ID, name, cost per night, max stay  
- Methods: validate number of nights, display details  

### Reservation
- Attributes: reservation ID, campground ID, campsite ID, start/end date, party size, total price  
- Methods: display reservation details  

### ReservationService
- Static methods to handle:  
  - Input parsing  
  - Calculating nights and total price  
  - Checking availability  
  - Validating and creating reservations  

### FileUtil
- Static methods to:  
  - Read campgrounds and campsites from files  
  - Append reservations  
  - Display all campgrounds, campsites, and reservations  

---

## File Format

- **campgrounds.txt** – `campground ID, name, cost per night, max nights`  
- **campsites.txt** – `campsite ID, campground ID, name, max party size`  
- **reservations.txt** – `reservation ID, campground ID, campsite ID, start date, end date, party size, total price`  

---

## Validation & Error Handling

- Campsite IDs must exist  
- Dates must be valid, in the future, and start before end  
- Party size must be ≥1 and ≤ campsite capacity  
- Reservations cannot overlap existing bookings  
- Maximum stay cannot be exceeded  

Appropriate error messages are displayed when any of these rules are violated.  

---

## Unit Testing

Includes tests for:

- Campground  
- Campsite  
- Reservation  
- ReservationService  

---

## Running the Program

- Use Gradle to run or debug the application  
- Files are read from and written to automatically  
- Reservations are appended, not overwritten  

---

**Enjoy exploring and booking your campsite!**  
