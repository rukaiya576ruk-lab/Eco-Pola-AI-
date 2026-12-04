
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="EcoPola AI — A smarter approach to textile surplus discovery, reuse and business matching.">
<title>EcoPola AI | A New Life for Textiles</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --forest: #173f32;
    --deep: #102e25;
    --green: #315d47;
    --gold: #c4a36b;
    --gold-light: #e3cfaa;
    --cream: #f8f6f0;
    --white: #ffffff;
    --ink: #25372e;
    --muted: #788279;
    --line: #e8e5dc;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'DM Sans', sans-serif;
    color: var(--ink);
    background: var(--cream);
    line-height: 1.7;
}

h1, h2, h3 {
    font-family: 'Playfair Display', serif;
    font-weight: 600;
    line-height: 1.2;
}

a {
    text-decoration: none;
    color: inherit;
}

button, input, select {
    font: inherit;
}

/* NAVIGATION */

header {
    height: 82px;
    background: rgba(248,246,240,0.96);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 8%;
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 1px solid var(--line);
    backdrop-filter: blur(15px);
}

.logo {
    color: var(--forest);
    font-size: 23px;
    font-weight: 700;
    letter-spacing: 2px;
}

.logo span {
    color: var(--gold);
}

.logo small {
    display: block;
    font-size: 8px;
    letter-spacing: 3px;
    font-weight: 500;
    margin-top: -5px;
}

nav {
    display: flex;
    align-items: center;
    gap: 30px;
}

nav a {
    font-size: 13px;
    font-weight: 600;
    color: #46544b;
    transition: 0.3s;
}

nav a:hover {
    color: var(--gold);
}

.nav-button {
    background: var(--forest);
    color: white;
    padding: 11px 20px;
    border-radius: 3px;
}

.nav-button:hover {
    background: var(--gold);
    color: var(--deep);
}

/* HERO */

.hero {
    min-height: 660px;
    background:
        linear-gradient(90deg, rgba(13,42,32,.96), rgba(23,63,50,.84), rgba(23,63,50,.30)),
        url("https://images.unsplash.com/photo-1558618666-fcd25c85cd64?auto=format&fit=crop&w=1800&q=85");
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    padding: 90px 10%;
    color: white;
}

.hero-content {
    max-width: 720px;
}

.eyebrow {
    color: var(--gold-light);
    text-transform: uppercase;
    letter-spacing: 4px;
    font-size: 11px;
    font-weight: 700;
}

.hero h1 {
    font-size: clamp(44px, 6vw, 76px);
    margin: 25px 0;
    max-width: 720px;
}

.hero h1 span {
    color: var(--gold-light);
    font-style: italic;
}

.hero p {
    color: #e1e8e2;
    max-width: 560px;
    font-size: 16px;
    margin-bottom: 35px;
}

.button {
    display: inline-block;
    background: var(--gold);
    color: var(--deep);
    padding: 15px 27px;
    border-radius: 2px;
    font-size: 12px;
    letter-spacing: 1px;
    font-weight: 700;
    text-transform: uppercase;
    transition: .3s;
    border: 1px solid var(--gold);
    cursor: pointer;
}

.button:hover {
    background: transparent;
    color: white;
}

.button-outline {
    display: inline-block;
    border: 1px solid #ffffff9c;
    color: white;
    padding: 15px 27px;
    margin-left: 10px;
    font-size: 12px;
    letter-spacing: 1px;
    text-transform: uppercase;
    transition: .3s;
}

.button-outline:hover {
    background: white;
    color: var(--forest);
}

/* INTRO */

.intro {
    padding: 110px 10%;
    text-align: center;
    background: var(--cream);
}

.section-label {
    color: #a27d46;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 4px;
}

.intro h2 {
    color: var(--forest);
    font-size: clamp(32px, 4vw, 48px);
    max-width: 780px;
    margin: 20px auto;
}

.intro p {
    color: var(--muted);
    max-width: 740px;
    margin: auto;
    font-size: 15px;
}

/* FEATURE CARDS */

.features {
    padding: 95px 8%;
    background: #fff;
}

.section-heading {
    text-align: center;
    margin-bottom: 55px;
}

.section-heading h2 {
    color: var(--forest);
    font-size: 42px;
    margin: 15px 0;
}

.section-heading p {
    color: var(--muted);
    max-width: 620px;
    margin: auto;
    font-size: 14px;
}

.feature-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

.feature-card {
    padding: 34px 25px;
    border: 1px solid var(--line);
    background: var(--cream);
    transition: .35s;
}

.feature-card:hover {
    transform: translateY(-8px);
    border-color: var(--gold);
    box-shadow: 0 15px 35px #173f3210;
}

.feature-icon {
    width: 55px;
    height: 55px;
    border: 1px solid var(--gold-light);
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 23px;
    margin-bottom: 25px;
}

.feature-card h3 {
    color: var(--forest);
    font-size: 21px;
    margin-bottom: 13px;
}

.feature-card p {
    color: var(--muted);
    font-size: 13px;
}

/* IMAGE SECTION */

.materials {
    background: var(--cream);
    padding: 100px 8%;
}

.material-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 55px;
    align-items: center;
}

.material-image {
    min-height: 430px;
    background:
        url("https://images.unsplash.com/photo-1528459801416-a9e53bbf4e17?auto=format&fit=crop&w=1100&q=85")
        center/cover;
}

.material-copy h2 {
    color: var(--forest);
    font-size: 42px;
    margin: 20px 0;
}

.material-copy p {
    color: var(--muted);
    font-size: 14px;
    margin-bottom: 18px;
}

.material-list {
    list-style: none;
    margin-top: 25px;
}

.material-list li {
    border-bottom: 1px solid var(--line);
    padding: 13px 0;
    color: var(--forest);
    font-size: 14px;
}

.material-list li::before {
    content: "✦";
    color: var(--gold);
    margin-right: 12px;
}

/* PROCESS */

.process {
    padding: 100px 8%;
    background: var(--forest);
    color: white;
}

.process .section-heading h2 {
    color: white;
}

.process .section-heading p {
    color: #d4e0d8;
}

.steps {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 25px;
}

.step {
    padding: 25px 15px;
    border-top: 1px solid #bfa16a;
}

.step-number {
    color: var(--gold-light);
    font-size: 13px;
    letter-spacing: 2px;
}

.step h3 {
    font-size: 23px;
    margin: 20px 0 12px;
}

.step p {
    color: #d2ddd5;
    font-size: 13px;
}

/* PRIVACY BANNER */

.banner {
    padding: 100px 10%;
    text-align: center;
    background: #e9e5d9;
}

.banner h2 {
    color: var(--forest);
    font-size: clamp(35px, 4vw, 51px);
    max-width: 800px;
    margin: 20px auto;
}

.banner p {
    max-width: 650px;
    margin: auto;
    color: #69746b;
    font-size: 14px;
}

/* CONTACT */

.contact {
    padding: 100px 8%;
    background: white;
}

.contact-wrap {
    max-width: 650px;
    margin: auto;
    text-align: center;
}

.contact h2 {
    font-size: 42px;
    color: var(--forest);
    margin: 15px 0;
}

.contact p {
    color: var(--muted);
    font-size: 14px;
    margin-bottom: 30px;
}

.contact form {
    display: grid;
    gap: 14px;
}

.contact input, .contact select {
    padding: 16px;
    border: 1px solid var(--line);
    background: var(--cream);
    color: var(--ink);
    outline: none;
    width: 100%;
}

.contact input:focus, .contact select:focus {
    border-color: var(--gold);
}

.contact button {
    width: 100%;
}

#message {
    margin-top: 18px;
    color: var(--forest);
    font-weight: 600;
}

/* FOOTER */

footer {
    padding: 55px 8% 25px;
    background: var(--deep);
    color: white;
}

.footer-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 30px;
    flex-wrap: wrap;
    padding-bottom: 35px;
    border-bottom: 1px solid #ffffff25;
}

footer .logo {
    color: white;
}

.footer-tagline {
    color: var(--gold-light);
    font-size: 13px;
    letter-spacing: 2px;
}

.footer-bottom {
    padding-top: 25px;
    display: flex;
    justify-content: space-between;
    gap: 20px;
    flex-wrap: wrap;
    color: #b8c8bd;
    font-size: 11px;
}

/* ANIMATION */

.reveal {
    animation: appear .9s ease both;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(25px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* MOBILE */

@media(max-width: 950px) {
    .feature-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .steps {
        grid-template-columns: repeat(2, 1fr);
    }

    .material-grid {
        gap: 30px;
    }
}

@media(max-width: 650px) {
    header {
        height: auto;
        padding: 18px 6%;
        flex-direction: column;
        gap: 15px;
    }

    nav {
        justify-content: center;
        flex-wrap: wrap;
        gap: 15px;
    }

    nav a {
        font-size: 11px;
    }

    .hero {
        padding: 90px 7%;
        min-height: 590px;
        background-position: center;
    }

    .hero h1 {
        font-size: 44px;
    }

    .button-outline {
        margin: 12px 0 0;
    }

    .intro, .features, .materials, .process,
    .banner, .contact {
        padding: 70px 7%;
    }

    .feature-grid, .steps, .material-grid {
        grid-template-columns: 1fr;
    }

    .material-image {
        min-height: 300px;
    }

    .section-heading h2, .material-copy h2,
    .contact h2 {
        font-size: 33px;
    }

    .footer-top, .footer-bottom {
        flex-direction: column;
        text-align: center;
    }
}
</style>
</head>

<body>

<header>
    <a href="#home" class="logo">
        ECOPOLA <span>AI</span>
        <small>REDUCE • REUSE • REGENERATE</small>
    </a>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">Our Vision</a>
        <a href="#features">Solutions</a>
        <a href="#process">How It Works</a>
        <a href="#contact" class="nav-button">Get Involved</a>
    </nav>
</header>

<main>

<!-- HERO -->

<section class="hero" id="home">
    <div class="hero-content reveal">
        <div class="eyebrow">A smarter future for textiles</div>

        <h1>
            Give Surplus Fabric
            <span>A New Purpose.</span>
        </h1>

        <p>
            Discover a smarter approach to textile reuse.
            EcoPola AI is a proposed intelligent platform
            connecting surplus fabric suppliers with businesses
            looking for new material opportunities.
        </p>

        <a href="#features" class="button">Discover Our Vision →</a>
        <a href="#about" class="button-outline">Explore EcoPola</a>
    </div>
</section>

<!-- INTRO -->

<section class="intro" id="about">
    <div class="section-label">Beyond traditional textile waste</div>

    <h2>
        Every leftover material holds the potential for something valuable.
    </h2>

    <p>
        Unused textile materials can represent missed business opportunities.
        EcoPola AI envisions a more intelligent way to identify, organise
        and connect these materials with businesses that can put them to use.
        Our concept combines AI-assisted screening with intelligent
        supplier-to-buyer matching.
    </p>
</section>

<!-- FEATURES -->

<section class="features" id="features">
    <div class="section-heading">
        <div class="section-label">The EcoPola approach</div>
        <h2>Intelligence Meets Opportunity.</h2>
        <p>
            A proposed collection of digital tools designed to make
            textile surplus discovery and reuse more accessible.
        </p>
    </div>

    <div class="feature-grid">

        <article class="feature-card">
            <div class="feature-icon">✧</div>
            <h3>AI-Assisted Screening</h3>
            <p>
                Explore how AI could assist in analysing submitted fabric
                images and material information to support classification.
            </p>
        </article>

        <article class="feature-card">
            <div class="feature-icon">◎</div>
            <h3>Intelligent Matching</h3>
            <p>
                A proposed matching approach considers fabric type,
                colour, quantity and potential buyer requirements.
            </p>
        </article>

        <article class="feature-card">
            <div class="feature-icon">◇</div>
            <h3>Controlled Sharing</h3>
            <p>
                A privacy-conscious concept that gives suppliers
                greater control over the material information they share.
            </p>
        </article>

        <article class="feature-card">
            <div class="feature-icon">∞</div>
            <h3>Circular Opportunities</h3>
            <p>
                Encourage new connections between surplus materials
                and businesses that may be able to reuse them.
            </p>
        </article>

    </div>
</section>

<!-- MATERIALS -->

<section class="materials">
    <div class="material-grid">

        <div class="material-image"></div>

        <div class="material-copy">
            <div class="section-label">Rethink unused resources</div>

            <h2>
                From Surplus to Something Extraordinary.
            </h2>

            <p>
                A roll of leftover fabric could become a new product,
                a fresh collection or an opportunity for a growing
                small business.
            </p>

            <p>
                EcoPola AI aims to make those connections easier
                through an organised, intelligent digital platform.
            </p>

            <ul class="material-list">
                <li>Fabric remnants and leftover rolls</li>
                <li>Surplus textile inventory</li>
                <li>Colour and material-based discovery</li>
                <li>Potential SME buyer connections</li>
            </ul>
        </div>

    </div>
</section>

<!-- PROCESS -->

<section class="process" id="process">
    <div class="section-heading">
        <div class="section-label">A simple journey</div>
        <h2>How the Concept Works.</h2>
        <p>
            Four proposed stages that bring suppliers and potential
            buyers closer together.
        </p>
    </div>

    <div class="steps">

        <div class="step">
            <div class="step-number">01 / SUBMIT</div>
            <h3>Share Your Material</h3>
            <p>
                Suppliers provide fabric photographs and
                relevant material details.
            </p>
        </div>

        <div class="step">
            <div class="step-number">02 / SCREEN</div>
            <h3>Understand the Fabric</h3>
            <p>
                AI-assisted screening could help organise
                and classify submitted information.
            </p>
        </div>

        <div class="step">
            <div class="step-number">03 / MATCH</div>
            <h3>Discover Connections</h3>
            <p>
                Potential buyers are identified based on
                relevant material requirements.
            </p>
        </div>

        <div class="step">
            <div class="step-number">04 / CONNECT</div>
            <h3>Create Opportunities</h3>
            <p>
                Suppliers and buyers can explore
                potential business connections.
            </p>
        </div>

    </div>
</section>

<!-- VISION -->

<section class="banner">
    <div class="section-label">Our vision</div>

    <h2>
        A world where surplus is not the end of a material's story.
    </h2>

    <p>
        We envision a more connected textile ecosystem where
        useful resources can find new opportunities, businesses
        can discover value and smarter reuse becomes easier.
    </p>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">
    <div class="contact-wrap">
        <div class="section-label">Be part of the conversation</div>

        <h2>Let's Create New Possibilities.</h2>

        <p>
            Are you a textile supplier, a potential buyer
            or a business interested in the EcoPola AI concept?
            Share your interest below.
        </p>

        <form id="interestForm">
            <input
                type="text"
                id="name"
                placeholder="Your full name"
                required
            >

            <input
                type="email"
                id="email"
                placeholder="Your email address"
                required
            >

            <select id="role" required>
                <option value="">Select your business role</option>
                <option value="Supplier">Textile supplier</option>
                <option value="Buyer">Potential fabric buyer</option>
                <option value="Other">Other business / Interested visitor</option>
            </select>

            <button type="submit" class="button">
                Express Your Interest →
            </button>
        </form>

        <div id="message"></div>
    </div>
</section>

</main>

<!-- FOOTER -->

<footer>
    <div class="footer-top">
        <div class="logo">
            ECOPOLA <span>AI</span>
            <small>REDUCE • REUSE • REGENERATE</small>
        </div>

        <div class="footer-tagline">
            INTELLIGENCE FOR A CIRCULAR FUTURE.
        </div>
    </div>

    <div class="footer-bottom">
        <p>© 2026 EcoPola AI. Student concept prototype.</p>
        <p>Designed for a smarter textile future.</p>
    </div>
</footer>

<script>
const form = document.getElementById("interestForm");

form.addEventListener("submit", function(event) {
    event.preventDefault();

    const name = document.getElementById("name").value.trim();

    document.getElementById("message").textContent =
        "Thank you, " + name +
        "! This demonstration form is not connected to a live registration system.";

    form.reset();
});
</script>

</body>
</html>
