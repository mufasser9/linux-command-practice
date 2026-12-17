<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Landing Page</title>
  <!-- Google Fonts: Roboto -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,300;0,400;0,700;0,900;1,300&display=swap" rel="stylesheet">
  <style>
    /* Global Reset & Typography */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Roboto', sans-serif;
      line-height: 1.4;
    }

    /* Reusable Container for Centered Content */
    .container {
      max-width: 1000px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Header & Hero Section */
    .hero-wrapper {
      background-color: #1F2937;
      color: #F9FAF8;
      padding-bottom: 100px;
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 0 80px;
    }

    .logo {
      font-size: 24px;
      font-weight: 700;
      color: #F9FAF8;
    }

    .nav-links {
      display: flex;
      gap: 24px;
    }

    .nav-links a {
      text-decoration: none;
      font-size: 18px;
      color: #E5E7EB;
    }

    .nav-links a:hover {
      text-decoration: underline;
    }

    .hero {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 48px;
    }

    .hero-text {
      flex: 1;
    }

    .hero-text h1 {
      font-size: 48px;
      font-weight: 900;
      color: #F9FAF8;
      line-height: 1.1;
      margin-bottom: 12px;
    }

    .hero-text p {
      font-size: 18px;
      color: #E5E7EB;
      margin-bottom: 18px;
    }

    .hero-image {
      flex: 1;
      background-color: #6D747D;
      color: #E5E7EB;
      height: 240px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      text-align: center;
    }

    /* Buttons */
    .btn-primary {
      background-color: #3882F6;
      color: #F9FAF8;
      border: none;
      border-radius: 8px;
      padding: 10px 32px;
      font-size: 18px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-outline {
      background-color: transparent;
      color: #F9FAF8;
      border: 2px solid #F9FAF8;
      border-radius: 8px;
      padding: 8px 32px;
      font-size: 18px;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }

    .btn-primary:hover,
    .btn-outline:hover {
      opacity: 0.9;
    }

    /* Information Section */
    .info-section {
      padding: 60px 0 100px;
      text-align: center;
    }

    .info-section h2 {
      font-size: 36px;
      font-weight: 900;
      color: #1F2937;
      margin-bottom: 48px;
    }

    .info-cards {
      display: flex;
      justify-content: center;
      gap: 48px;
      flex-wrap: wrap;
    }

    .card {
      width: 160px;
    }

    .card-box {
      width: 160px;
      height: 160px;
      border: 4px solid #3882F6;
      border-radius: 16px;
      margin-bottom: 10px;
    }

    .card p {
      font-size: 15px;
      color: #4B5563;
    }

    /* Quote Section */
    .quote-section {
      background-color: #E5E7EB;
      padding: 100px 0;
    }

    .quote-container {
      max-width: 820px;
    }

    .quote-text {
      font-size: 36px;
      font-weight: 300;
      font-style: italic;
      color: #1F2937;
      margin-bottom: 16px;
    }

    .quote-author {
      font-size: 24px;
      font-weight: 700;
      color: #1F2937;
      text-align: right;
      padding-right: 32px;
    }

    /* Call to Action Section */
    .cta-section {
      padding: 80px 0;
    }

    .cta-box {
      background-color: #3882F6;
      color: #F9FAF8;
      border-radius: 10px;
      padding: 48px 96px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
    }

    .cta-text h3 {
      font-size: 24px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .cta-text p {
      font-size: 18px;
      color: #E5E7EB;
    }

    /* Footer */
    .footer {
      background-color: #1F2937;
      color: #E5E7EB;
      text-align: center;
      padding: 36px 24px;
      font-size: 16px;
    }

    /* Basic Mobile Responsiveness */
    @media (max-width: 768px) {
      .hero,
      .cta-box {
        flex-direction: column;
        text-align: center;
      }

      .hero-image {
        width: 100%;
      }

      .cta-box {
        padding: 36px 24px;
      }
    }
  </style>
</head>
<body>

  <!-- Header & Hero Section -->
  <div class="hero-wrapper">
    <div class="container">
      <header class="header">
        <div class="logo">Header Logo</div>
        <nav class="nav-links">
          <a href="#">header link one</a>
          <a href="#">header link two</a>
          <a href="#">header link three</a>
        </nav>
      </header>

      <section class="hero">
        <div class="hero-text">
          <h1>This website is awesome</h1>
          <p>This website has some subtext that goes here under the main title. It's a smaller font and the color is lower contrast</p>
          <button class="btn-primary">Sign up</button>
        </div>
        <div class="hero-image">
          this is a placeholder for an image
        </div>
      </section>
    </div>
  </div>

  <!-- Information Section -->
  <section class="info-section">
    <div class="container">
      <h2>Some random information.</h2>
      <div class="info-cards">
        <div class="card">
          <div class="card-box"></div>
          <p>this is some subtext under an illustration or image</p>
        </div>
        <div class="card">
          <div class="card-box"></div>
          <p>this is some subtext under an illustration or image</p>
        </div>
        <div class="card">
          <div class="card-box"></div>
          <p>this is some subtext under an illustration or image</p>
        </div>
        <div class="card">
          <div class="card-box"></div>
          <p>this is some subtext under an illustration or image</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Quote Section -->
  <section class="quote-section">
    <div class="container quote-container">
      <p class="quote-text">
        This is an inspiring quote, or a testimonial from a customer. Maybe it's just filling up space, or maybe people will actually read it. Who knows? All I know is that it looks nice.
      </p>
      <p class="quote-author">-Thor, God of Thunder</p>
    </div>
  </section>

  <!-- Call to Action Section -->
  <section class="cta-section">
    <div class="container">
      <div class="cta-box">
        <div class="cta-text">
          <h3>Call to action! It's time!</h3>
          <p>Sign up for our product by clicking that button right over there!</p>
        </div>
        <button class="btn-outline">Sign up</button>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="footer">
    <p>Copyright © The Odin Project 2021</p>
  </footer>

</body>
</html>
