
# Railway Reservation System (C++)

A **C++ console application** for railway reservation management, supporting both **Admin** and **User** modes.  

This project simulates a railway ticket booking system with features for **train management**, **user management**, **ticket booking**, **cancellations**, and **inquiries** — all from a terminal interface.  

---

## **Features**

### **Admin Mode**
- Create and manage train details (train number, name, seats, fares, date).
- Manage user accounts (create, view).
- View all passenger reservations.

### **User Mode**
- Book tickets (supports multiple passengers & concessions: Military, Senior, Children, None).
- Cancel booked tickets with refund calculations based on cancellation date.
- Enquire available trains and seat details.

---

## **Tech Stack**
- **Language:** C++
- **File Handling:** Binary files for train, user, and reservation records.
- **Platform:** Console application (runs on Windows/Linux/Mac using g++).

---

## **How to Run**

### **1. Clone this repository:**
```bash
git clone https://github.com/YOUR_USERNAME/Railway-Reservation-system-C-.git
cd railway-reservation-system
```

### **2. Compile the project:**
```bash
g++ railway_reservation_system.cpp -o railway.exe
```

### **3. Run the executable:**
```bash
./railway.exe
```

---

## **Project Structure**
```
railway_reservation_system.cpp   # Main C++ source file
.vscode/                         # (Optional) VS Code build/run configurations
```

---
## **Author**
**Saim Muhammad**  
*Software Engineering Student at Macquarie University*  
