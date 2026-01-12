# Cyber-Tech
store/
 ├─ index.html
 ├─ style.css
 └─ script.js
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Everyday Essentials</title>
  <link rel="stylesheet" href="style.css"/>
</head>
<body>

<header>
  <h1>Everyday Essentials</h1>
  <p>Trending products that make life easier</p>
</header>

<section class="products">

  <div class="product">
    <img src="https://via.placeholder.com/300" alt="Pet Hair Remover">
    <h2>Pet Hair Remover Roller</h2>
    <p>$19.99</p>
    <button onclick="buy()">Buy Now</button>
  </div>

  <div class="product">
    <img src="https://via.placeholder.com/300" alt="Cable Organizer">
    <h2>Cable Organizer Box</h2>
    <p>$24.99</p>
    <button onclick="buy()">Buy Now</button>
  </div>

  <div class="product">
    <img src="https://via.placeholder.com/300" alt="Drawer Organizer">
    <h2>Drawer Organizer Set</h2>
    <p>$29.99</p>
    <button onclick="buy()">Buy Now</button>
  </div>

  <div class="product">
    <img src="https://via.placeholder.com/300" alt="Laptop Stand">
    <h2>Adjustable Laptop Stand</h2>
    <p>$39.99</p>
    <button onclick="buy()">Buy Now</button>
  </div>

</section>

<footer>
  <p>© 2026 Everyday Essentials. All rights reserved.</p>
</footer>

<script src="script.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f8f8f8;
  color: #333;
}

header {
  background: #111;
  color: white;
  padding: 20px;
  text-align: center;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  padding: 20px;
}

.product {
  background: white;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
}

.product img {
  width: 100%;
  border-radius: 8px;
}

button {
  background: #22c55e;
  border: none;
  padding: 12px 20px;
  color: white;
  font-size: 16px;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  background: #16a34a;
}

footer {
  text-align: center;
  padding: 15px;
  background: #eee;
}
function buy() {
  alert("Checkout coming soon! Connect Stripe or PayPal.");
}
function buy() {
  window.location.href = "https://buy.stripe.com/your_checkout_link";
}
