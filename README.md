# Village Rentals System

##  Project Overview

The **Village Rentals System** is a Java-based desktop application developed using Swing.
It simulates a real-world equipment rental business by allowing users to manage inventory, customers, and rental transactions through a graphical user interface (GUI).

This project demonstrates core software development concepts including object-oriented design, file handling, and GUI implementation.

---

##  Features

###  Equipment Management

* Add new equipment
* Remove existing equipment
* View all equipment
* Track equipment availability (Available / Rented)

###  Customer Management

* Add new customers
* View all customers

###  Rental Processing

* Process rental transactions (one item per rental)
* Automatically update equipment status when rented

###  Data Handling

* Load initial data from CSV files
* Manage all data in memory during runtime

---

##  System Architecture

The application follows a layered structure:

### 1. **Domain Layer (`domain` package)**

Handles core business entities:

* `Category`
* `Equipment`
* `Customer`
* `Rental`
* `RentalItem`
* `Inventory`

### 2. **Data Layer (`util` package)**

* `DataLoader` reads CSV files and converts them into Java objects

### 3. **Application Logic (`UIManager`)**

Acts as the bridge between GUI and backend:

* Manages lists of customers, equipment, and rentals
* Contains business logic for all operations

### 4. **GUI Layer (`appGui` package)**

Built using Java Swing:

* `MainMenuFrame`
* `AddEquipmentFrame`
* `RemoveEquipmentFrame`
* `AddCustomerFrame`
* `DisplayEquipmentFrame`
* `DisplayCustomersFrame`
* `ProcessRentalFrame`

---

## 📂 Project Structure

```
VillageRentals/
 src/
   appGui/
   domain/
   util/

    data/
    categories.csv
    CustomerInformation.csv
    RentalEquipment.csv
    RentalInformation.csv

  README.md
```

---

##  How to Run the Project

1. Open the project in Eclipse (or any Java IDE)
2. Ensure the `data` folder is in the root directory
3. Run the following file:

```
appGui/Main.java
```

4. The main menu window will launch

---

##  Testing Instructions

### Test Core Features:

#### 1. Display Equipment

* Verify all equipment loads correctly
* Confirm status (Available / Rented)

#### 2. Display Customers

* Verify all customers are displayed correctly

#### 3. Add Customer

* Enter valid details → should succeed
* Try duplicate ID → should fail

#### 4. Add Equipment

* Enter valid details → should succeed
* Verify it appears in Display Equipment

#### 5. Remove Equipment

* Enter an existing equipment ID  should be removed

#### 6. Process Rental

* Use valid:

  * Customer ID
  * Equipment ID (Available)
* Confirm:

  * Rental is processed
  * Equipment status changes to **Rented**

---

##  Known Limitations

* Data is **not persisted back to CSV files**
* All changes exist only during runtime
* Closing the application resets data to original CSV state

---

##  Technologies Used

* Java (JDK 8+)
* Java Swing (GUI)
* Eclipse IDE
* CSV file handling

---

##  Submission Notes

This project includes:

* Full source code
* Functional GUI prototype
* Demonstration of all required features

A video demonstration should include the following :

* Code walkthrough
* GUI demonstration
* Explanation of system functionality

---

##  Authors

**Ebube Okutalukwe, Alexander Kovach, Ryan Dezall, Abdi Mohamed**

---

##  Final Notes

This project fulfills the requirements of a prototype system by:

* Implementing core rental operations
* Providing a functional GUI
* Demonstrating object-oriented design and data handling

---
