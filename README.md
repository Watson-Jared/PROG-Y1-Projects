# PROG Year 1 Projects

A collection of the Java projects I completed in my first year of a Bachelor of Computer and Information Sciences (Application Development) at Emeris (IIE MSA). Everything was written in Java using the NetBeans IDE.

The projects progress from basic programming concepts (data types, methods, arrays) through object-oriented design (inheritance, abstract classes, interfaces), exception handling and file I/O, to Swing GUI applications and JUnit testing.

## Repository structure

Each project lives on its own branch, named after the project. `main` contains only this README.

```bash
git clone https://github.com/Watson-Jared/PROG-Y1-Projects.git
cd PROG-Y1-Projects
git checkout Loan        # switch to any project branch
```

Open the branch folder in NetBeans (File → Open Project), or compile from the command line, e.g. `javac -d out src/loan/*.java && java -cp out loan.CreateLoans`.

**Tech:** Java, NetBeans, Java Swing, JUnit, console I/O with `Scanner`, text file I/O.

---

## Project overview

### 1. Fundamentals

| Branch | What it does |
|---|---|
| `Excerise-1` | Declares variables using the different primitive data types. |
| `DataDemo` | Demonstrates variables, constants (`final`) and printing output. |
| `IntegerDemo` | Compares `int`, `byte`, `short` and `long`, boolean comparisons and a `JOptionPane` message dialog. |
| `Initails.java` | Prints the author's initials using `char` variables. |
| `NumbersDemo.java` | Reads two numbers and passes them to methods that double, add five to, and square them. |
| `MadLib.java` | Mad Libs game that collects words through `JOptionPane` input dialogs and builds a rhyme. |
| `ElectionStatistics.java` | Takes three party names and vote counts, then calculates each party's percentage of the total. |

### 2. Arrays and 2D arrays

| Branch | What it does |
|---|---|
| `ArraySorting` | Finds the highest and lowest values, searches for a user-supplied number, and sorts with bubble sort. |
| `2D-Array` | Fills a 3x3 array from user input, then displays it with the average, lowest and highest values. |
| `2dArray` | Extended 3x3 array program with a formatted table printout, row searching and cricket runs data. |
| `Department` | 4x3 sales array (departments x months): averages per month and per department, and the highest monthly and departmental sales. |
| `MovieTickets` | 2x3 ticket sales array with a formatted sales report, built around an `IMovieTickets` interface (`totalMovieSales`, `topMovie`). |
| `PROG6112_Test_Question1` | Test question: 3x3 array of cricket runs per batsman per stadium, with totals. |
| `LU1_Question1` | Reads 5 numbers into an array and calculates the average. |
| `LU1_Question2` | Generates 10 random numbers and sorts them with bubble sort. |
| `LU1_Question3` | Generates 35 random numbers and counts how many are above the average. |
| `LU1_Question4` | Stores student names with random marks and lists the students who passed (50 or more). |
| `LU1_Question5` | Revenue for 4 floors over 7 days: daily totals, floor averages, best day per floor and best floor per day, split into static methods. |

### 3. Object-oriented programming

| Branch | What it does |
|---|---|
| `Employee` | Class with getters and setters, creating several employee objects. |
| `Car` | Car class with a constructor and user-driven data entry (brand, speed, acceleration, braking, rent increase). |
| `Book` | `Book` base class with a `TextBook` subclass that adds a grade level (inheritance, `super`, `toString` overriding). |
| `Horse` | `Horse` class with a `RaceHorse` subclass, plus a demo program. |
| `Poem` | `Poem` base class with `Couplet`, `Limerick` and `Haiku` subclasses, selected from a menu in `DemoPoems`. |
| `AbstractEmployee` | Abstract `Employee` class and a `Programmer` subclass that implements a `setters` interface and calculates pay from hours and rate. |
| `Cricket` | `ICricket` interface, abstract `Cricket` class and a concrete `CricketRunsScored` class for reporting a batsman's runs. |
| `Loan` | Abstract `Loan` class with `BusinessLoan` and `PersonalLoan` subclasses. Interest is prime rate +1% or +2%, a `LoanConstants` interface holds terms and the maximum amount, and `CreateLoans` takes input for five loans with validation. |
| `Order` | Project shell for an `Order` / `ShippedOrder` exercise (fields declared, not yet implemented). |

### 4. Exceptions and file handling

| Branch | What it does |
|---|---|
| `EmployeeDataEntry` | Validates an employee number (1000-9999) and hourly pay rate (R9.00-R25.00) using a custom `EmployeeException` and a messages class. |
| `File01` | Writes product records to `Products.txt` with `BufferedWriter`, then reads them back with `BufferedReader`. |

### 5. GUI applications (Java Swing)

| Branch | What it does |
|---|---|
| `Converter` | Celsius to Fahrenheit converter with Convert and Clear buttons and keyboard mnemonics. |
| `GUI` | "MSA Mark System": captures a student's name and two test marks, calculates the final mark, and saves and reads records from `Student.txt`. |
| `GUI02` | "Pizza Hut" order form with a menu bar, radio buttons for size, check boxes for extras, a combo box for the pizza type, and About and Exit confirmation windows. |
| `EasyEggs` | "Enok, the Egg Entrepreneur" profit calculator for eggs bought, broken and sold, with an exit confirmation window. |
| `Hospital` | "Get Well Hospital" billing window with in-patient and out-patient options, room type selection and bill calculation. |
| `MovieTicketsGUI` | GUI version of the movie ticket system with a menu bar, a combo box of movies and a ticket report area. |

### 6. Unit testing and larger practicals

| Branch | What it does |
|---|---|
| `ProductSales` | Calculates total and average sales from a 2D array, with JUnit tests (`ProductSalesTest`). |
| `ProductSalesGUI` | GUI version of the product sales project. Saves the results (total, average, sales over/under the limit) to `data.txt` and includes JUnit tests. |
| `practical-assignment-group1-Watson-Jared` | Group practical: a quiz game on Java programming concepts, with JUnit tests for `Question`, `MultipleChoiceQuestion` and `TrueFalseQuestion` (case-insensitive answers, answering by option text or number). |

### 7. Other practice branches

`ChiliToGo.java`, `RoadAccidents`, `RoadAccidents1`, `RunEmployeeInterface`, `Sandwich.java`, `SpaService`, `Square`, `Stock`, `TeeShirt`, `WriteCustomerList`, `inheritePerson` and `inputdialogbox` are further practice exercises. Their branches currently contain only the NetBeans project setup plus `ParadiseInfo`, a Paradise Day Spa discount calculator that uses methods to compute a saving from a price and discount rate. `Stock` and `WriteCustomerList` also include `Stock.txt` and `Customer.txt` data files.

---

## Skills demonstrated

- Java fundamentals: data types, operators, control flow, methods
- 1D and 2D arrays, searching and bubble sort
- Object-oriented design: encapsulation, inheritance, abstract classes, interfaces, polymorphism
- Input validation and custom exception handling
- File I/O (`BufferedReader` / `BufferedWriter`)
- Swing GUI development: layout managers, menus, event handling (`ActionListener`)
- Unit testing with JUnit

## Author

**Jared Watson**, Computer and Information Sciences student, Emeris (IIE MSA)
[LinkedIn](https://www.linkedin.com/in/jared-watson-704426317/) · [GitHub](https://github.com/Watson-Jared)
