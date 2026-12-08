# Ex.05 Complex Problem: Restaurant Website
<<<<<<< HEAD
## Date:08-12-2026
=======
## Date:08/12/2026
>>>>>>> f938dd2edbbcc5d76f9588165d5ae817c0225c8a

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>TASTY CORNER RESTAURANT</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      background-color: whitesmoke;
    }
    header {
      background-color: rgb(220, 103, 64) ;
      color: rgb(10, 10, 10);
      padding: 25px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #333;
    }
    nav a {
      color: white;
      padding: 14px 20px;
      text-decoration: none;
      text-align: center;
    }
    nav a:hover {
      background-color: #575757;
    }
    section {
      padding: 40px;
    }
    .dishes, .chefs {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .card {
      background-color: white;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      padding: 20px;
      text-align: center;
    }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      border-radius: 8px;
    }
    h2 {
      text-align: center;
      color: #000000;
      margin-bottom: 20px;
    }
    footer {
      background-color: #333;
      color: gray;
      text-align: center;
      padding: 15px;
      margin-top: 30px;
    }
    form {
      max-width: 500px;
      margin: auto;
    }
    input, textarea {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      background-color: #17ebdd;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background-color: #16b698;
    }
  </style>
</head>
<body>

<header>
  <h1>TASTY CORNER</h1>
  <p>Fresh. Delicious. Made with Love.</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#food">Foods</a>
  <a href="#administration">Administration</a>
  <a href="#contact">Contact</a>
</nav>

<section id="home">
  <h2>Home</h2>
  <p style="text-align:center;">Welcome to TASTY CORNER, where passion meets flavor! Indulge in a culinary adventure with our exquisitely crafted dishes, made with fresh, high-quality ingredients and a whole lot of love. Come, savor the moment and explore a world of delicious possibilities! </p>
</section>

<section id="food">
  <h2>FOOD MENU</MENU></h2>
  <div class="dishes">
    <div class="card">
      <img src="PIZZA.jpeg" alt="Pizza">
      <h3>Pizza</h3>
      <p>A classic baked dough base topped with tomato sauce, mozzarella cheese, and varied toppings, famous globally in styles like Neapolitan.</p>
    </div>
    <div class="card">
      <img src="SUSHI.jpeg" alt="Sushi">
      <h3>Sushi</h3>
      <p>Vinegared rice paired with fresh seafood, vegetables, or egg, celebrated for its balance of flavors and presentation.</p>
    </div>
    <div class="card">
      <img src="BRIYANI.jpeg" alt="Briyani">
      <h3>Briyani</h3>
      <p>Fragrant, spiced rice layered with meat or vegetables in biryani, alongside rich, creamy, spiced tomato-based butter chicken.</p>
    </div>
    <div class="card">
      <img src="TACO.jpeg" alt="Taco">
      <h3>Taco</h3>
      <p>Soft or crispy tortillas filled with seasoned meats, vegetables, salsa, and cheese for bold, customizable flavors.</p>
    </div>
    <div class="card">
      <img src="PAELLA.jpeg" alt="Paella">
      <h3>Paella</h3>
      <p>A saffron-infused rice dish cooked in a wide pan with seafood, chicken, or vegetables.</p>
    </div>
    <div class="card">
      <img src="RAMEN.jpeg" alt="Ramen">
      <h3>Ramen</h3>
      <p>Wheat noodles served in a rich, savory broth—such as soy, miso, or pork bone—topped with egg, scallions, and meats.</p>
    </div>
    <div class="card">
      <img src="PAD THAI.jpeg" alt="Pad Thai">
      <h3>Pad Thai</h3>
      <p>Stir-fried rice noodles tossed with tamarind, lime, fish sauce or soy, peanuts, herbs, and protein or tofu.</p>
    </div>
    <div class="card">
      <img src="BIBIMBAP.jpeg" alt="Bibimbap">
      <h3>Bibimbap</h3>
      <p>Warm rice topped with sautéed vegetables, meat, egg, and spicy gochujang chili paste, mixed together before eating.</p>
    </div>
    <div class="card">
      <img src="PHO.jpeg" alt="Pho">
      <h3>Pho</h3>
      <p>An aromatic noodle soup built around a slow-simmered broth, rice noodles, fresh herbs, and meat.</p>
    </div>
     <div class="card">
      <img src="CROSSIANT.jpeg" alt="Crossiant">
      <h3>Crossiant</h3>
      <p>A flaky, buttery, laminated pastry known worldwide for breakfast and café culture.</p>
    </div>
  </div>
</section>

<section id="administration">
  <h2>CHEFS</h2>
  <div class="chefs">
    <div class="card">
      <img src="CHEF KARTHI.jpeg" alt="Chef KARTHIK">
      <h3>Chef KARTHIK</h3>
      <p>Master of Italian cuisine.</p>
    </div>
    <div class="card">
      <img src="CHEF NANDHA.jpeg" alt="Chef NANDHA">
      <h3>Chef NANDHA</h3>
      <p>Japanese sushi and traditional food expert.</p>
    </div>
    <div class="card">
      <img src="CHEF MIDHUN.jpeg" alt="Chef MIDHUN">
      <h3>Chef MIDHUN</h3>
      <p>American grill and dessert innovator.</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <div class="contact-grid">
    <div class="card contact-box">
      <div class="contact-icon"><i class="fas fa-phone-alt"></i></div>
      <p><strong>Mobile</strong></p>
      <a href="tel:6969">+91 xxxxxxxxxxx</a>
    </div>
    <div class="card contact-box">
      <div class="contact-icon"><i class="fas fa-envelope"></i></div>
      <p><strong>Email</strong></p>
      <a href="mailto:your.email@gmail.com">tastycorner@gmail.com</a>
    </div>
  </div>
</section>

<footer>
  <p>&copy; 2026 TASTY CORNER . All rights reserved.</p>
</footer>

<!-- JavaScript -->
<script>
  const form = document.getElementById('contactForm');
  form.addEventListener('submit', function(event) {
    event.preventDefault();
    const name = document.getElementById('name').value.trim();
    const email = document.getElementById('email').value.trim();
    const message = document.getElementById('message').value.trim();
    
    if(name && email && message) {
      alert(`Thank you, ${name}! We have received your message.`);
      form.reset();
    } else {
      alert('Please fill in all fields before submitting.');
    }
  });
</script>

</body>
</html>
```

## OUTPUT:
<<<<<<< HEAD
![alt text](<Screenshot 2026-12-08 185524.png>)
![alt text](<Screenshot 2026-12-08 185545.png>)
![alt text](<Screenshot 2026-12-08 185601.png>)
![alt text](<Screenshot 2026-12-08 185620.png>)
![alt text](<Screenshot 2026-12-08 185634.png>)
=======
<img width="1887" height="642" alt="Screenshot 2026-12-08 185524" src="https://github.com/user-attachments/assets/e105a5e8-6f40-4568-868e-c3860755dc21" />
<img width="1882" height="760" alt="Screenshot 2026-12-08 185545" src="https://github.com/user-attachments/assets/76d01065-9fa9-4adf-bd06-aee1de1b29b5" />
<img width="1830" height="542" alt="Screenshot 2026-12-08 185601" src="https://github.com/user-attachments/assets/c6a73b99-9819-42f0-8856-7fdac5c4e333" />
<img width="1817" height="613" alt="Screenshot 2026-12-08 185620" src="https://github.com/user-attachments/assets/1a01e67d-f220-42bb-9dcf-5fe1ac88d9eb" />
<img width="1805" height="483" alt="Screenshot 2026-12-08 185634" src="https://github.com/user-attachments/assets/369ed237-93ff-455a-8618-7b11a52c849a" />

>>>>>>> f938dd2edbbcc5d76f9588165d5ae817c0225c8a

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
