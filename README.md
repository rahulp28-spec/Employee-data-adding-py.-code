# Employee-data-adding-py.-code
import mysql.connector


class Database:
    def __init__(self):
        self.conn = mysql.connector.connect(
            host="localhost",
            user="root",
            password="Rahul@1828"
        )
        self.cursor = self.conn.cursor()
        self.cursor.execute("CREATE DATABASE IF NOT EXISTS emp_data")
        self.conn.commit()
        self.conn.database="emp_data"
        print("✔ Database connected successfully")

    # CREATE TABLE
    def create_table(self):
        query = """
        CREATE TABLE IF NOT EXISTS employee (
            id INT PRIMARY KEY AUTO_INCREMENT,
            name VARCHAR(50),
            age INT,
            position VARCHAR(50),
            salary INT,
            dept VARCHAR(50)
        )
        """
        self.cursor.execute(query)
        self.conn.commit()
        print("✔ Table 'employee' ready")

    # C - INSERT
    def create_employee(self):
        name = input("Enter EMP name: ")
        age = int(input("Enter age: "))
        position = input("Enter position: ")
        salary = int(input("Enter salary: "))
        dept = input("Enter dept: ")

        query = """
        INSERT INTO employee (name, age, position, salary, dept)
        VALUES (%s, %s, %s, %s, %s)
        """
        values = (name, age, position, salary, dept)

        self.cursor.execute(query, values)
        self.conn.commit()
        print("✔ Employee added successfully")

    # R - READ
    def read_employee(self):
        self.cursor.execute("SELECT * FROM employee")
        rows = self.cursor.fetchall()

        print("\n--- Employee Records ---")
        for row in rows:
            print(row)
        print("-----------------------")

    # U - UPDATE
    def update_employee(self):
        emp_id = int(input("Enter Employee ID: "))
        name = input("New name: ")
        age = int(input("New age: "))
        position = input("New position: ")

        query = """
        UPDATE employee
        SET name=%s, age=%s, position=%s
        WHERE id=%s
        """
        values = (name, age, position, emp_id)

        self.cursor.execute(query, values)
        self.conn.commit()
        print("✔ Employee updated")

    # D - DELETE
    def delete_employee(self):
        emp_id = int(input("Enter Employee ID to delete: "))

        self.cursor.execute(
            "DELETE FROM employee WHERE id=%s",
            (emp_id,)
        )
        self.conn.commit()
        print("✔ Employee deleted")

    # MENU
    def menu(self):
        self.create_table()

        while True:
            print("""
===== EMPLOYEE MANAGEMENT SYSTEM =====
1. Add Employee
2. View Employees
3. Update Employee
4. Delete Employee
5. Exit
""")

            choice = input("Enter choice: ")

            if choice == "1":
                self.create_employee()
            elif choice == "2":
                self.read_employee()
            elif choice == "3":
                self.update_employee()
            elif choice == "4":
                self.delete_employee()
            elif choice == "5":
                print("Exiting...")
                self.conn.close()
                break
            else:
                print("Invalid choice!")


# START PROGRAM
db = Database()
db.menu()
