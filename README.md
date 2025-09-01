<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Madan Sneakers</title>
  <style>
    /* Basic Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #f9f9f9;
      color: #333;
      line-height: 1.6;
    }

    header {
      background: #222;
      color: white;
      padding: 20px 0;
      text-align: center;
      font-size: 2.5rem;
      letter-spacing: 2px;
      font-weight: bold;
      box-shadow: 0 4px 8px rgba(0,0,0,0.3);
    }

    .container {
      max-width: 1100px;
      margin: 30px auto;
      padding: 0 20px;
    }

    .intro {
      text-align: center;
      margin-bottom: 40px;
    }

    .intro h2 {
      font-size: 2rem;
      margin-bottom: 10px;
      color: #444;
    }

    .intro p {
      font-size: 1.1rem;
      color: #666;
      max-width: 600px;
      margin: 0 auto;
    }

    .sneaker-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 30px;
    }

    .sneaker-card {
      background: white;
      border-radius: 15px;
      box-shadow: 0 8px 15px rgba(0, 0, 0, 0.1);
      overflow: hidden;
      transition: transform 0.3s ease;
    }

    .sneaker-card:hover {
      transform: translateY(-10px);
      box-shadow: 0 15px 25px rgba(0, 0, 0, 0.2);
    }

    .sneaker-card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      border-bottom: 2px solid #222;
    }

    .sneaker-info {
      padding: 20px;
      text-align: center;
    }

    .sneaker-info h3 {
      font-size: 1.4rem;
      margin-bottom: 10px;
      color: #222;
    }

    .sneaker-info p {
      font-size: 1rem;
      color: #555;
      margin-bottom: 15px;
    }

    .price {
      font-weight: bold;
      color: #e63946;
      font-size: 1.2rem;
    }

    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 15px 0;
      margin-top: 50px;
      font-size: 0.9rem;
      letter-spacing: 1px;
    }

    @media (max-width: 600px) {
      header {
        font-size: 1.8rem;
      }
    }
  </style>
</head>
<body>

  <header>Madan Sneakers</header>

  <div class="container">
    <section class="intro">
      <h2>Step Into Style</h2>
      <p>Discover the latest collection of Madan Sneakers, where comfort meets modern design. Perfect for every occasion and crafted with care.</p>
    </section>

    <section class="sneaker-grid">
      <article class="sneaker-card">
        <img src="https://images.unsplash.com/photo-1528701800489-20b191f3bb9b?auto=format&fit=crop&w=600&q=80" alt="Classic White Sneaker" />
        <div class="sneaker-info">
          <h3>Classic White</h3>
          <p>Timeless design with breathable materials and all-day comfort.</p>
          <div class="price">$79.99</div>
        </div>
      </article>

      <article class="sneaker-card">
        <img src="https://images.unsplash.com/photo-1552346154-9f4f1c5b2265?auto=format&fit=crop&w=600&q=80" alt="Bold Red Sneakers" />
        <div class="sneaker-info">
          <h3>Bold Red</h3>
          <p>Make a statement with vibrant red and cushioned soles.</p>
          <div class="price">$89.99</div>
        </div>
      </article>

      <article class="sneaker-card">
        <img src="https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?auto=format&fit=crop&w=600&q=80" alt="Sporty Grey Sneakers" />
        <div class="sneaker-info">
          <h3>Sporty Grey</h3>
          <p>Performance meets style in this sleek grey sneaker.</p>
          <div class="price">$99.99</div>
        </div>
      </article>

      <article class="sneaker-card">
        <img src="https://images.unsplash.com/photo-1519741490176-7580ac6e8af8?auto=format&fit=crop&w=600&q=80" alt="Urban Black Sneakers" />
        <div class="sneaker-info">
          <h3>Urban Black</h3>
          <p>Perfect for city life with durable build and stylish look.</p>
          <div class="price">$94.99</div>
        </div>
      </article>
    </section>
  </div>

  <footer>
    &copy; 2025 Madan Sneakers. All rights reserved.
  </footer>

</body>
</html>

