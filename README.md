# sugarstirs.com<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sugar Stirs — Handcrafted Sweets</title>
  <meta name="description" content="Sugar Stirs — handcrafted cakes, cookies, and treats made with love. Order online or visit our bakery." />
  <link rel="stylesheet" href="styles.css" />
  <link rel="icon" href="favicon.png" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="#">Sugar Stirs</a>
      <button id="nav-toggle" class="nav-toggle" aria-label="Toggle navigation">☰</button>
      <nav id="site-nav" class="site-nav">
        <a href="#about">About</a>
        <a href="#menu">Menu</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-inner">
        <h1>Delicious, Handcrafted Sweets</h1>
        <p>From celebration cakes to everyday treats — made fresh with premium ingredients.</p>
        <p class="cta-row">
          <a class="btn btn-primary" href="#menu">See Menu</a>
          <a class="btn" href="#contact">Order Now</a>
        </p>
      </div>
    </section>

    <section id="about" class="container section about">
      <h2>About Sugar Stirs</h2>
      <p>At Sugar Stirs we bake everything from scratch using family recipes and the finest ingredients. We specialize in custom celebration cakes, cookies, and seasonal pastries.</p>
      <ul class="features">
        <li>Custom celebration cakes</li>
        <li>Daily fresh pastries & cookies</li>
        <li>Local delivery & pickup</li>
      </ul>
    </section>

    <section id="menu" class="container section menu">
      <h2>Popular Items</h2>
      <div class="cards">
        <article class="card">
          <img src="assets/cake-placeholder.jpg" alt="Classic Cake" />
          <h3>Classic Celebration Cake</h3>
          <p>Moist layers, buttercream finish. Custom sizing & design.</p>
        </article>
        <article class="card">
          <img src="assets/cookies-placeholder.jpg" alt="Cookies" />
          <h3>House Cookies</h3>
          <p>Chewy, buttery, and available in multiple flavors.</p>
        </article>
        <article class="card">
          <img src="assets/pastry-placeholder.jpg" alt="Pastry" />
          <h3>Seasonal Pastries</h3>
          <p>Rotating seasonal selections made daily.</p>
        </article>
      </div>
    </section>

    <section id="gallery" class="container section gallery">
      <h2>Gallery</h2>
      <div class="gallery-grid">
        <img src="assets/gallery1.jpg" alt="Gallery item 1" />
        <img src="assets/gallery2.jpg" alt="Gallery item 2" />
        <img src="assets/gallery3.jpg" alt="Gallery item 3" />
      </div>
    </section>

    <section id="contact" class="container section contact">
      <h2>Contact & Order</h2>
      <div class="contact-grid">
        <div>
          <p><strong>Address:</strong> 123 Sweet Street, Your City</p>
          <p><strong>Phone:</strong> (555) 555-5555</p>
          <p><strong>Email:</strong> <a href="mailto:hello@sugarstirs.com">hello@sugarstirs.com</a></p>
          <p><strong>Hours:</strong> Tue–Sun 8:00–18:00 (Closed Mon)</p>
        </div>

        <form id="contact-form" class="contact-form" action="https://formspree.io/f/your-form-id" method="POST">
          <label>
            Your name
            <input type="text" name="name" required />
          </label>
          <label>
            Email
            <input type="email" name="_replyto" required />
          </label>
          <label>
            Message / Order details
            <textarea name="message" rows="5" required></textarea>
          </label>
          <button class="btn btn-primary" type="submit">Send</button>
        </form>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© <span id="year"></span> Sugar Stirs — All rights reserved.</p>
      <p class="social">
        <a href="#" aria-label="Instagram">Instagram</a> ·
        <a href="#" aria-label="Facebook">Facebook</a>
      </p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>
