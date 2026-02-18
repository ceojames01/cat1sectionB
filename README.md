# cat1sectionB

JAVA-ASSIGNMENT
-------
a) Java supports object-oriented programming concepts such as classes, objects, attributes, and methods.

Required:

i) Create a class named StudentRecord with the following specifications: (5 Marks)

The class should have three fields: studentID, name, and course to store student details. It should include a constructor to initialize these fields when an object is created. Implement a displayInfo method to print the student details. ii) Create another class named StudentApp with the following specifications: (5 Marks)

Prompt the user to input their student ID, name, and course. Instantiate a StudentRecord object using the user-provided data. Call the displayInfo method to display the student's details.

Answer text Question 1 a) i) StudentRecord Class public class StudentRecord { // Fields to store student details private String studentID; private String name; private String course;

// Constructor to initialize the fields
public StudentRecord(String studentID, String name, String course) {
    this.studentID = studentID;
    this.name = name;
    this.course = course;
}

// Method to display student information
public void displayInfo() {
    System.out.println("\n=== STUDENT INFORMATION ===");
    System.out.println("Student ID: " + studentID);
    System.out.println("Name: " + name);
    System.out.println("Course: " + course);
    System.out.println("=============================");
}
}

a) ii) StudentApp Class import java.util.Scanner;

public class StudentApp { public static void main(String[] args) { // Create a Scanner object to read user input Scanner scanner = new Scanner(System.in);

    // Prompt user for student details
    System.out.println("Enter Student Details:");
    System.out.print("Enter Student ID: ");
    String studentID = scanner.nextLine();
    
    System.out.print("Enter Name: ");
    String name = scanner.nextLine();
    
    System.out.print("Enter Course: ");
    String course = scanner.nextLine();
    
    // Create StudentRecord object with user input
    StudentRecord student = new StudentRecord(studentID, name, course);
    
    // Display the student information
    student.displayInfo();
    
    // Close the scanner
    scanner.close();
}
}

Question 2 Complete Marked out of 10 Flag question Question text a) Java allows classes to inherit attributes and methods from other classes using the extends keyword.

Required:

i) Create a base class named Vehicle with the following specifications: (8 Marks)

The class should have three fields: brand, model, and year to store vehicle details. It should include a constructor to initialize these fields when an object is created. Implement a displayDetails method to print the vehicle details. ii) Create a subclass named Car that inherits from Vehicle with the following specifications: (5 Marks)

Add an additional field fuelType to store the fuel type of the car. Include a constructor that initializes all fields, including those from Vehicle. Override the displayDetails method to also print the fuelType. iii) Create another class named Showroom with the following specifications: (5 Marks)

Prompt the user to input the brand, model, year, and fuel type of a car. Instantiate a Car object using the user-provided data. Call the displayDetails method to display the car's details.

Answer text Question 2 a) i) Vehicle Base Class public class Vehicle { // Fields to store vehicle details protected String brand; protected String model; protected int year;

// Constructor to initialize the fields
public Vehicle(String brand, String model, int year) {
    this.brand = brand;
    this.model = model;
    this.year = year;
}

// Method to display vehicle details
public void displayDetails() {
    System.out.println("\n=== VEHICLE DETAILS ===");
    System.out.println("Brand: " + brand);
    System.out.println("Model: " + model);
    System.out.println("Year: " + year);
}
}

a) ii) Car Subclass (inherits from Vehicle) public class Car extends Vehicle { // Additional field for fuel type private String fuelType;

// Constructor that initializes all fields (including those from Vehicle)
public Car(String brand, String model, int year, String fuelType) {
    super(brand, model, year);  // Call parent class constructor
    this.fuelType = fuelType;
}

// Override the displayDetails method to also print fuelType
@Override
public void displayDetails() {
    super.displayDetails();  // Call parent class displayDetails
    System.out.println("Fuel Type: " + fuelType);
    System.out.println("=========================");
}
}

a) iii) Showroom Class import java.util.Scanner;

public class Showroom { public static void main(String[] args) { // Create a Scanner object to read user input Scanner scanner = new Scanner(System.in);

    // Prompt user for car details
    System.out.println("Enter Car Details:");
    
    System.out.print("Enter Brand: ");
    String brand = scanner.nextLine();
    
    System.out.print("Enter Model: ");
    String model = scanner.nextLine();
    
    System.out.print("Enter Year: ");
    int year = scanner.nextInt();
    scanner.nextLine(); // Consume the newline character
    
    System.out.print("Enter Fuel Type (Petrol/Diesel/Electric/Hybrid): ");
    String fuelType = scanner.nextLine();
    
    // Create Car object with user input
    Car car = new Car(brand, model, year, fuelType);
    
    // Display the car details (using overridden method)
    car.displayDetails();
    
    // Close the scanner
    scanner.close();
}
}
