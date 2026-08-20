[Uploading index.html…]()
<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Velloo — Pro psy, kamkoliv</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, sans-serif;
  background: #f5f2e9;
  color: #172019;
}

header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(245,242,233,.95);
  border-bottom: 1px solid #ddd;
  padding: 18px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 30px;
  font-weight: 900;
}

nav {
  display: flex;
  gap: 25px;
}

nav a {
  color: #172019;
  text-decoration: none;
  font-weight: bold;
}

.cart-btn,
.buy-btn {
  border: none;
  background: #172019;
  color: white;
  padding: 13px 20px;
  border-radius: 30px;
  cursor: pointer;
  font-weight: bold;
}

.hero {
  min-height: 650px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
  align-items: center;
  padding: 70px 7%;
}

.hero h1 {
  font-size: clamp(55px, 8vw, 95px);
  line-height: .9;
  letter-spacing: -6px;
  margin-bottom: 30px;
}

.hero h1 span {
  color: #76936c;
}

.hero p {
  max-width: 500px;
  color: #68736b;
  font-size: 18px;
  line-height: 1.7;
  margin-bottom: 30px;
}

.hero-btn {
  display: inline-block;
  background: #172019;
  color: white;
  padding: 17px 25px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: bold;
}

.visual {
  height: 520px;
  border-radius: 35px;
  background: #d9e5d3;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.dog {
  position: absolute;
  bottom: 20px;
  left: 25px;
  font-size: 80px;
}

.bottle {
  width: 150px;
  height: 340px;
  background: linear-gradient(90deg,#eef1eb,#aebca9);
  border-radius: 40px 40px 25px 25px;
  transform: rotate(7deg);
  position: relative;
  box-shadow: 20px 25px 50px rgba(0,0,0,.2);
}

.cap {
  width: 110px;
  height: 65px;
  position: absolute;
  top: -42px;
  left: 20px;
  background: #27332d;
  border-radius: 18px 18px 7px 7px;
}

.label {
  position: absolute;
  top: 145px;
  left: 45px;
  font-size: 20px;
  font-weight: 900;
  letter-spacing: 2px;
  transform: rotate(90deg);
}

section {
  padding: 90px 7%;
}

.section-title {
  font-size: 55px;
  letter-spacing: -3px;
  margin-bottom: 40px;
}

.benefits {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 20px;
}

.card {
  background: white;
  border: 1px solid #ddd;
  border-radius: 25px;
  padding: 30px;
}

.card-icon {
  font-size: 35px;
  margin-bottom: 20px;
}

.card h3 {
  font-size: 22px;
  margin-bottom: 10px;
}

.card p {
  color: #68736b;
  line-height: 1.6;
}

.product-section {
  background: #e7eee3;
}

.product {
  max-width: 1100px;
  margin: auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.product-photo {
  height: 500px;
  background: #d1dfcb;
  border-radius: 35px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.product h2 {
  font-size: 60px;
  line-height: .95;
  letter-spacing: -4px;
  margin-bottom: 20px;
}

.price {
  font-size: 30px;
  font-weight: 900;
  margin: 20px 0;
}

.product-description {
  color: #68736b;
  line-height: 1.7;
  margin-bottom: 25px;
}

.quantity {
  width: 65px;
  padding: 13px;
  border: 1px solid #ccc;
  border-radius: 25px;
  text-align: center;
}

.reviews {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 20px;
}

.review {
  background: white;
  padding: 30px;
  border-radius: 25px;
}

.review p {
  color: #68736b;
  margin: 15px 0;
}

footer {
  background: #172019;
  color: white;
  padding: 50px 7%;
  text-align: center;
}

/* KOŠÍK */

.cart {
  position: fixed;
  top: 0;
  right: -430px;
  width: 400px;
  max-width: 95%;
  height: 100vh;
  background: white;
  z-index: 100;
  padding: 30px;
  box-shadow: -10px 0 40px rgba(0,0,0,.15);
  transition: .3s;
}

.cart.open {
  right: 0;
}

.cart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #ddd;
  padding-bottom: 20px;
}

.close {
  border: none;
  background: none;
  font-size: 28px;
  cursor: pointer;
}

.cart-item {
  padding: 25px 0;
  border-bottom: 1px solid #ddd;
}

.cart-item-top {
  display: flex;
  justify-content: space-between;
}

.cart-item small {
  color: #777;
}

.remove {
  margin-top: 12px;
  border: none;
  background: #eee;
  padding: 7px 12px;
  border-radius: 15px;
  cursor: pointer;
}

.cart-total {
  position: absolute;
  bottom: 30px;
  left: 30px;
  right: 30px;
}

.total {
  display: flex;
  justify-content: space-between;
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 15px;
}

.checkout {
  width: 100%;
  border: none;
  background: #172019;
  color: white;
  padding: 17px;
  border-radius: 30px;
  cursor: pointer;
  font-weight: bold;
}

@media(max-width:800px) {

  nav {
    display: none;
  }

  .hero,
  .product {
    grid-template-columns: 1fr;
  }

  .hero h1 {
    font-size: 60px;
  }

  .benefits,
  .reviews {
    grid-template-columns: 1fr;
  }

  .product h2 {
    font-size: 45px;
  }

  .visual {
    height: 420px;
  }
}
</style>
</head>

<body>

<header>

  <div class="logo">
    Velloo.
  </div>

  <nav>
    <a href="#produkt">Produkt</a>
    <a href="#proc">Proč Velloo</a>
    <a href="#recenze">Recenze</a>
  </nav>

  <button class="cart-btn" onclick="openCart()">
    🛒 Košík (<span id="cartCount">0</span>)
  </button>

</header>


<main>

<!-- HERO -->

<section class="hero">

  <div>

    <p style="text-transform:uppercase;letter-spacing:2px;font-size:12px;font-weight:bold;">
      Pro psy. Pro dobrodružství.
    </p>

    <h1>
      Voda.<br>
      <span>Kamkoliv.</span>
    </h1>

    <p>
      Velloo je praktická cestovní láhev pro psy.
      Vezmi ji na procházku, výlet nebo cestu.
      Vodu pro svého parťáka máš vždy po ruce.
    </p>

    <a class="hero-btn" href="#produkt">
      Objevit Velloo →
    </a>

  </div>


  <div class="visual">

    <div class="dog">🐕</div>

    <div class="bottle">

      <div class="cap"></div>

      <div class="label">
        VELLOO
      </div>

    </div>

  </div>

</section>


<!-- PROČ VELLOO -->

<section id="proc">

  <h2 class="section-title">
    Jednoduše<br>
    pro vás oba.
  </h2>

  <div class="benefits">

    <div class="card">
      <div class="card-icon">🎒</div>
      <h3>Vezmeš kamkoliv</h3>
      <p>
        Lehký design pro každodenní procházky
        i dlouhé výlety.
      </p>
    </div>

    <div class="card">
      <div class="card-icon">💧</div>
      <h3>Méně nepořádku</h3>
      <p>
        Integrované pítko umožní psovi pohodlně
        pít bez zbytečného rozlévání.
      </p>
    </div>

    <div class="card">
      <div class="card-icon">🐾</div>
      <h3>Pro psy</h3>
      <p>
        Jednoduchý produkt vytvořený pro
        společné dobrodružství.
      </p>
    </div>

  </div>

</section>


<!-- PRODUKT -->

<section class="product-section" id="produkt">

  <div class="product">

    <div class="product-photo">

      <div class="bottle">

        <div class="cap"></div>

        <div class="label">
          VELLOO
        </div>

      </div>

    </div>


    <div>

      <p style="text-transform:uppercase;letter-spacing:2px;font-size:12px;font-weight:bold;">
        Velloo Go Bottle
      </p>

      <h2>
        Parťák na každou cestu.
      </h2>

      <div class="price">
        649 Kč
      </div>

      <p class="product-description">
        Moderní cestovní láhev s integrovaným pítkem.
        Praktická na venčení, výlety i cestování.
      </p>

      <p style="margin-bottom:20px;">
        ⭐⭐⭐⭐⭐
        <small>4,9/5</small>
      </p>

      <input
        id="quantity"
        class="quantity"
        type="number"
        value="1"
        min="1"
      >

      <button class="buy-btn" onclick="addToCart()">
        Přidat do košíku
      </button>

    </div>

  </div>

</section>


<!-- RECENZE -->

<section id="recenze">

  <h2 class="section-title">
    Co říkají první zákazníci.
  </h2>

  <div class="reviews">

    <div class="review">
      ⭐⭐⭐⭐⭐
      <p>
        „Super věc na dlouhé procházky.
        Už s sebou nemusím nosit misku.“
      </p>
      <strong>— Tomáš</strong>
    </div>

    <div class="review">
      ⭐⭐⭐⭐⭐
      <p>
        „Jednoduchý design a náš pes si
        na ni zvykl hned.“
      </p>
      <strong>— Eliška</strong>
    </div>

    <div class="review">
      ⭐⭐⭐⭐⭐
      <p>
        „Velloo bereme na každý výlet.“
      </p>
      <strong>— David</strong>
    </div>

  </div>

</section>

</main>


<footer>

  <div class="logo">
    Velloo.
  </div>

  <p>
    Water wherever you go. 🐾
  </p>

  <br>

  <small>
    © 2026 Velloo
  </small>

</footer>


<!-- KOŠÍK -->

<aside id="cart" class="cart">

  <div class="cart-header">

    <h2>
      Tvůj košík
    </h2>

    <button class="close" onclick="closeCart()">
      ×
    </button>

  </div>


  <div id="cartItems"></div>


  <div class="cart-total">

    <div class="total">

      <span>
        Celkem
      </span>

      <span>
        <span id="total">0</span> Kč
      </span>

    </div>

    <button class="checkout" onclick="checkout()">
      Pokračovat k objednávce →
    </button>

  </div>

</aside>


<script>

let cart = [];


/* OTEVŘÍT KOŠÍK */

function openCart() {

  document.getElementById("cart")
    .classList.add("open");

}


/* ZAVŘÍT KOŠÍK */

function closeCart() {

  document.getElementById("cart")
    .classList.remove("open");

}


/* PŘIDAT PRODUKT */

function addToCart() {

  const quantity =
    Math.max(
      1,
      parseInt(
        document.getElementById("quantity").value
      ) || 1
    );


  const existing =
    cart.find(item => item.name === "Velloo Go Bottle");


  if (existing) {

    existing.quantity += quantity;

  } else {

    cart.push({

      name: "Velloo Go Bottle",

      price: 649,

      quantity: quantity

    });

  }


  updateCart();

  openCart();

}


/* ODSTRANIT */

function removeItem(index) {

  cart.splice(index, 1);

  updateCart();

}


/* AKTUALIZOVAT KOŠÍK */

function updateCart() {

  const container =
    document.getElementById("cartItems");

  const count =
    document.getElementById("cartCount");

  const total =
    document.getElementById("total");


  let totalItems = 0;
  let totalPrice = 0;


  container.innerHTML = "";


  if (cart.length === 0) {

    container.innerHTML =
      '<p class="empty">Košík je zatím prázdný 🐾</p>';

  }


  cart.forEach((item, index) => {

    totalItems += item.quantity;

    totalPrice +=
      item.price * item.quantity;


    const div =
      document.createElement("div");

    div.className = "cart-item";


    div.innerHTML = `

      <div class="cart-item-top">

        <strong>
          ${item.name}
        </strong>

        <strong>
          ${item.price * item.quantity} Kč
        </strong>

      </div>

      <small>
        ${item.quantity} ks × ${item.price} Kč
      </small>

      <br>

      <button
        class="remove"
        onclick="removeItem(${index})"
      >
        Odstranit
      </button>

    `;


    container.appendChild(div);

  });


  count.textContent = totalItems;

  total.textContent = totalPrice;

}


/* OBJEDNÁVKA */

function checkout() {

  if (cart.length === 0) {

    alert("Košík je prázdný.");

    return;

  }


  let summary = "";

  cart.forEach(item => {

    summary +=
      item.name +
      " — " +
      item.quantity +
      " ks\n";

  });


  const total =
    cart.reduce(
      (sum, item) =>
        sum + item.price * item.quantity,
      0
    );


  alert(
    "OBJEDNÁVKA VELLOO\n\n" +
    summary +
    "\nCelkem: " +
    total +
    " Kč\n\n" +
    "Tady bychom později napojili skutečnou platbu."
  );

}

updateCart();

</script>

</body>
</html>
