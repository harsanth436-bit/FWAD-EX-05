Ex.05 Complex Problem: Restaurant Website

AIM:

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
  <title>Restaurant Page</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
    }

    /* Navigation Bar */
    nav {
      background-color: #333;
      padding: 15px;
      border-radius: 10px;
      display: flex;
      justify-content: space-around;
    }

    nav a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }

    /* Top Banner with Background Image */
    .banner {
      background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('pasta.jpg');
      background-size: cover;
      background-position: center;
      color: white;
      padding: 30px;
      margin: 20px 0;
      border-radius: 10px;
    }

    /* 3 Bottom Columns Side by Side */
    .row {
      display: flex;
      gap: 20px;
      margin: 20px 0;
    }

    .card {
      background-color: #f5e6d8;
      padding: 20px;
      border-radius: 10px;
      flex: 1;
      display: flex;
      flex-direction: column;
    }

   .card img {
  width: 100%;
  height: 220px;
  object-fit: contain; /* Fits the full image inside without cropping */
  background-color: #fff; /* Optional: adds a clean background behind letterboxing */
  border-radius: 8px;
  margin-bottom: 15px;
}
   .card img {
  width: 100%;
  height: 220px;
  object-fit: contain; /* Fits the full image inside without cropping */
  background-color: #fff; /* Optional: adds a clean background behind letterboxing */
  border-radius: 8px;
  margin-bottom: 15px;
}
    

    .card p {
      font-size: 15px;
      line-height: 1.5;
      margin: 0;
    }
  </style>
</head>
<body>

  <nav>
    <a href="#">Home</a>
    <a href="#">Menu</a>
    <a href="#">Administration</a>
    <a href="#">Contact Us</a>
  </nav>

  <div class="banner">
    <h1>30% Off This Weekend</h1>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices.</p>
  </div>

  <div class="row">
    <div class="card">
      <img src="C:\Users\acer\Desktop\project2\project2\Screenshot 2026-12-05 105203.png" alt="Menu">
      <p>The hotel's menu was truly impressive, offering a thoughtful and well-rounded variety of choices that made it easy for everyone to find something they loved. Every dish we ordered was fresh, well-seasoned, and cooked to perfection, with rich and balanced flavors that stood out from the very first bite. From the comforting classics to the more creative specialties, the quality and presentation made the entire dining experience genuinely memorable.</p>
    </div>

    <div class="card">
      <img src="C:\Users\acer\Desktop\project2\project2\Screenshot 2026-12-05 105703.png" alt="Table">
      <p>Most standard table bookings are free, though you still pay for your food and drinks plus applicable taxes and service charges. However, some hotels charge a fixed reservation fee per guest or per table, or ask for an advance deposit that goes toward your final bill or gets kept if you no-show. You might also see extra charges for special setups, private dining, seasonal events, or late-cancellation penalties, so it helps to confirm the policy before you book.</p>
    </div>

    <div class="card">
      <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-12-08 204228.png" alt="Opening Hours">
      <p><strong>Opening Hours:</strong><br>09:00 - 12:00</p>
    </div>
  </div>

</body>
</html>
```
OUTPUT:
<img width="1287" height="911" alt="Screenshot 2026-12-08 210244" src="https://github.com/user-attachments/assets/f85fea46-d16c-4529-8ac4-d82bc2ec34be" />

RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
