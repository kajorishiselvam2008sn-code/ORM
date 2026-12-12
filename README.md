# Ex02 Django ORM Web Application
# Date:
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 Orders

# PROGRAM

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>EVENT 2026</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#events">Events</a>
        <a href="#register">Register</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="home" class="hero">
    <h2>Welcome to Our Event</h2>
    <p>Join us and make unforgettable memories!</p>
    <a href="#register" class="btn">Register Now</a>
</section>

<section id="events">
    <h2>Our Events</h2>

    <div class="events">

        <div class="card">
            <h3>Technical Events</h3>
            <p>Explore coding, AI and technology competitions.</p>
        </div>

        <div class="card">
            <h3>Cultural Events</h3>
            <p>Enjoy music, dance and cultural performances.</p>
        </div>

        <div class="card">
            <h3>Sports Events</h3>
            <p>Participate in exciting sports activities.</p>
        </div>

    </div>
</section>

<section id="register">
    <h2>Event Registration Form</h2>

    <form id="registrationForm">

        <input type="text" id="name"
               placeholder="Enter Your Name" required>

        <input type="email" id="email"
               placeholder="Enter Your Email" required>

        <input type="tel" id="phone"
               placeholder="Enter Phone Number"
               pattern="[0-9]{10}" required>

        <select id="event" required>
            <option value="">Select Event</option>
            <option>Technical Events</option>
            <option>Cultural Events</option>
            <option>Sports Events</option>
        </select>

        <button type="submit">Submit Registration</button>

    </form>

    <p id="message"></p>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: event2026@gmail.com</p>
    <p>Phone: 9876543210</p>
</section>

<footer>
    <p>© 2026 Event Registration. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>

</body>
</html>

# OUTPUT
<img width="1022" height="735" alt="Screenshot 2026-12-12 at 9 32 10 AM" src="https://github.com/user-attachments/assets/1ee1c4c4-87a9-4156-acee-da97c22746ff" />


# RESULT
Thus the program for creating a database using ORM hass been executed successfully
