<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MG Carpet Cleaning</title>
  <meta name="description" content="Professional carpet cleaning in Aurora, Naperville, Oswego and surrounding areas. Call or text 630-947-4325 for a free estimate!">
  <style>
    body { margin:0; font-family: Arial, sans-serif; color:#333; }
    header { background:#0a74da; color:white; padding:20px; text-align:center; }
    nav { display:flex; justify-content:center; gap:20px; background:#055bb5; padding:10px; }
    nav a { color:white; text-decoration:none; font-weight:bold; }
    .hero { background:url('https://images.unsplash.com/photo-1581578731548-c64695cc6952') center/cover no-repeat; color:white; padding:100px 20px; text-align:center; }
    .section { padding:50px 20px; max-width:1000px; margin:auto; }
    .services, .gallery { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:20px; }
    .card { border:1px solid #ddd; padding:20px; border-radius:8px; }
    .booking { background:#f5f5f5; }
    form { display:flex; flex-direction:column; gap:10px; }
    input, textarea, button { padding:10px; font-size:16px; }
    button { background:#0a74da; color:white; border:none; cursor:pointer; }
    .cta { margin-top:15px; font-size:20px; }
    .highlight { background:#eaf4ff; padding:20px; border-radius:8px; }
    .reviews { background:#fafafa; border-left:4px solid #0a74da; padding:15px; margin-bottom:15px; }
    img { width:100%; border-radius:8px; }
    footer { background:#222; color:white; text-align:center; padding:20px; }

    .call-btn, .text-btn {
      position: fixed;
      right: 20px;
      padding: 15px 20px;
      border-radius: 50px;
      color:white;
      text-decoration:none;
      font-size:16px;
      box-shadow:0 4px 10px rgba(0,0,0,0.3);
    }
    .call-btn { bottom: 20px; background:#28a745; }
    .text-btn { bottom: 80px; background:#007bff; }
  </style>
</head>
<body>

<header>
  <h1>MG Carpet Cleaning</h1>
  <p>Professional Carpet & Upholstery Cleaning Services</p>
  <div class="cta">📞 Call Now: <a href="tel:16309474325" style="color:white;">630-947-4325</a></div>
</header>

<nav>
  <a href="#services">Services</a>
  <a href="#areas">Areas</a>
  <a href="#gallery">Gallery</a>
  <a href="#reviews">Reviews</a>
  <a href="#booking">Book</a>
</nav>

<section class="hero">
  <h1>Carpet Cleaning in Aurora & Surrounding Areas</h1>
  <p>Fast, affordable, professional service</p>
  <div class="cta">📞 Call or Text: 630-947-4325</div>
</section>

<section id="services" class="section">
  <h2>Our Services</h2>
  <div class="services">
    <div class="card"><h3>Carpet Cleaning</h3><p>Deep cleaning removing dirt and allergens.</p></div>
    <div class="card"><h3>Upholstery Cleaning</h3><p>Refresh furniture and extend lifespan.</p></div>
    <div class="card"><h3>Stain Removal</h3><p>We handle tough stains and spills.</p></div>
  </div>
</section>

<section id="areas" class="section">
  <h2>Service Areas</h2>
  <div class="highlight">Aurora, Naperville, Oswego, Wheatland, West Chicago, Elgin, Geneva, Batavia, St. Charles & nearby areas.</div>
</section>

<section id="gallery" class="section">
  <h2>Before & After Results</h2>
  <div class="gallery">
    <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c">
    <img src="https://images.unsplash.com/photo-1581578731548-c64695cc6952">
  </div>
</section>

<section id="reviews" class="section">
  <h2>Customer Reviews</h2>
  <div class="reviews">⭐⭐⭐⭐⭐ "Amazing job! My carpets look brand new."</div>
  <div class="reviews">⭐⭐⭐⭐⭐ "Fast, professional, and affordable."</div>
  <div class="reviews">⭐⭐⭐⭐⭐ "Highly recommend MG Carpet Cleaning!"</div>
</section>

<section id="booking" class="section booking">
  <h2>Book a Service</h2>
  <p><strong>Free Estimates – Call or Text Now!</strong></p>
  <form action="https://formspree.io/f/your-form-id" method="POST">
    <input type="text" name="name" placeholder="Your Name" required>
    <input type="email" name="email" placeholder="Your Email" required>
    <input type="tel" name="phone" placeholder="Your Phone" required>
    <textarea name="message" placeholder="Describe your service needs"></textarea>
    <button type="submit">Request Quote</button>
  </form>
</section>

<footer>
  <p>📞 630-947-4325 | 📧 mgcarpetcleaning@gmail.com</p>
  <p>© 2026 MG Carpet Cleaning</p>
</footer>

<a href="tel:16309474325" class="call-btn">📞 Call Now</a>
<a href="sms:16309474325" class="text-btn">💬 Text Us</a>

</body>
</html>
