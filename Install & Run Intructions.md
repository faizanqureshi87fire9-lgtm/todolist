### **To-Do List Application**

&nbsp;		A simple Java + MySQL To-Do List application built using NetBeans IDE and MySQL Database.



### **Requirements**

&nbsp;		Before running the project, ensure you have the following installed:

&nbsp;			NetBeans IDE → Download **NetBeans 12.2**

&nbsp;			MySQL Server and **MySQL Command Line Client**

&nbsp;			MySQL Connector/J (**JDBC Driver**)



### **Step-by-Step Setup Guide**

1. #### **Open the Project in NetBeans**

&nbsp;	Launch **NetBeans IDE**.

&nbsp;	Go to File → Open Project.

&nbsp;	Select the To-Do List project folder and open it.

#### 2\.**Integrate MySQL Connector/J**

&nbsp;	In the Projects panel, right-click your project name and select **Properties**.

&nbsp;	Go to **Libraries** (from the left sidebar).

&nbsp;	Under the **Classpath tab** → click **Add JAR/Folder**.

&nbsp;	Add the **MySQL Connector file** (e.g., mysql-connector-j-9.5.0.jar).

&nbsp;	Click Apply and then OK.
3.**Set Up the Database in MySQL**
---

&nbsp;	Open your **MySQL Command Line Client or MySQL Workbench** and execute the following commands:



-- Create the database

CREATE DATABASE todolist;

USE todolist;



-- Create ImportanceSettings table

CREATE TABLE ImportanceSettings (

&nbsp;   Importance INT PRIMARY KEY,

&nbsp;   NotifyBeforeStartMinutes INT NOT NULL,

&nbsp;   NotifyBeforeEndMinutes INT NOT NULL,

&nbsp;   NotificationSoundPath VARCHAR(255) NOT NULL

);



-- Create TodoTask table

CREATE TABLE TodoTask (

&nbsp;   TID INT AUTO\_INCREMENT PRIMARY KEY,

&nbsp;   TaskName VARCHAR(255) NOT NULL,

&nbsp;   StartTime DATETIME NOT NULL,

&nbsp;   EndTime DATETIME NOT NULL,

&nbsp;   Status ENUM('Pending', 'In Progress', 'Completed') DEFAULT 'Pending',

&nbsp;   Importance INT,

&nbsp;   FOREIGN KEY (Importance) REFERENCES ImportanceSettings(Importance)

);



#### 4\.**Configure Database Connection in Java**



&nbsp;	In your project’s source folder, open/create the file: **DBConfig.java**

&nbsp;	Then paste and modify the following code as needed:





package todolist\_sc\_oel;



/\*\*

&nbsp;\* Database Configuration for To-Do List App

&nbsp;\* @author Ikrash Nouman 

&nbsp;\*/

public class DBConfig {

&nbsp;   // JDBC URL (Update port or database name if different)

&nbsp;   public static final String URL = "jdbc:mysql://localhost:3306/todolist?useSSL=false\&serverTimezone=UTC";



&nbsp;   // Database username

&nbsp;   public static final String USER = "root";



&nbsp;   // Database password — Replace with your own MySQL password

&nbsp;   public static final String PASS = "PASSWORD";

}



#### 5\. **Run the Project**

&nbsp;	Ensure MySQL Server is running.

&nbsp;	Keep the MySQL Command Line Client open (or ensure the database service is active).

&nbsp;	Click Run Project in NetBeans.

&nbsp;	Your To-Do List application should now connect successfully to the database and run smoothly.





