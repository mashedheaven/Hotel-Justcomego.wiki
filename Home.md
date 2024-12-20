Welcome to the Hotel-Justcomego wiki!
Description of application
Holidays & vacations are a major occasion for all. Traveling abroad is frequently one of the best ways for people from all around the world to spend their well-deserved vacation. Finding a hotel to stay in is always a part of traveling abroad. However, one of the primary issues in finding a hotel is that people struggle with selecting their lodging because they are unsure of which hotel to pick, worry about the prices and toss the dice on selecting the options to accommodate in a hotel for their stays. An application which displays hotels according to the places the travelers visit would be beneficial as it would allow users to select the hotels they like according to the destinations or tourist hotspots they are visiting with no amidst concerns and second thoughts after checking in a hotel. We would like to develop a hotel search application. Through this app, users can:
•	Find hotels within the vicinity
•	Book room(s) from various hotels of their choice
•	View and compare prices of the rooms in each hotel
•	Check availability of different rooms in a hotel
Customers are identified by their unique booking ID. Information of the customers (NRIC, Name, Nationality, D.O.B, email, phone number and address) is captured as part of their profile.
Hotel rooms are uniquely identified by the booking ID and date. A booking can only be made by one customer, but multiple bookings can be made by a customer. 
Payment for the room must be made by the customer. They are identified by the bank reference number. 
Dependent is a weak entity to Customer, identified by the name. If the data of the customer entity is deleted, the dependent that is attached will be erased as well.
Each hotel is identified by their unique address ID. Each room must be booked from one unique hotel at a time, and they are identified by the room number.
During the booking, customers can also choose the room types subject to availability at the duration that the customer plans to stay.
Dataset used
Hotel dataset 
https://opendata.dc.gov/datasets/a3ed163dbf994792a010d742ef1f683d_6/explore?location=38.923504%2C-77.014662%2C13.63&showTable=true
One real-life dataset is used. It consists of a table with 169 rows and 10 columns. This dataset contains the list of information of the hotels in Washington such as name, address, phone number, websites, GIS identifier, x and y coordinates, as well as the address id. We will be adding on our own synthetic data related to customers such as customer ID and customer name, standardized hotel room details (suite, king sized bed etc.),

Proposed relations/tables
Proposed tables: Customers(customer’s data[primary guest], attributes: IC, Name, DOB, Nationality, Address, email, phone),booking(stores booking info and no of guests payment), Rooms(room number, price, floor), Hotels(stores details of hotels:address ID, zip code, no of rooms,phone no, address, Hname, web URL), payment(contains payment details:bank reference no., amount, mode), Dependents(stores secondary guests details:dname, age), Availability(store room availability i.e., whether occupied or free). Dependents and Availability entities are weak entities.
 
Queries
Q1: How many rooms remain unoccupied?
Q2: How many members can a suite hold?
Q3: Which hotel(s) rooms are popular choices amongst guests. (In demand)
Q4: What is the standard room pricing?
Q5: How many dependants are there in each booking? 



 