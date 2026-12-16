# Portfolio
Portfolio of the HunaniDigitals
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HunaniDigitals | Shopify, Marketing & Automation Experts</title>
<meta name="description" content="HunaniDigitals offers Shopify store design & management, digital marketing, pixel integration, data entry, automation software development and more business solutions.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;800&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --gold:#D4AF37;
    --gold-light:#F1D675;
    --gold-dark:#A8862A;
    --black:#0A0A0A;
    --black-2:#121212;
    --black-3:#1B1B1B;
    --white:#FFFFFF;
    --muted:#B5B5B5;
    --radius:16px;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{font-family:'Inter',sans-serif;background:var(--black);color:var(--white);line-height:1.7;overflow-x:hidden}
  h1,h2,h3{font-family:'Playfair Display',serif;line-height:1.2}
  a{text-decoration:none;color:inherit}
  ul{list-style:none}
  .container{width:min(1180px,92%);margin:auto}
  .gold-text{background:linear-gradient(135deg,var(--gold-light),var(--gold),var(--gold-dark));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}

  /* Buttons */
  .btn{display:inline-flex;align-items:center;gap:.6rem;padding:.95rem 2rem;border-radius:50px;font-weight:600;font-size:.95rem;border:2px solid var(--gold);cursor:pointer;transition:.3s;font-family:inherit}
  .btn-gold{background:linear-gradient(135deg,var(--gold-light),var(--gold),var(--gold-dark));color:var(--black);box-shadow:0 8px 25px rgba(212,175,55,.25)}
  .btn-gold:hover{transform:translateY(-3px);box-shadow:0 12px 32px rgba(212,175,55,.45)}
  .btn-outline{background:transparent;color:var(--white)}
  .btn-outline:hover{background:var(--gold);color:var(--black);transform:translateY(-3px)}

  /* Navbar */
  header{position:fixed;top:0;left:0;width:100%;z-index:1000;transition:.3s;padding:1.2rem 0}
  header.scrolled{background:rgba(10,10,10,.92);backdrop-filter:blur(12px);padding:.75rem 0;border-bottom:1px solid rgba(212,175,55,.2)}
  .nav{display:flex;justify-content:space-between;align-items:center}
  .logo{font-family:'Playfair Display',serif;font-size:1.6rem;font-weight:800;letter-spacing:.5px}
  .logo span{color:var(--gold)}
  .nav-links{display:flex;gap:2rem;align-items:center}
  .nav-links a{font-size:.92rem;font-weight:500;position:relative;transition:.3s}
  .nav-links a:not(.btn)::after{content:'';position:absolute;left:0;bottom:-5px;width:0;height:2px;background:var(--gold);transition:.3s}
  .nav-links a:not(.btn):hover{color:var(--gold)}
  .nav-links a:not(.btn):hover::after{width:100%}
  .nav-links .btn{padding:.6rem 1.4rem;font-size:.85rem}
  .burger{display:none;background:none;border:none;cursor:pointer;width:30px;height:22px;position:relative}
  .burger span{position:absolute;left:0;width:100%;height:2px;background:var(--gold);transition:.3s}
  .burger span:nth-child(1){top:0}.burger span:nth-child(2){top:10px}.burger span:nth-child(3){top:20px}
  .burger.open span:nth-child(1){transform:rotate(45deg);top:10px}
  .burger.open span:nth-child(2){opacity:0}
  .burger.open span:nth-child(3){transform:rotate(-45deg);top:10px}

  /* Hero */
  .hero{min-height:100vh;display:flex;align-items:center;position:relative;padding:8rem 0 5rem;
    background:radial-gradient(circle at 80% 20%,rgba(212,175,55,.18),transparent 45%),radial-gradient(circle at 10% 90%,rgba(212,175,55,.1),transparent 40%),var(--black)}
  .hero::before{content:'';position:absolute;inset:0;background-image:linear-gradient(rgba(212,175,55,.05) 1px,transparent 1px),linear-gradient(90deg,rgba(212,175,55,.05) 1px,transparent 1px);background-size:60px 60px;mask-image:radial-gradient(circle at center,#000 20%,transparent 75%);-webkit-mask-image:radial-gradient(circle at center,#000 20%,transparent 75%)}
  .hero-inner{position:relative;display:grid;grid-template-columns:1.15fr .85fr;gap:3rem;align-items:center}
  .badge{display:inline-block;padding:.4rem 1.1rem;border:1px solid var(--gold);border-radius:50px;color:var(--gold);font-size:.8rem;letter-spacing:2px;text-transform:uppercase;margin-bottom:1.5rem}
  .hero h1{font-size:clamp(2.4rem,5.5vw,4.2rem);font-weight:800;margin-bottom:1.3rem}
  .hero p{color:var(--muted);font-size:1.1rem;max-width:560px;margin-bottom:2.2rem}
  .hero-btns{display:flex;gap:1rem;flex-wrap:wrap}
  .hero-card{background:linear-gradient(145deg,var(--black-3),var(--black-2));border:1px solid rgba(212,175,55,.35);border-radius:24px;padding:2.2rem;position:relative;box-shadow:0 25px 60px rgba(0,0,0,.6),0 0 40px rgba(212,175,55,.08);animation:float 6s ease-in-out infinite}
  .hero-card::before{content:'';position:absolute;top:-2px;left:30px;right:30px;height:3px;background:linear-gradient(90deg,transparent,var(--gold),transparent)}
  .hero-card h3{font-size:1.2rem;margin-bottom:1.3rem;color:var(--gold)}
  .hero-card li{display:flex;gap:.8rem;padding:.65rem 0;border-bottom:1px solid rgba(255,255,255,.07);font-size:.95rem}
  .hero-card li:last-child{border:none}
  .hero-card li::before{content:'✦';color:var(--gold)}
  @keyframes float{50%{transform:translateY(-14px)}}

  /* Sections */
  section{padding:6rem 0}
  .section-head{text-align:center;max-width:680px;margin:0 auto 3.5rem}
  .section-head .tag{color:var(--gold);letter-spacing:3px;text-transform:uppercase;font-size:.8rem;font-weight:600}
  .section-head h2{font-size:clamp(2rem,4vw,2.9rem);margin:.6rem 0 1rem}
  .section-head p{color:var(--muted)}
  .divider{width:70px;height:3px;background:linear-gradient(90deg,var(--gold-light),var(--gold-dark));margin:1rem auto 0;border-radius:3px}

  /* Services */
  #services{background:var(--black-2)}
  .grid-3{display:grid;grid-template-columns:repeat(auto-fit,minmax(285px,1fr));gap:1.7rem}
  .card{background:var(--black-3);border:1px solid rgba(255,255,255,.07);border-radius:var(--radius);padding:2.2rem 1.9rem;transition:.4s;position:relative;overflow:hidden}
  .card::after{content:'';position:absolute;left:0;bottom:0;width:100%;height:3px;background:linear-gradient(90deg,var(--gold-light),var(--gold-dark));transform:scaleX(0);transform-origin:left;transition:.4s}
  .card:hover{transform:translateY(-10px);border-color:rgba(212,175,55,.5);box-shadow:0 20px 45px rgba(212,175,55,.12)}
  .card:hover::after{transform:scaleX(1)}
  .icon{width:62px;height:62px;border-radius:16px;background:rgba(212,175,55,.1);border:1px solid rgba(212,175,55,.35);display:grid;place-items:center;font-size:1.7rem;margin-bottom:1.4rem}
  .card h3{font-size:1.25rem;margin-bottom:.7rem}
  .card p{color:var(--muted);font-size:.95rem}

  /* Why us */
  .why{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center}
  .why h2{font-size:clamp(2rem,4vw,2.8rem);margin:.6rem 0 1.2rem}
  .why>div:first-child p{color:var(--muted);margin-bottom:1.6rem}
  .check li{display:flex;gap:.9rem;margin-bottom:1rem;align-items:flex-start}
  .check li span{flex:none;width:26px;height:26px;border-radius:50%;background:var(--gold);color:var(--black);display:grid;place-items:center;font-size:.8rem;font-weight:700;margin-top:3px}
  .stats{display:grid;grid-template-columns:1fr 1fr;gap:1.3rem}
  .stat{background:var(--white);color:var(--black);border-radius:var(--radius);padding:2rem 1.2rem;text-align:center;transition:.3s}
  .stat:nth-child(2),.stat:nth-child(3){background:var(--black-3);color:var(--white);border:1px solid rgba(212,175,55,.4)}
  .stat:hover{transform:scale(1.05)}
  .stat b{display:block;font-family:'Playfair Display',serif;font-size:2.2rem;color:var(--gold-dark)}
  .stat:nth-child(2) b,.stat:nth-child(3) b{color:var(--gold)}
  .stat small{font-size:.85rem;opacity:.8}

  /* Process */
  #process{background:var(--black-2)}
  .steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:1.5rem;counter-reset:s}
  .step{text-align:center;padding:2rem 1.3rem;border:1px dashed rgba(212,175,55,.4);border-radius:var(--radius);counter-increment:s;transition:.3s}
  .step:hover{background:rgba(212,175,55,.06);border-style:solid}
  .step::before{content:'0' counter(s);display:block;font-family:'Playfair Display',serif;font-size:2.6rem;font-weight:800;color:var(--gold);margin-bottom:.5rem}
  .step h3{font-size:1.15rem;margin-bottom:.5rem}
  .step p{color:var(--muted);font-size:.9rem}

  /* Portfolio */
  .work{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:1.7rem}
  .work-item{border-radius:var(--radius);overflow:hidden;border:1px solid rgba(255,255,255,.08);background:var(--black-3);transition:.4s}
  .work-item:hover{transform:translateY(-8px);border-color:var(--gold)}
  .work-img{height:200px;display:grid;place-items:center;font-size:3.5rem;background:linear-gradient(135deg,#1c1c1c,#050505);position:relative}
  .work-img::after{content:'';position:absolute;inset:0;background:radial-gradient(circle at 70% 30%,rgba(212,175,55,.25),transparent 60%)}
  .work-img span{position:relative;z-index:1}
  .work-body{padding:1.5rem}
  .work-body small{color:var(--gold);letter-spacing:2px;text-transform:uppercase;font-size:.72rem;font-weight:600}
  .work-body h3{font-size:1.2rem;margin:.3rem 0 .5rem}
  .work-body p{color:var(--muted);font-size:.9rem}

  /* About */
  #about{background:var(--white);color:var(--black)}
  #about .section-head p,#about .about-text p{color:#444}
  .about{display:grid;grid-template-columns:.8fr 1.2fr;gap:4rem;align-items:center}
  .avatar{aspect-ratio:1/1;max-width:380px;margin:auto;width:100%;border-radius:28px;background:linear-gradient(145deg,var(--black),#222);display:grid;place-items:center;position:relative;border:3px solid var(--gold);box-shadow:20px 20px 0 var(--gold)}
  .avatar span{font-family:'Playfair Display',serif;font-size:6rem;font-weight:800}
  .about-text .tag{color:var(--gold-dark);letter-spacing:3px;text-transform:uppercase;font-size:.8rem;font-weight:600}
  .about-text h2{font-size:clamp(2rem,4vw,2.8rem);margin:.5rem 0 .3rem}
  .about-text h4{color:var(--gold-dark);margin-bottom:1.2rem;font-weight:600}
  .about-text p{margin-bottom:1rem}
  .skills{display:flex;flex-wrap:wrap;gap:.6rem;margin-top:1.3rem}
  .skills span{background:var(--black);color:var(--gold);padding:.45rem 1.1rem;border-radius:50px;font-size:.82rem;font-weight:500}

  /* Contact */
  #contact{background:radial-gradient(circle at 20% 20%,rgba(212,175,55,.15),transparent 50%),var(--black)}
  .contact{display:grid;grid-template-columns:1fr 1.1fr;gap:3rem}
  .contact-info h3{font-size:1.7rem;margin-bottom:1rem}
  .contact-info>p{color:var(--muted);margin-bottom:2rem}
  .c-item{display:flex;align-items:center;gap:1.2rem;padding:1.2rem 1.4rem;border:1px solid rgba(212,175,55,.3);border-radius:var(--radius);margin-bottom:1rem;transition:.3s;background:var(--black-3)}
  .c-item:hover{border-color:var(--gold);transform:translateX(8px)}
  .c-item .ic{width:50px;height:50px;border-radius:50%;background:var(--gold);color:var(--black);display:grid;place-items:center;font-size:1.3rem;flex:none}
  .c-item small{color:var(--muted);display:block;font-size:.78rem}
  .c-item b{font-weight:600;word-break:break-all}
  form{background:var(--black-3);padding:2.4rem;border-radius:20px;border:1px solid rgba(212,175,55,.3)}
  form h3{margin-bottom:1.4rem;font-size:1.4rem}
  .field{margin-bottom:1.1rem}
  .field label{display:block;font-size:.85rem;margin-bottom:.4rem;color:var(--gold)}
  .field input,.field select,.field textarea{width:100%;padding:.9rem 1.1rem;background:var(--black);border:1px solid rgba(255,255,255,.15);border-radius:10px;color:var(--white);font-family:inherit;font-size:.95rem;transition:.3s}
  .field input:focus,.field select:focus,.field textarea:focus{outline:none;border-color:var(--gold);box-shadow:0 0 0 3px rgba(212,175,55,.2)}
  .field textarea{resize:vertical;min-height:120px}
  .form-btns{display:flex;gap:.8rem;flex-wrap:wrap;margin-top:1.4rem}
  .form-btns .btn{flex:1;justify-content:center;min-width:170px}

  /* Footer */
  footer{background:#000;border-top:1px solid rgba(212,175,55,.3);padding:2.5rem 0;text-align:center}
  footer p{color:var(--muted);font-size:.9rem}
  footer .logo{margin-bottom:.6rem;display:block}
  .socials{margin:1rem 0;display:flex;gap:1rem;justify-content:center}
  .socials a{padding:.5rem 1.2rem;border:1px solid var(--gold);border-radius:50px;font-size:.85rem;transition:.3s}
  .socials a:hover{background:var(--gold);color:var(--black)}

  /* Floating WhatsApp */
  .wa-float{position:fixed;right:22px;bottom:22px;z-index:999;width:62px;height:62px;border-radius:50%;background:linear-gradient(135deg,var(--gold-light),var(--gold-dark));display:grid;place-items:center;color:var(--black);box-shadow:0 8px 28px rgba(212,175,55,.55);animation:pulse 2s infinite;transition:.3s}
  .wa-float:hover{transform:scale(1.12)}
  .wa-float svg{width:32px;height:32px;fill:var(--black)}
  @keyframes pulse{0%{box-shadow:0 0 0 0 rgba(212,175,55,.6)}70%{box-shadow:0 0 0 20px rgba(212,175,55,0)}100%{box-shadow:0 0 0 0 rgba(212,175,55,0)}}

  /* Reveal */
  .reveal{opacity:0;transform:translateY(40px);transition:1s cubic-bezier(.2,.7,.2,1)}
  .reveal.show{opacity:1;transform:none}

  /* Responsive */
  @media(max-width:900px){
    .hero-inner,.why,.about,.contact{grid-template-columns:1fr}
    .hero-card{max-width:460px}
    .burger{display:block}
    .nav-links{position:fixed;top:0;right:-100%;width:75%;max-width:320px;height:100vh;background:var(--black-2);flex-direction:column;justify-content:center;gap:2rem;transition:.4s;border-left:1px solid rgba(212,175,55,.3)}
    .nav-links.open{right:0}
    section{padding:4.5rem 0}
    .avatar{box-shadow:12px 12px 0 var(--gold)}
  }
</style>
</head>
<body>

<!-- HEADER -->
<header id="header">
  <div class="container nav">
    <a href="#home" class="logo">Hunani<span>Digitals</span></a>
    <nav class="nav-links" id="navLinks">
      <a href="#home">Home</a>
      <a href="#services">Services</a>
      <a href="#why">Why Us</a>
      <a href="#process">Process</a>
      <a href="#work">Work</a>
      <a href="#about">About</a>
      <a href="https://wa.me/923248386470?text=Hello%20HunaniDigitals%2C%20I%20want%20to%20discuss%20a%20project." target="_blank" rel="noopener" class="btn btn-gold">Hire Me</a>
    </nav>
    <button class="burger" id="burger" aria-label="Menu"><span></span><span></span><span></span></button>
  </div>
</header>

<!-- HERO -->
<section class="hero" id="home">
  <div class="container hero-inner">
    <div class="reveal">
      <span class="badge">Digital Growth Agency</span>
      <h1>We Build <span class="gold-text">Digital Success</span> For Your Business</h1>
      <p>HunaniDigitals delivers high-converting Shopify stores, data-driven marketing, smart automation and reliable business solutions — everything you need to launch, manage and scale online.</p>
      <div class="hero-btns">
        <a href="https://wa.me/923248386470?text=Hello%20HunaniDigitals%2C%20I%20want%20to%20discuss%20a%20project." target="_blank" rel="noopener" class="btn btn-gold">💬 Chat on WhatsApp</a>
        <a href="#services" class="btn btn-outline">Explore Services →</a>
      </div>
    </div>
    <div class="hero-card reveal">
      <h3>What We Do Best</h3>
      <ul>
        <li>Shopify Store Design &amp; Development</li>
        <li>Shopify Store Management</li>
        <li>Digital Marketing &amp; Ads</li>
        <li>Pixel &amp; Tracking Integration</li>
        <li>Automation Software Development</li>
        <li>Data Entry &amp; Business Support</li>
      </ul>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section id="services">
  <div class="container">
    <div class="section-head reveal">
      <span class="tag">Our Services</span>
      <h2>Solutions That <span class="gold-text">Grow Your Brand</span></h2>
      <p>From building your store to marketing it and automating the busywork, we handle it all under one roof.</p>
      <div class="divider"></div>
    </div>
    <div class="grid-3">
      <div class="card reveal"><div class="icon">🛍️</div><h3>Shopify Store Design</h3><p>Modern, mobile-first and conversion-focused Shopify stores with custom themes, clean layouts and smooth checkout experiences.</p></div>
      <div class="card reveal"><div class="icon">⚙️</div><h3>Shopify Store Management</h3><p>Product uploads, collections, apps, speed optimization, order workflows and ongoing maintenance so you can focus on selling.</p></div>
      <div class="card reveal"><div class="icon">📈</div><h3>Digital Marketing</h3><p>Social media and paid ad campaigns, audience targeting and strategies built to bring traffic that actually converts.</p></div>
      <div class="card reveal"><div class="icon">🎯</div><h3>Pixel Integration</h3><p>Facebook/Meta, TikTok, Google and other pixel setups with event tracking for accurate data and smarter retargeting.</p></div>
      <div class="card reveal"><div class="icon">🤖</div><h3>Automation Software</h3><p>Custom tools and scripts that automate repetitive tasks, save hours of manual work and reduce errors.</p></div>
      <div class="card reveal"><div class="icon">⌨️</div><h3>Data Entry</h3><p>Accurate, fast and confidential data entry, cleaning and organization for products, leads, spreadsheets and databases.</p></div>
      <div class="card reveal"><div class="icon">💼</div><h3>Business Solutions</h3><p>Have a different need? We create tailored digital solutions to match your goals, workflow and budget.</p></div>
    </div>
  </div>
</section>

<!-- WHY US -->
<section id="why">
  <div class="container why">
    <div class="reveal">
      <span class="tag" style="color:var(--gold);letter-spacing:3px;text-transform:uppercase;font-size:.8rem;font-weight:600">Why HunaniDigitals</span>
      <h2>Quality, Speed &amp; <span class="gold-text">Real Results</span></h2>
      <p>We combine technical skill with business thinking, so every project is built to support your growth — not just look good.</p>
      <ul class="check">
        <li><span>✓</span><div><b>Professional Quality</b><br><small style="color:var(--muted)">Clean design and well-tested work on every project.</small></div></li>
        <li><span>✓</span><div><b>Fast Delivery</b><br><small style="color:var(--muted)">Clear timelines and on-time delivery.</small></div></li>
        <li><span>✓</span><div><b>Direct Communication</b><br><small style="color:var(--muted)">Talk directly with the founder, no middlemen.</small></div></li>
        <li><span>✓</span><div><b>Affordable Pricing</b><br><small style="color:var(--muted)">Premium service with flexible packages.</small></div></li>
      </ul>
    </div>
    <div class="stats reveal">
      <div class="stat"><b>7+</b><small>Core Services</small></div>
      <div class="stat"><b>24/7</b><small>WhatsApp Support</small></div>
      <div class="stat"><b>100%</b><small>Commitment</small></div>
      <div class="stat"><b>1:1</b><small>Personal Attention</small></div>
    </div>
  </div>
</section>

<!-- PROCESS -->
<section id="process">
  <div class="container">
    <div class="section-head reveal">
      <span class="tag">How We Work</span>
      <h2>A Simple <span class="gold-text">4-Step Process</span></h2>
      <div class="divider"></div>
    </div>
    <div class="steps">
      <div class="step reveal"><h3>Discuss</h3><p>Tell us your goals, ideas and requirements over WhatsApp or email.</p></div>
      <div class="step reveal"><h3>Plan</h3><p>We prepare a clear plan, timeline and quotation for your project.</p></div>
      <div class="step reveal"><h3>Build</h3><p>We design, develop and set up everything with regular updates.</p></div>
      <div class="step reveal"><h3>Launch &amp; Support</h3><p>We go live together and stay available for ongoing support.</p></div>
    </div>
  </div>
</section>

<!-- WORK -->
<section id="work">
  <div class="container">
    <div class="section-head reveal">
      <span class="tag">Portfolio</span>
      <h2>Featured <span class="gold-text">Work Areas</span></h2>
      <p>A look at the kind of projects we deliver. Ask us on WhatsApp for live examples and case studies.</p>
      <div class="divider"></div>
    </div>
    <div class="work">
      <!-- Replace the emoji blocks with real screenshots: <img src="your-image.jpg" alt="Project"> -->
      <div class="work-item reveal"><div class="work-img"><span>🛒</span></div><div class="work-body"><small>Shopify</small><h3>E-Commerce Store Builds</h3><p>Custom, high-converting stores with premium design and smooth UX.</p></div></div>
      <div class="work-item reveal"><div class="work-img"><span>📊</span></div><div class="work-body"><small>Marketing</small><h3>Ad Campaigns &amp; Tracking</h3><p>Campaigns backed by proper pixel setup and clear performance data.</p></div></div>
      <div class="work-item reveal"><div class="work-img"><span>🧠</span></div><div class="work-body"><small>Automation</small><h3>Custom Automation Tools</h3><p>Software that removes repetitive work and speeds up operations.</p></div></div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="container about">
    <div class="reveal"><div class="avatar"><span class="gold-text">AS</span></div></div>
    <div class="about-text reveal">
      <span class="tag">About The Founder</span>
      <h2>Abdul Samad Hunani</h2>
      <h4>Founder, HunaniDigitals</h4>
      <p>HunaniDigitals was created with one mission: to help businesses succeed online with reliable, professional and affordable digital services.</p>
      <p>From designing and managing Shopify stores to running marketing campaigns, integrating tracking pixels and building automation software, I work closely with every client to turn ideas into results that last.</p>
      <div class="skills">
        <span>Shopify</span><span>Digital Marketing</span><span>Pixel Tracking</span><span>Automation</span><span>Data Entry</span><span>Business Solutions</span>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="container">
    <div class="section-head reveal">
      <span class="tag">Contact</span>
      <h2>Let's Build Something <span class="gold-text">Great Together</span></h2>
      <p>Ready to start? Reach out and get a free consultation for your project.</p>
      <div class="divider"></div>
    </div>
    <div class="contact">
      <div class="contact-info reveal">
        <h3>Get In Touch</h3>
        <p>Message us anytime. We usually reply quickly.</p>
        <a class="c-item" href="https://wa.me/923248386470?text=Hello%20HunaniDigitals%2C%20I%20want%20to%20discuss%20a%20project." target="_blank" rel="noopener">
          <div class="ic">💬</div><div><small>WhatsApp</small><b>+92 324 8386470</b></div>
        </a>
        <a class="c-item" href="mailto:hunanidigitals@gmail.com">
          <div class="ic">✉️</div><div><small>Email</small><b>hunanidigitals@gmail.com</b></div>
        </a>
        <div class="c-item">
          <div class="ic">👤</div><div><small>Founder</small><b>Abdul Samad Hunani</b></div>
        </div>
      </div>

      <form id="contactForm" class="reveal">
        <h3>Send A Message</h3>
        <div class="field"><label for="name">Your Name</label><input type="text" id="name" placeholder="Enter your name" required></div>
        <div class="field"><label for="service">Service Needed</label>
          <select id="service">
            <option>Shopify Store Design</option>
            <option>Shopify Store Management</option>
            <option>Digital Marketing</option>
            <option>Pixel Integration</option>
            <option>Data Entry</option>
            <option>Automation Software Development</option>
            <option>Other Business Solution</option>
          </select>
        </div>
        <div class="field"><label for="message">Project Details</label><textarea id="message" placeholder="Tell us about your project..." required></textarea></div>
        <div class="form-btns">
          <button type="button" class="btn btn-gold" onclick="sendWhatsApp()">💬 Send via WhatsApp</button>
          <button type="button" class="btn btn-outline" onclick="sendEmail()">✉️ Send via Email</button>
        </div>
      </form>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <a href="#home" class="logo">Hunani<span>Digitals</span></a>
    <p>Shopify • Marketing • Automation • Business Solutions</p>
    <div class="socials">
      <a href="https://wa.me/923248386470" target="_blank" rel="noopener">WhatsApp</a>
      <a href="mailto:hunanidigitals@gmail.com">Gmail</a>
    </div>
    <p>© <span id="year"></span> HunaniDigitals — Founded by Abdul Samad Hunani. All rights reserved.</p>
  </div>
</footer>

<!-- Floating WhatsApp -->
<a class="wa-float" href="https://wa.me/923248386470?text=Hello%20HunaniDigitals%2C%20I%20want%20to%20discuss%20a%20project." target="_blank" rel="noopener" aria-label="Chat on WhatsApp">
  <svg viewBox="0 0 24 24"><path d="M17.5 14.4c-.3-.1-1.7-.8-2-.9-.3-.1-.5-.1-.7.1-.2.3-.8.9-.9 1.1-.2.2-.3.2-.6.1-.3-.1-1.2-.4-2.3-1.4-.8-.7-1.4-1.7-1.6-2-.2-.3 0-.5.1-.6l.4-.5c.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5l-.9-2.2c-.2-.6-.5-.5-.7-.5h-.6c-.2 0-.5.1-.8.4-.3.3-1 1-1 2.4s1.1 2.8 1.2 3c.1.2 2.1 3.2 5.1 4.5.7.3 1.3.5 1.7.6.7.2 1.4.2 1.9.1.6-.1 1.7-.7 2-1.4.2-.7.2-1.3.2-1.4-.1-.1-.3-.2-.6-.4zM12 2a10 10 0 00-8.6 15.1L2 22l5-1.3A10 10 0 1012 2z"/></svg>
</a>

<script>
  // Sticky header
  const header=document.getElementById('header');
  window.addEventListener('scroll',()=>header.classList.toggle('scrolled',window.scrollY>40));

  // Mobile menu
  const burger=document.getElementById('burger'),navLinks=document.getElementById('navLinks');
  burger.addEventListener('click',()=>{burger.classList.toggle('open');navLinks.classList.toggle('open')});
  navLinks.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>{burger.classList.remove('open');navLinks.classList.remove('open')}));

  // Scroll reveal
  const io=new IntersectionObserver(entries=>{
    entries.forEach(e=>{if(e.isIntersecting){e.target.classList.add('show');io.unobserve(e.target)}});
  },{threshold:.15});
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));

  // Footer year
  document.getElementById('year').textContent=new Date().getFullYear();

  // Contact form helpers
  function getFormText(){
    const n=document.getElementById('name').value.trim();
    const s=document.getElementById('service').value;
    const m=document.getElementById('message').value.trim();
    if(!n||!m){alert('Please fill in your name and project details.');return null}
    return {n,s,m};
  }
  function sendWhatsApp(){
    const f=getFormText(); if(!f) return;
    const text=`Hello HunaniDigitals,\n\nName: ${f.n}\nService: ${f.s}\n\nDetails: ${f.m}`;
    window.open('https://wa.me/923248386470?text='+encodeURIComponent(text),'_blank');
  }
  function sendEmail(){
    const f=getFormText(); if(!f) return;
    const subject=`New Inquiry: ${f.s}`;
    const body=`Hello HunaniDigitals,\n\nName: ${f.n}\nService: ${f.s}\n\nDetails: ${f.m}`;
    window.location.href=`mailto:hunanidigitals@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
  }
</script>
</body>
</html>
