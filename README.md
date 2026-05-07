# MealGenerator

[![Type](https://img.shields.io/badge/Type-Personal_Project-blue)](https://github.com/experiments-and-learning/meal-generator)
[![Status](https://img.shields.io/badge/Status-Archived_(Non--runnable)-lightgrey)](https://github.com/experiments-and-learning/meal-generator)
[![Stack](https://img.shields.io/badge/Stack-Java%20%7C%20MySQL%20%7C%20Java%20Swing-informational)](https://github.com/experiments-and-learning/meal-generator)

> **Note:** This project is currently non-runnable due to known bugs in the database connection and GUI logic. This repository serves as a documentation and design showcase for the system architecture, MySQL schema, and Java Swing UI planning.

A Java-based desktop application that suggests meals tailored to dietary preferences, calorie targets, cuisine regions, and available ingredients. Meal and ingredient data are stored in a normalised MySQL database and queried dynamically at runtime.

---

## How It Works

1. User enters preferences (calories, dietary restrictions, region, available ingredients) via the GUI
2. The application queries the MySQL database for meals matching the filters
3. Matching meals are displayed with nutritional details
4. The user can save or regenerate suggestions

---

## Directory Structure

    meal-generator/
    ├── MealGenerator.java
    ├── LICENSE.txt
    └── README.md

---

## Database Schema

    CREATE TABLE Meals (
        meal_id     INT AUTO_INCREMENT PRIMARY KEY,
        name        VARCHAR(100) NOT NULL,
        cuisine     VARCHAR(50),
        calories    INT,
        diet_type   VARCHAR(50)
    );

    CREATE TABLE Ingredients (
        ingredient_id   INT AUTO_INCREMENT PRIMARY KEY,
        name            VARCHAR(100) NOT NULL,
        category        VARCHAR(50)
    );

    CREATE TABLE Meal_Ingredients (
        meal_id         INT,
        ingredient_id   INT,
        quantity        VARCHAR(50),
        PRIMARY KEY (meal_id, ingredient_id),
        FOREIGN KEY (meal_id)       REFERENCES Meals(meal_id),
        FOREIGN KEY (ingredient_id) REFERENCES Ingredients(ingredient_id)
    );

The database was populated with 385 meals and 239 ingredients.

---

## Prerequisites

- Java 11+
- MySQL 8.0+
- MySQL Connector/J JAR

---

## Setup (for reference — not fully runnable)

    # 1. Clone the repository
    git clone https://github.com/experiments-and-learning/meal-generator.git
    cd meal-generator

    # 2. Create the database
    mysql -u root -p -e "CREATE DATABASE meal_generator;"
    # Then run the CREATE TABLE statements above

    # 3. Download MySQL Connector/J
    # https://dev.mysql.com/downloads/connector/j/

    # 4. Compile
    javac -cp ".:/path/to/mysql-connector.jar" MealGenerator.java

    # 5. Run
    java -cp ".:/path/to/mysql-connector.jar" MealGenerator

---

## Known Issues

- Database connection logic has unresolved bugs that prevent the application from starting
- GUI layout has rendering issues on some Java versions

---

## License

MIT License
