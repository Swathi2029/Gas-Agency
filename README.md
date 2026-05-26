CREATE DATABASE gasagency;

USE gasagency;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    phone VARCHAR(15),
    address VARCHAR(200)
);

CREATE TABLE booking (
    booking_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(100),
    cylinder_type VARCHAR(50),
    booking_date DATE
);# Gas-Agency
<!DOCTYPE html>
<html>
<head>
    <title>Gas Agency System</title>
</head>
<body>
    <h1>Gas Agency Management System</h1>

    <form action="register.php" method="post">
        <input type="text" name="name" placeholder="Enter Name"><br><br>
        <input type="text" name="phone" placeholder="Phone Number"><br><br>
        <input type="text" name="address" placeholder="Address"><br><br>

        <button type="submit">Register</button>
    </form>

    <br>

    <a href="booking.html">Book Gas Cylinder</a>
</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Gas Booking</title>
</head>
<body>

<h2>Book Cylinder</h2>

<form action="booking.php" method="post">

<input type="text" name="customer_name" placeholder="Customer Name"><br><br>

<select name="cylinder_type">
<option>Domestic</option>
<option>Commercial</option>
</select>

<br><br>

<input type="date" name="booking_date"><br><br>

<button type="submit">Book Now</button>

</form>

</body>
</html>
