

Microservices Docker Assignment
Overview
This project containerizes four Node.js microservices using Docker and Docker Compose.
Services:
•	User Service (Port 3000)
•	Product Service (Port 3001)
•	Order Service (Port 3002)
•	Gateway Service (Port 3003)
________________________________________
Prerequisites
•	Docker Desktop
•	Docker Compose
Verify installation:
docker --version
docker compose version
________________________________________
Build the Application
docker compose build
________________________________________
Start the Application
docker compose up -d
________________________________________
Verify Running Containers
docker ps
________________________________________
Test Endpoints
User Service
http://localhost:3000/users
Product Service
http://localhost:3001/products
Order Service
http://localhost:3002/orders
Gateway Service
http://localhost:3003/api/users
http://localhost:3003/api/products
http://localhost:3003/api/orders
________________________________________
Stop Application
docker compose down
________________________________________
Troubleshooting
Check Container Status
docker ps -a
View Logs
docker logs <container-name>
Rebuild Containers
docker compose down
docker compose build
docker compose up -d
________________________________________
Screenshots Included
1.	Docker Containers Status
2.	User Service Output
3.	Product Service Output
4.	Order Service Output
5.	Gateway User API
6.	Gateway Product API
7.	Gateway Services Output
Screenshots are available in the Snaps folder.
________________________________________

GitHub Repository:
https://github.com/feroz2310/Skill-Test-1-Cloud-and-Containers
