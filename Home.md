# Cricket Stadium Management System

## Introduction
The **Cricket Stadium Management System** is a web application developed using ASP.NET and Visual Studio, aimed at efficiently managing operations within a cricket board. It features a robust database backend on MS SQL Server and a user-friendly frontend implemented with HTML, CSS, JavaScript, C#, and ASP.NET. The system encompasses functionalities such as match scheduling, stadium management, user administration, polling, and ticketing. Security measures including SQL injection prevention are integrated to ensure data integrity and system reliability.

## Database Design
The foundation of the system lies in its meticulously designed database, implemented on MS SQL Server. The database structure was conceptualized using Entity-Relationship (EER) diagrams to ensure efficient storage and retrieval of crucial information. It encompasses various tables storing details ranging from administrative and user login credentials to specifics about stadiums, matches (including one-day and test matches), and interactive polling data. Additionally, stored procedures are utilized to facilitate seamless execution of functionalities integrated into the system through myDAL.cs.

## Website Architecture
The website is divided into frontend and backend components. The frontend leverages HTML, CSS, and JavaScript to deliver a dynamic and intuitive user experience. Meanwhile, the backend operations are powered by C# language and ASP.NET, providing robust server-side functionality. Security measures, including SQL injection prevention techniques, are implemented to safeguard against unauthorized access and ensure data integrity.

## Design

### Frontend (Home Page)

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/8158d9f3-3e57-4c03-804c-793624d301d3)

### Favicon and Logo

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/6eac6fce-6753-4727-9ffa-5478ef7f6b81)

### EER Diagram

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/073caa55-7f0b-481c-b616-a653f52b3f26)

## Design Description

### Frontend

The frontend of the **Cricket Management System** utilizes CSS, HTML, and JavaScript to create a user-friendly interface. It consists of multiple webpages dedicated to various functionalities such as registered users, administration, polling, match results, tickets, stadiums, and more. Different managers are assigned for specific services provided by the website. Administrators access their respective control webpages after successful login with unique credentials.

### Backend

The backend of the **Cricket Management System** is developed using ASP.NET and JavaScript within Visual Studio. It comprises .aspx files that control specific webpages, each connected to corresponding .aspx.cs files. These files interact with the Data Access Layer (DAL) represented by myDAL.cs. The DAL communicates with the database through stored procedures, facilitating seamless operation of the website. The database itself is implemented using SQL on MS SQL Server.

### Output

The user and admin can login to the website using the above two buttons on the webpage named “User” and “Admin”.

After clicking User button on homepage, the user is directed to following webpage.

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/c5c29142-2d43-4e8a-b5a4-19caf5a82fb2) 
 
After entering correct credentials, the user is directed to the following webpage where they can add different polls for normal users to interact with.

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/debce4ad-ac8b-45d4-8345-e11bf446738f)  

After clicking admin button homepage, the webpage is directed to following.
 
![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/ad01a22d-84fb-48cc-a86b-b094cef68683)

After entering bilal25 login details, the webpage is directed to following webpage.
 
![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/a68f6421-dd42-43df-9ef9-c787ae1f9646)

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/356c2441-86ca-42b9-9aee-80afaf58f193) 
 
![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/73b5a94e-5f31-404b-8fdd-9dee4017f0e1)
 
After entering moaz12, in login details the manager is directed to following webpage.
 
![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/8fd378ba-dd58-4387-a7aa-469408d36bef)
 
![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/45cabb31-0b62-4ff8-ac35-69f6e320c501)

After entering rahim14, in login details the manager is directed to following webpage.

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/2c998777-1670-40ca-a247-7b872deda9b3)

After entering ammar17, in login details the manager is directed to following webpage.
 
![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/03ed06b5-8d00-49fb-bfd0-3b53d54f3c9f)

After entering hamad15, in login details the manager is directed to following webpage.

![image](https://github.com/BilalSubhani/CricketManagementSystem/assets/139504369/3e331a22-511a-470d-b326-757ac85f2684)
