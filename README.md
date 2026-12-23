# Online-Shopping-Website

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Online Shopping Website</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f4f4;
        }

        header {
            background: #222;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background: #444;
            padding: 12px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        .container {
            padding: 30px 20px;
            text-align: center;
        }

        .products {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 25px;
        }

        .product {
            background: white;
            width: 220px;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 8px #ccc;
        }

        .product .emoji {
            font-size: 65px;
        }

        .product h3 {
            margin: 10px;
        }

        .product p {
            margin: 10px;
            color: #555;
        }

        button {
            background: #0077b6;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #023e8a;
        }

        #cart {
            margin-top: 30px;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }

        footer {
            background: #222;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 30px;
        }
    </style>
</head>

<body>

<header>
    <h1>My Shopping Store 🛍️</h1>
    <p>Welcome to Online Shopping</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#products">Products</a>
    <a href="#cart">Cart</a>
</nav>

<div class="container" id="products">
    <h2>Our Products</h2>

    <div class="products">

        <div class="product">
            <div class="emoji">👕</div>
            <h3>T-Shirt</h3>
            <p>Price: ₹499</p>
            <button onclick="addToCart('T-Shirt', 499)">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <div class="emoji">👟</div>
            <h3>Shoes</h3>
            <p>Price: ₹999</p>
            <button onclick="addToCart('Shoes', 999)">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <div class="emoji">⌚</div>
            <h3>Watch</h3>
            <p>Price: ₹799</p>
            <button onclick="addToCart('Watch', 799)">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <div class="emoji">🎒</div>
            <h3>Bag</h3>
            <p>Price: ₹599</p>
            <button onclick="addToCart('Bag', 599)">
                Add to Cart
            </button>
        </div>

    </div>

    <div id="cart">
        <h2>🛒 Shopping Cart</h2>
        <div id="cartItems">No items added yet.</div>
        <h3 id="total">Total: ₹0</h3>
    </div>
</div>

<footer>
    <p>© 2026 My Shopping Store</p>
</footer>

<script>
    let total = 0;

    function addToCart(name, price) {
        let cartItems = document.getElementById("cartItems");

        if (cartItems.innerHTML === "No items added yet.") {
            cartItems.innerHTML = "";
        }

        let item = document.createElement("p");
        item.textContent = name + " - ₹" + price;

        cartItems.appendChild(item);

        total = total + price;

        document.getElementById("total").textContent =
            "Total: ₹" + total;
    }
</script>

</body>
</html>

