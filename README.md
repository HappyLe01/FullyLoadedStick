# FullyLoadedStick
Android stick Fully loaded with one time payment.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Easy Streaming TV Stick</title>
  <style>
    *,
    *::before,
    *::after {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: #111827;
      background-color: #f3f4f6;
      line-height: 1.5;
    }

    img {
      max-width: 100%;
      display: block;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: #111827;
      color: #f9fafb;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    .nav-container {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 64px;
    }

    .logo {
      font-weight: 700;
      font-size: 1.1rem;
    }

    .nav {
      display: flex;
      gap: 1rem;
      align-items: center;
    }

    .nav a {
      font-size: 0.95rem;
      padding: 0.35rem 0.5rem;
      border-radius: 999px;
    }

    .nav a:hover {
      background-color: #1f2937;
    }

    .btn-primary {
      background-color: #2563eb;
      color: #ffffff;
      padding: 0.55rem 1.1rem;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.95rem;
      display: inline-block;
      text-align: center;
    }

    .btn-primary:hover {
      background-color: #1d4ed8;
    }

    .hero {
      background: linear-gradient(135deg, #111827, #1f2937);
      color: #f9fafb;
      padding: 3.5rem 0 3rem;
    }

    .hero-grid {
      display: grid;
      gap: 2.5rem;
      align-items: center;
    }

    .hero-text h1 {
      font-size: 2.1rem;
      margin-bottom: 0.75rem;
    }

    .hero-text p {
      font-size: 1rem;
      margin-bottom: 1.25rem;
    }

    .hero-cta {
      font-size: 1rem;
    }

    .hero-note {
      font-size: 0.9rem;
      margin-top: 0.75rem;
      color: #e5e7eb;
    }

    .hero-image {
      display: flex;
      justify-content: center;
    }

    .device-card {
      background-color: #111827;
      border-radius: 1rem;
      padding: 1.5rem;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
      text-align: center;
    }

    .device-shape {
      width: 160px;
      height: 60px;
      border-radius: 999px;
      margin: 0 auto 1rem;
      background: radial-gradient(circle at 20% 20%, #4b5563, #111827);
    }

    .device-card p {
      font-size: 0.9rem;
      color: #e5e7eb;
    }

    .section {
      padding: 3rem 0;
    }

    .section-alt {
      background-color: #e5e7eb;
    }

    .section h2 {
      font-size: 1.6rem;
      margin-bottom: 1.5rem;
      text-align: center;
    }

    .grid-3 {
      display: grid;
      gap: 1.5rem;
    }

    .card {
      background-color: #ffffff;
      border-radius: 0.75rem;
      padding: 1.5rem;
      box-shadow: 0 8px 20px rgba(15, 23, 42, 0.08);
    }

    .card h3 {
      margin-top: 0;
      margin-bottom: 0.5rem;
      font-size: 1.1rem;
    }

    .card p {
      margin: 0;
      font-size: 0.95rem;
      color: #4b5563;
    }

    .steps {
      display: grid;
      gap: 1.25rem;
      max-width: 700px;
      margin: 0 auto;
    }

    .step {
      display: flex;
      align-items: flex-start;
      gap: 1rem;
      background-color: #ffffff;
      padding: 1.1rem 1.3rem;
      border-radius: 0.75rem;
      box-shadow: 0 8px 20px rgba(15, 23, 42, 0.06);
    }

    .step-number {
      width: 32px;
      height: 32px;
      border-radius: 999px;
      background-color: #2563eb;
      color: #ffffff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-size: 0.95rem;
      flex-shrink: 0;
    }

    .step h3 {
      margin: 0 0 0.2rem;
      font-size: 1.05rem;
    }

    .step p {
      margin: 0;
      font-size: 0.95rem;
      color: #4b5563;
    }

    .order-box {
      display: grid;
      gap: 2rem;
      align-items: flex-start;
    }

    .order-box h2 {
      text-align: left;
    }

    .bullet-list {
      padding-left: 1.1rem;
      margin-top: 0.75rem;
      margin-bottom: 0.75rem;
    }

    .bullet-list li {
      margin-bottom: 0.25rem;
      font-size: 0.95rem;
    }

    .disclaimer {
      font-size: 0.85rem;
      color: #6b7280;
      margin-top: 0.5rem;
    }

    .order-form {
      background-color: #ffffff;
      padding: 1.5rem;
      border-radius: 0.75rem;
      box-shadow: 0 8px 24px rgba(15, 23, 42, 0.08);
    }

    .order-form h3 {
      margin-top: 0;
      margin-bottom: 1rem;
      font-size: 1.2rem;
    }

    .order-form label {
      display: block;
      margin-bottom: 0.75rem;
      font-size: 0.9rem;
    }

    .order-form input,
    .order-form textarea,
    .order-form select {
      width: 100%;
      margin-top: 0.25rem;
      padding: 0.5rem 0.6rem;
      border-radius: 0.4rem;
      border: 1px solid #d1d5db;
      font: inherit;
    }

    .order-form input:focus,
    .order-form textarea:focus,
    .order-form select:focus {
      outline: none;
      border-color: #2563eb;
      box-shadow: 0 0 0 1px rgba(37, 99, 235, 0.25);
    }

    .btn-full {
      width: 100%;
      margin-top: 0.5rem;
      border: none;
      cursor: pointer;
    }

    .small-text {
      font-size: 0.8rem;
      color: #6b7280;
      margin-top: 0.5rem;
      text-align: center;
    }

    .faq-item {
      background-color: #ffffff;
      margin-bottom: 0.75rem;
      padding: 1rem 1.2rem;
      border-radius: 0.6rem;
      box-shadow: 0 5px 16px rgba(15, 23, 42, 0.06);
    }

    .faq-item h3 {
      margin: 0 0 0.3rem;
      font-size: 1.05rem;
    }

    .faq-item p {
      margin: 0;
      font-size: 0.95rem;
      color: #4b5563;
    }

    .footer {
      background-color: #111827;
      color: #9ca3af;
      padding: 1.5rem 0;
      font-size: 0.85rem;
    }

    .footer-inner {
      text-align: center;
    }

    .footer-legal {
      margin-top: 0.25rem;
    }

    .qr-section {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
    }

    .qr-box {
      background-color: #ffffff;
      padding: 1rem 1.5rem;
      border-radius: 0.75rem;
      box-shadow: 0 8px 20px rgba(15, 23, 42, 0.08);
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    #qrcode canvas,
    #qrcode img {
      width: 140px;
      height: 140px;
    }

    /* Responsive styles */
    @media (min-width: 720px) {
      .hero-grid {
        grid-template-columns: 3fr 2fr;
      }

      .grid-3 {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }

      .order-box {
        grid-template-columns: minmax(0, 1.3fr) minmax(0, 1fr);
      }

      .footer-inner {
        text-align: left;
      }
    }

    @media (max-width: 640px) {
      .nav {
        display: none;
      }

      .hero {
        padding-top: 3rem;
      }

      .header {
        position: static;
      }

      .qr-section {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>
  <header class="header">
    <div class="container nav-container">
      <div class="logo">EasyStream Stick</div>
      <nav class="nav">
        <a href="#features">Features</a>
        <a href="#how-it-works">How It Works</a>
        <a href="#faq">FAQ</a>
        <a href="#order" class="btn-primary">Order Now</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="container hero-grid">
      <div class="hero-text">
        <h1>Turn Your TV into a Smart Streaming Hub</h1>
        <p>
          Plug‑and‑play Android TV stick with popular <strong>free</strong> streaming apps pre‑installed,
          plus step‑by‑step guidance so you can sign in with your own subscriptions.
        </p>
        <a href="#order" class="btn-primary hero-cta">Get Your Stick</a>
        <p class="hero-note">
          No pirated content. You use your own Netflix, Hulu, and other paid accounts.
        </p>
      </div>
      <div class="hero-image">
        <div class="device-card">
          <div class="device-shape"></div>
          <p>HD Streaming · Wi‑Fi · Remote Included</p>
        </div>
      </div>
    </div>
  </section>

  <section id="features" class="section">
    <div class="container">
      <h2>What You Get</h2>
      <div class="grid-3">
        <div class="card">
          <h3>Ready in Minutes</h3>
          <p>We set up the stick so you just plug it into your TV and connect to Wi‑Fi.</p>
        </div>
        <div class="card">
          <h3>Free Streaming Apps</h3>
          <p>
            Pre‑installed legal apps like Pluto TV, Tubi, Freevee, YouTube,
            and other free‑to‑watch channels (availability may vary by region).
          </p>
        </div>
        <div class="card">
          <h3>Guided Setup for Your Subscriptions</h3>
          <p>
            Clear instructions to sign in with your own Netflix, Hulu, Disney+, and other
            paid services. You stay in control of your accounts.
          </p>
        </div>
      </div>
    </div>
  </section>

  <section id="how-it-works" class="section section-alt">
    <div class="container">
      <h2>How It Works</h2>
      <div class="steps">
        <div class="step">
          <span class="step-number">1</span>
          <div>
            <h3>Order Your Stick</h3>
            <p>Place your order and we prepare an Android TV stick with popular legal apps installed.</p>
          </div>
        </div>
        <div class="step">
          <span class="step-number">2</span>
          <div>
            <h3>Plug In & Connect</h3>
            <p>Connect the stick to your TV’s HDMI port and your home Wi‑Fi network.</p>
          </div>
        </div>
        <div class="step">
          <span class="step-number">3</span>
          <div>
            <h3>Sign In to Your Apps</h3>
            <p>Use our quick‑start guide to log in to your own streaming subscriptions and start watching.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="order" class="section">
    <div class="container order-box">
      <div>
        <h2>Order Your EasyStream Stick</h2>
        <p>
          One‑time purchase of $250 for the device, pre‑installation of free apps, and a 60‑day
          support period for basic setup questions.
        </p>
        <ul class="bullet-list">
          <li>Android TV stick with remote</li>
          <li>Legal free apps pre‑installed</li>
          <li>Printed quick‑start guide</li>
          <li>Email/phone support for 60 days</li>
        </ul>
        <p class="disclaimer">
          We do not sell or share streaming accounts. You must have your own valid
          subscriptions for paid services.
        </p>
      </div>
      <form class="order-form">
        <h3>Secure Order Form</h3>
        <label>
          Full Name
          <input type="text" name="name" required />
        </label>
        <label>
          Email
          <input type="email" name="email" required />
        </label>
        <label>
          Shipping Address
          <textarea name="address" rows="3" required></textarea>
        </label>
        <label>
          Quantity
          <select name="quantity">
            <option value="1">1 Stick</option>
            <option value="2">2 Sticks</option>
            <option value="3">3 Sticks</option>
          </select>
        </label>
        <!-- Replace this with your real payment/processing integration -->
        <button type="submit" class="btn-primary btn-full">
          Place Order ($250)
        </button>
        <p class="small-text">You will be contacted by email to complete payment.</p>
      </form>
    </div>
  </section>

  <section class="section section-alt">
    <div class="container qr-section">
      <div>
        <h2>Scan to Visit This Page</h2>
        <p>
          Point your phone camera at this QR code to open this order page directly in your browser.
        </p>
      </div>
      <div class="qr-box">
        <div id="qrcode"></div>
      </div>
    </div>
  </section>

  <section id="faq" class="section section-alt">
    <div class="container">
      <h2>Frequently Asked Questions</h2>

      <div class="faq-item">
        <h3>Does this include free Netflix, Hulu, or other paid services?</h3>
        <p>
          No. This device does not include free access to any paid streaming service.
          You must sign in with your own active subscriptions and follow their terms.
        </p>
      </div>

      <div class="faq-item">
        <h3>Is this legal?</h3>
        <p>
          Yes. We only install legal free apps and provide setup guidance.
          We do not provide pirated content or any way to bypass subscriptions.
        </p>
      </div>

      <div class="faq-item">
        <h3>Can I still add other apps?</h3>
        <p>
          Yes. You can install more apps yourself from the official app store on the device.
        </p>
      </div>
    </div>
  </section>

  <footer class="footer">
    <div class="container footer-inner">
      <p>&copy; <span id="year"></span> EasyStream Stick. All rights reserved.</p>
      <p class="footer-legal">
        EasyStream Stick is not affiliated with Netflix, Hulu, Disney+, or any other streaming provider.
        All trademarks belong to their respective owners.
      </p>
    </div>
  </footer>

  <script>
    // Set current year in footer
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>

  <!-- QRCode.js library from CDN -->
  <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>

  <script>
    // Generate a QR code that points to your page URL
    // TODO: change this to your real live URL when you host the site
    var qr = new QRCode(document.getElementById("qrcode"), {
      text: window.location.href, // or "https://yourdomain.com"
      width: 140,
      height: 140,
      colorDark: "#111827",
      colorLight: "#ffffff",
      correctLevel: QRCode.CorrectLevel.H
    });
  </script>
</body>
</html>
