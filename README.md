**--Delight - Online Food Delivery website**
Delight is a modern, full-stack web-based food delivery platform. It provides a seamless user interface for users to browse, order, and track food items, and make secure payments using PayHere or Cash on Delivery. Administrators manage product listings, process orders, respond to customer messages, and generate monthly performance reports. The system supports real time order updates and customer engagement through a responsive UI and secure backend logic. The website is developed using React.js for the front-end, Node.js and Express.js for the back-end, and MySQL as the database. A secure payment experience is provided through PayHere. 

**--Tech Stack**
_Frontend_: React.js, 
_Backend_: Node.js + Express.js, 
_Database_: MySQL, 
_Payments_: PayHere Integration.

**--Features**
**_User Side_**
1. User Registration and Login : 
   Users can sign up and log in with credentials. 
   Navigation bar updates with user info after login. 
2. Page Access : 
   Users can view: Home, About, Menu, Contact Us pages. 
   Menu items are visible to all, but checkout requires login. 
3. Cart and Checkout : 
  o Logged-in users can: 
    Select food items and add to cart. 
    Enter delivery details. 
    Choose payment method (PayHere or Cash on Delivery). 
    Place an order. 
4. Order Management : 
  o Logged-in users can: 
    View order history on My Orders page. 
    See: order date, items, quantity, total amount, food names, payment method, and order 
     status. 
    Track order status updates by admin. 
5. Search and Filter: 
   Users can search food items from the menu. 
6. Redirect if Not Logged In :
   If user not logged in and clicks checkout, they are auto-redirected to the login page.
7. User Profile :
   Users can view and manage their profile information.

**_Admin Side_**
1. Product Management : 
   Admin can add new food items (image URL, name, description, category, price, 
  quantity). 
   Admin can edit or delete existing items. 
   Search functionality for products. 
2. Order Management : 
  o Admin can: 
   View all placed orders. 
   Filter orders by date. 
   View order details of individual users. 
   Change the order status (e.g., pending, preparing, on the way, delivered, cancelled). 
3. Message Handling : 
   Admin can view messages sent through the Contact Us page. 
   Admin can reply to customer messages. 
4. Reports and Analytics : 
  o Admin can: 
   View monthly reports (current and previous month). 
   View total revenue, total orders, delivered orders, and unique customer count. 
   See top-selling products. 
   View sales overview with bar chart by category and order number. 
   Export monthly report as a PDF.


**Run Files**
--Backend -
npm start

--Frontend -
npm run dev
  
