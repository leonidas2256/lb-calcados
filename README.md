<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>LB Calçados</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #000;
      color: #fff;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px;
      border-bottom: 1px solid #fff;
    }
    h1 {
      margin: 0;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .card {
      background: #fff;
      color: #000;
      border-radius: 10px;
      padding: 15px;
      text-align: center;
    }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      border-radius: 10px;
    }
    button {
      background: #000;
      color: #fff;
      border: none;
      padding: 10px;
      margin-top: 10px;
      cursor: pointer;
      border-radius: 5px;
      width: 100%;
    }
    button:hover {
      background: #333;
    }
    .cart {
      padding: 20px;
      border-top: 1px solid #fff;
    }
    footer {
      text-align: center;
      padding: 20px;
      color: #aaa;
    }
  </style>
</head>
<body>

<header>
  <h1>LB Calçados</h1>
  <div>Carrinho: <span id="cart-count">0</span></div>
</header>

<div class="container">
  <div class="card">
    <img src="https://via.placeholder.com/300x200" alt="Tênis">
    <h3>Tênis Esportivo</h3>
    <p>R$ 199,90</p>
    <button onclick="addToCart('Tênis Esportivo', 199.90)">Adicionar ao Carrinho</button>
  </div>

  <div class="card">
    <img src="https://via.placeholder.com/300x200" alt="Sandália">
    <h3>Sandália Feminina</h3>
    <p>R$ 129,90</p>
    <button onclick="addToCart('Sandália Feminina', 129.90)">Adicionar ao Carrinho</button>
  </div>

  <div class="card">
    <img src="https://via.placeholder.com/300x200" alt="Sapato Social">
    <h3>Sapato Social Masculino</h3>
    <p>R$ 249,90</p>
    <button onclick="addToCart('Sapato Social Masculino', 249.90)">Adicionar ao Carrinho</button>
  </div>
</div>

<div class="cart">
  <h2>Resumo do Pedido</h2>
  <ul id="cart-items"></ul>
  <h3>Total: R$ <span id="cart-total">0.00</span></h3>
</div>

<footer>
  © 2026 LB Calçados - Todos os direitos reservados
</footer>

<script>
  let cart = [];

  function addToCart(name, price) {
    cart.push({ name, price });
    updateCart();
  }

  function updateCart() {
    const cartCount = document.getElementById('cart-count');
    const cartItems = document.getElementById('cart-items');
    const cartTotal = document.getElementById('cart-total');

    cartCount.textContent = cart.length;
    cartItems.innerHTML = '';

    let total = 0;
    cart.forEach(item => {
      total += item.price;
      const li = document.createElement('li');
      li.textContent = `${item.name} - R$ ${item.price.toFixed(2)}`;
      cartItems.appendChild(li);
    });

    cartTotal.textContent = total.toFixed(2);
  }
</script>

</body>
</html>
