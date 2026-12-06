# Ex.05 Restaurant Website
# Date: 06/12/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
index.html
```
<!DOCTYPE html>
<html>
<head>
<title>Blue Bay Kitchen</title>

<style>
body {
    background-color: #eaf4ff;
    font-family: Georgia, serif;
    margin: 0;
}

header {
    background-color: navy;
    color: gold;
    text-align: center;
    padding: 30px;
}

nav {
    background-color: gold;
    text-align: center;
    padding: 10px;
}

nav a {
    color: navy;
    text-decoration: none;
    font-weight: bold;
    margin: 0 15px;
}

section {
    width: 70%;
    margin: 25px auto;
    padding: 20px;
    background-color: white;
    border-left: 8px solid navy;
    border-radius: 6px;
}

h2 {
    color: navy;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th {
    background-color: navy;
    color: white;
    padding: 10px;
}

td {
    padding: 10px;
    border-bottom: 1px solid lightgray;
}

ul {
    font-size: 18px;
    line-height: 1.8;
}

input, select, textarea {
    padding: 8px;
    margin: 6px 0;
    width: 90%;
}

button {
    background-color: navy;
    color: gold;
    padding: 10px 25px;
    border: none;
    border-radius: 20px;
    font-size: 16px;
}

footer {
    background-color: navy;
    color: white;
    text-align: center;
    padding: 15px;
}
</style>
</head>

<body>

<header>
    <h1>🐟 Blue Bay Kitchen 🐟</h1>
    <p>Fresh Seafood and Tasty Meals</p>
</header>

<nav>
    <a href="menu.html">Menu</a>
    <a href="#services">Services</a>
    <a href="#order">Order</a>
    <a href="#contact">Contact</a>
</nav>

<section id="menu">
    <h2>Our Menu</h2>
    <table>
        <tr>
            <th>Item</th>
            <th>Type</th>
            <th>Price</th>
        </tr>
        <tr>
            <td>Fish Fry</td>
            <td>Starter</td>
            <td>₹180</td>
        </tr>
        <tr>
            <td>Prawn Biryani</td>
            <td>Main Course</td>
            <td>₹250</td>
        </tr>
        <tr>
            <td>Veg Fried Rice</td>
            <td>Main Course</td>
            <td>₹140</td>
        </tr>
        <tr>
            <td>Chocolate Brownie</td>
            <td>Dessert</td>
            <td>₹90</td>
        </tr>
    </table>
</section>

<section id="services">
    <h2>Our Services</h2>
    <ul>
        <li>Dine-in with sea view</li>
        <li>Takeaway counter</li>
        <li>Home delivery within 5 km</li>
        <li>Party and birthday bookings</li>
    </ul>
</section>

<section id="order">
    <h2>Order Now</h2>
    <form>
        <input type="text" placeholder="Your Name"><br>
        <select>
            <option>Fish Fry</option>
            <option>Prawn Biryani</option>
            <option>Veg Fried Rice</option>
            <option>Chocolate Brownie</option>
        </select><br>
        <input type="number" placeholder="Quantity" min="1"><br><br>
        <button type="submit">Place Order</button>
    </form>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Phone: 9876543210</p>
    <form>
        <input type="text" placeholder="Enter Your Name"><br>
        <input type="email" placeholder="Enter Your Email"><br>
        <textarea placeholder="Your Message"></textarea><br><br>
        <button type="submit">Send</button>
    </form>
</section>

<footer>
    <p>© 2026 Blue Bay Kitchen. All rights reserved.</p>
</footer>

</body>
</html>
```
menu.html
```
<!DOCTYPE html>
<html>
<head>
<title>Menu - Blue Bay Kitchen</title>

<style>
body {
    background-color: #0077b6;
    font-family: Arial, sans-serif;
    margin: 0;
}
header {
    background-color: #0077b6;
    text-align: center;
    padding: 15px;
}
header h1 {
    margin: 0;
    color: black;
}
nav {
    background-color: #03045e;
    text-align: center;
    padding: 18px;
}
nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    margin: 0 12px;
}
h2 {
    text-align: center;
    color: #333;
}
.menu {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 25px;
    padding: 20px;
}
.card {
    background-color: #caf0f8;
    width: 190px;
    padding: 15px;
    border-radius: 8px;
    text-align: center;
    box-shadow: 0 2px 6px gray;
}
.card img {
    width: 100%;
    height: 120px;
    object-fit: cover;
    border-radius: 6px;
}
.card h3 {
    color: #03045e;
    margin: 15px 0 8px 0;
}
.card p {
    font-weight: bold;
    margin: 0;
}
</style>
</head>

<body>

<header>
    <h1>BLUE BAY KITCHEN</h1>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="index.html#services">Services</a>
    <a href="index.html#contact">Contact Us</a>
    <a href="index.html#order">Order</a>
</nav>

<h2>Our Menu</h2>

<div class="menu">

    <div class="card">
        <img src="images/fishfry.png" alt="Fish Fry">
        <h3>FISH FRY</h3>
        <p>Starter - ₹180</p>
    </div>

    <div class="card">
        <img src="images/biryani.png" alt="Prawn Biryani">
        <h3>PRAWN BIRYANI</h3>
        <p>Main Course - ₹250</p>
    </div>

    <div class="card">
        <img src="images/friedrice.png" alt="Veg Fried Rice">
        <h3>VEG FRIED RICE</h3>
        <p>Main Course - ₹140</p>
    </div>

    <div class="card">
        <img src="images/brownie.png" alt="Chocolate Brownie">
        <h3>CHOCOLATE BROWNIE</h3>
        <p>Dessert - ₹90</p>
    </div>

</div>

</body>
</html>
```
# OUTPUT:
<img width="1816" height="963" alt="Screenshot 2026-12-06 155540" src="https://github.com/user-attachments/assets/e2fdd5d7-b933-4ec7-a30a-0ef7a31a2bbd" />
<img width="1705" height="956" alt="Screenshot 2026-12-06 155640" src="https://github.com/user-attachments/assets/93769552-4e33-4fce-ad0f-3945e75ff5eb" />
<img width="1360" height="862" alt="Screenshot 2026-12-06 155458" src="https://github.com/user-attachments/assets/9ba479fd-2321-4386-83aa-71c3c4a5853f" />

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
