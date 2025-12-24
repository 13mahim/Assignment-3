Vehicle Rental System - Database Design & SQL Queries
Overview & Objectives
Welcome to my Vehicle Rental System database project! This project was designed to solve a real-world problem: managing a fleet of vehicles, handling customer bookings, and maintaining user records efficiently.
I’ve built this using PostgreSQL, focusing on creating a clean structure (Schema) and writing optimized queries to get meaningful data, like identifying popular vehicles or tracking rental statuses.


Database Architecture (ERD)
The system is built on three main pillars:
1.Users: Stores everyone from regular customers to system admins. (Includes secure fields like passwords and unique emails).
2'Vehicles: Keeps track of our fleet—whether it's a car, bike, or truck—and its current status (Available/Rented/Maintenance).
3.Bookings: The heart of the system that connects users with their desired vehicles, tracking dates and total costs.
https://lucid.app/lucidchart/30a9d820-98e7-45f5-9fc2-4f1ad9096fcf/edit?viewport_loc=-424%2C-1143%2C2210%2C935%2C0_0&invitationId=inv_d3ac25c2-065c-491d-a238-494dfb8ca32a


How the Queries Work (Explanation)
I have included four specific queries in this project to handle common business needs:
Customer Booking Summary: Uses an INNER JOIN to pull data from three different tables. Instead of just seeing IDs, this shows the actual names of the customer and the vehicle they rented.
Idle Inventory Check: Uses the NOT EXISTS command to find vehicles that have never been booked. This is great for business analysis to see which assets aren't making money.
Quick Filter: A simple WHERE query to instantly find all 'Cars' that are currently 'Available' for rent.
Popularity Report: Uses GROUP BY and HAVING to list vehicles that have been booked more than twice. This helps identify the most in-demand rides in our fleet.


How to Use This Project
1.Open the queries.sql file.
2.Copy the code into your PostgreSQL editor (like pgAdmin or an Beekeper studio).
3.Run the Schema section first, then the Insert section, and finally the Queries to see the magic!
