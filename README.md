<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Perfect Climate HVAC | Heating & Cooling</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    color: #183047;
    line-height: 1.6;
}

:root {
    --blue: #073763;
    --lightblue: #eaf5ff;
    --orange: #ff8218;
    --white: #ffffff;
}

header {
    background: white;
    padding: 18px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    box-shadow: 0 3px 15px #0001;
}

.logo {
    font-size: 26px;
    font-weight: bold;
    color: var(--blue);
}

.logo span {
    color: var(--orange);
}

nav {
    display: flex;
    align-items: center;
    gap: 25px;
    flex-wrap: wrap;
}

nav a {
    text-decoration: none;
    color: var(--blue);
    font-weight: bold;
}

nav a:hover {
    color: var(--orange);
}

.btn {
    background: var(--orange);
    color: white !important;
    padding: 13px 23px;
    border-radius: 6px;
    display: inline-block;
    text-decoration: none;
    font-weight: bold;
}

.btn:hover {
    background: #e66b00;
}

.topbar {
    background: var(--blue);
    color: white;
    padding: 9px 7%;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
}

.topbar a {
    color: white;
    text-decoration: none;
}

.hero {
    background: var(--lightblue);
    padding: 75px 7%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 35px;
}

.hero h1 {
    font-size: 52px;
    line-height: 1.15;
    color: var(--blue);
    margin-bottom: 20px;
}

.hero h1 span {
    color: var(--orange);
}

.hero p {
    font-size: 18px;
    color: #526779;
    margin-bottom: 25px;
}

.hero img {
    width: 100%;
    height: 380px;
    object-fit: cover;
    border-radius: 15px;
    box-shadow: 0 12px 30px #07376330;
}

.features {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 15px;
    padding: 30px 7%;
}

.feature {
    text-align: center;
    padding: 20px;
    background: #f1f8ff;
    border-radius: 10px;
    color: var(--blue);
    font-weight: bold;
}

.feature strong {
    display: block;
    font-size: 27px;
    color: var(--orange);
}

section {
    padding: 70px 7%;
}

.heading {
    text-align: center;
    margin-bottom: 40px;
}

.heading h2 {
    font-size: 36px;
    color: var(--blue);
}

.heading p {
    color: #657789;
    margin-top: 10px;
}

.services {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 22px;
}

.service-card {
    border: 1px solid #e1eaf1;
    border-radius: 12px;
    overflow: hidden;
    background: white;
    box-shadow: 0 5px 20px #0000000c;
    transition: .3s;
}

.service-card:hover {
    transform: translateY(-7px);
}

.service-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.service-content {
    padding: 22px;
}

.service-content h3 {
    color: var(--blue);
    margin-bottom: 10px;
}

.service-content p {
    color: #657789;
    margin-bottom: 12px;
}

.service-content a {
    color: #0878bd;
    font-weight: bold;
    text-decoration: none;
}

.about {
    background: #f0f7fc;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 45px;
    align-items: center;
}

.about img {
    width: 100%;
    height: 370px;
    object-fit: cover;
    border-radius: 15px;
}

.about h2 {
    font-size: 37px;
    color: var(--blue);
    margin-bottom: 18px;
}

.about p {
    color: #526779;
    margin-bottom: 17px;
}

.about ul {
    list-style: none;
    margin-bottom: 25px;
}

.about li {
    margin: 10px 0;
    font-weight: bold;
}

.about li::before {
    content: "✓ ";
    color: #15964d;
    font-weight: bold;
}

.why {
    text-align: center;
}

.why-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 20px;
}

.why-card {
    padding: 28px;
    background: #f1f8ff;
    border-radius: 12px;
}

.why-card h3 {
    color: var(--blue);
    margin-bottom: 10px;
}

.why-card p {
    color: #657789;
}

.contact {
    background: var(--blue);
    color: white;
    text-align: center;
}

.contact h2 {
    font-size: 38px;
    margin-bottom: 15px;
}

.contact p {
    margin-bottom: 25px;
}

footer {
    background: #041e36;
    color: white;
    padding: 35px 7%;
    text-align: center;
}

footer a {
    color: white;
    text-decoration: none;
    margin: 10px;
}

footer p {
    margin-top: 15px;
}

@media(max-width:900px) {
    .hero, .about {
        grid-template-columns: 1fr;
    }

    .services {
        grid-template-columns: repeat(2,1fr);
    }

    .features {
        grid-template-columns: repeat(2,1fr);
    }

    .hero h1 {
        font-size: 40px;
    }
}

@media(max-width:600px) {
    header {
        gap: 15px;
    }

    nav {
        gap: 15px;
    }

    nav .btn {
        width: 100%;
        text-align: center;
    }

    .services, .why-grid {
        grid-template-columns: 1fr;
    }

    .hero img, .about img {
        height: 250px;
    }

    .hero h1 {
        font-size: 35px;
    }
}
</style>
</head>

<body>

<div class="topbar">
    <span>Heating & Cooling Solutions</span>
    <span>Call Us: <a href="tel:18662274730">866-227-4730</a></span>
</div>

<header>
    <div class="logo">
        Perfect Climate <span>HVAC</span>
    </div>

    <nav>
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <a class="btn" href="tel:18662274730">Call Now</a>
    </nav>
</header>

<!-- HOME -->

<div class="hero" id="home">

    <div>
        <h1>Your Comfort,<br>
        <span>Our Priority.</span></h1>

        <p>
        Welcome to Perfect Climate HVAC.
        Explore professional heating and cooling
        solutions to help keep your home comfortable
        throughout every season.
        </p>

        <a class="btn" href="tel:18662274730">
        Call Now: 866-227-4730
        </a>
    </div>

    <img
    src="https://images.unsplash.com/photo-1631545806609-3c6e2c6e6c0?auto=format&fit=crop&w=1000&q=85"
    alt="HVAC equipment and home cooling">
</div>

<div class="features">
    <div class="feature">
        <strong>❄</strong>
        Cooling Solutions
    </div>

    <div class="feature">
        <strong>♨</strong>
        Heating Services
    </div>

    <div class="feature">
        <strong>✓</strong>
        Customer Focus
    </div>

    <div class="feature">
        <strong>☎</strong>
        Phone Support
    </div>
</div>

<!-- SERVICES -->

<section id="services">

    <div class="heading">
        <h2>Our HVAC Services</h2>
        <p>
        Explore our heating and air conditioning services.
        </p>
    </div>

    <div class="services">

        <div class="service-card">
            <img
            src="https://images.unsplash.com/photo-1631545806609-3c6e2c6e6c0?auto=format&fit=crop&w=700&q=80"
            alt="Air conditioning system">

            <div class="service-content">
                <h3>Air Conditioning</h3>
                <p>
                Air conditioning service, troubleshooting
                and maintenance.
                </p>
                <a href="#contact">Learn More →</a>
            </div>
        </div>

        <div class="service-card">
            <img
            src="https://images.unsplash.com/photo-1585704032915-c3400ca199e7?auto=format&fit=crop&w=700&q=80"
            alt="Heating equipment">

            <div class="service-content">
                <h3>Heating Services</h3>
                <p>
                Heating system service and maintenance
                for your comfort.
                </p>
                <a href="#contact">Learn More →</a>
            </div>
        </div>

        <div class="service-card">
            <img
            src="https://images.unsplash.com/photo-1621905251918-48416bd8575a?auto=format&fit=crop&w=700&q=80"
            alt="Professional installation work">

            <div class="service-content">
                <h3>HVAC Installation</h3>
                <p>
                Heating and cooling system installation
                solutions.
                </p>
                <a href="#contact">Learn More →</a>
            </div>
        </div>

        <div class="service-card">
            <img
            src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&w=700&q=80"
            alt="HVAC technician maintenance">

            <div class="service-content">
                <h3>HVAC Maintenance</h3>
                <p>
                Routine maintenance to support
                system performance.
                </p>
                <a href="#contact">Learn More →</a>
            </div>
        </div>

    </div>
</section>

<!-- ABOUT -->

<section class="about" id="about">

    <img
    src="https://images.unsplash.com/photo-1621905251918-48416bd8575a?auto=format&fit=crop&w=1000&q=85"
    alt="HVAC service technician">

    <div>
        <h2>About Perfect Climate HVAC</h2>

        <p>
        At Perfect Climate HVAC, we understand how
        important indoor comfort is for your home
        and everyday life.
        </p>

        <p>
        We focus on heating and cooling solutions
        and helping customers understand their
        HVAC service options.
        </p>

        <ul>
            <li>Heating and Cooling Solutions</li>
            <li>Air Conditioning Services</li>
            <li>Installation and Maintenance</li>
            <li>Customer-Focused Support</li>
        </ul>

        <a class="btn" href="tel:18662274730">
        Contact Our Team
        </a>
    </div>
</section>

<!-- WHY CHOOSE US -->

<section class="why">

    <div class="heading">
        <h2>Why Choose Perfect Climate HVAC?</h2>
        <p>
        Your comfort matters to us.
        </p>
    </div>

    <div class="why-grid">

        <div class="why-card">
            <h3>Professional Approach</h3>
            <p>
            We focus on understanding your heating
            and cooling requirements.
            </p>
        </div>

        <div class="why-card">
            <h3>Customer Support</h3>
            <p>
            Contact our team to discuss your HVAC
            questions and service needs.
            </p>
        </div>

        <div class="why-card">
            <h3>Comfort Solutions</h3>
            <p>
            Explore options for maintaining
            indoor comfort throughout the year.
            </p>
        </div>

    </div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">

    <h2>Need HVAC Assistance?</h2>

    <p>
    Contact Perfect Climate HVAC today
    to discuss your heating and cooling needs.
    </p>

    <a class="btn" href="tel:18662274730">
    ☎ Call 866-227-4730
    </a>

</section>

<footer>

    <h2>Perfect Climate HVAC</h2>

    <p>Heating & Cooling Solutions</p>

    <br>

    <a href="#home">Home</a>
    <a href="#services">Services</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>

    <p>
    © 2026 Perfect Climate HVAC.
    All Rights Reserved.
    </p>

</footer>

</body>
</html>

