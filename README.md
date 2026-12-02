# Personal-Portfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mubtasim Fuad | Personal Portfolio</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
:root {
    --dark: #10091e;
    --dark2: #1b1030;
    --purple: #963cff;
    --electric: #b45cff;
    --lavender: #d8baff;
    --white: #f7f3ff;
    --muted: #b6a9ca;
    --card: rgba(255,255,255,0.055);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: var(--dark);
    color: var(--white);
    font-family: 'Outfit', sans-serif;
    overflow-x: hidden;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: 88%;
    max-width: 1200px;
    margin: auto;
}

/* NAVBAR */

header {
    position: fixed;
    top: 0;
    width: 100%;
    z-index: 1000;
    background: rgba(16,9,30,0.88);
    backdrop-filter: blur(15px);
    border-bottom: 1px solid rgba(255,255,255,0.07);
}

nav {
    height: 78px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 24px;
    font-weight: 800;
    letter-spacing: -1px;
}

.logo span {
    color: var(--electric);
}

.nav-links {
    display: flex;
    gap: 32px;
    list-style: none;
}

.nav-links a {
    font-size: 14px;
    color: var(--muted);
    transition: .3s;
}

.nav-links a:hover {
    color: var(--electric);
}

.menu-btn {
    display: none;
    font-size: 24px;
    cursor: pointer;
}

/* HERO */

.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    position: relative;
    overflow: hidden;
    padding: 120px 0 70px;
}

.hero::before {
    content: "";
    position: absolute;
    width: 550px;
    height: 550px;
    border-radius: 50%;
    background: var(--purple);
    filter: blur(180px);
    opacity: .18;
    right: -150px;
    top: 100px;
}

.hero-content {
    position: relative;
    z-index: 2;
    max-width: 850px;
}

.tag {
    display: inline-block;
    border: 1px solid rgba(180,92,255,.4);
    background: rgba(150,60,255,.1);
    color: var(--lavender);
    padding: 9px 17px;
    border-radius: 30px;
    font-size: 13px;
    margin-bottom: 28px;
}

.hero h1 {
    font-size: clamp(48px, 8vw, 90px);
    line-height: 1.05;
    letter-spacing: -4px;
    font-weight: 800;
}

.hero h1 span {
    background: linear-gradient(90deg, #b45cff, #e0c5ff);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.hero h2 {
    margin-top: 20px;
    color: var(--lavender);
    font-size: 21px;
    font-weight: 500;
}

.hero p {
    color: var(--muted);
    line-height: 1.9;
    font-size: 16px;
    max-width: 670px;
    margin: 22px 0 32px;
}

.buttons {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
}

.btn {
    padding: 14px 25px;
    border-radius: 9px;
    font-weight: 600;
    font-size: 14px;
    transition: .3s;
    display: inline-block;
}

.btn-primary {
    background: linear-gradient(110deg, #8730ed, #b45cff);
    color: white;
    box-shadow: 0 8px 30px rgba(150,60,255,.2);
}

.btn-outline {
    border: 1px solid rgba(216,186,255,.4);
    color: var(--lavender);
}

.btn:hover {
    transform: translateY(-4px);
}

/* SECTION */

section {
    padding: 110px 0;
}

.section-label {
    color: var(--electric);
    text-transform: uppercase;
    letter-spacing: 3px;
    font-size: 12px;
    font-weight: 700;
    margin-bottom: 13px;
}

.section-title {
    font-size: clamp(32px, 5vw, 48px);
    font-weight: 700;
    letter-spacing: -1.5px;
    margin-bottom: 18px;
}

.section-desc {
    color: var(--muted);
    max-width: 650px;
    line-height: 1.8;
    margin-bottom: 45px;
}

/* EDUCATION */

.education {
    background: var(--dark2);
}

.info-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 22px;
}

.info-card {
    padding: 30px;
    background: var(--card);
    border: 1px solid rgba(255,255,255,.08);
    border-radius: 16px;
    transition: .3s;
}

.info-card:hover {
    border-color: var(--electric);
    transform: translateY(-5px);
}

.icon {
    width: 48px;
    height: 48px;
    border-radius: 12px;
    display: grid;
    place-items: center;
    color: var(--electric);
    background: rgba(150,60,255,.15);
    font-size: 20px;
    margin-bottom: 20px;
}

.info-card h3 {
    font-size: 20px;
    margin-bottom: 12px;
}

.info-card p {
    color: var(--muted);
    line-height: 1.8;
    font-size: 14px;
}

.academic-details {
    margin-top: 30px;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 15px;
}

.detail {
    background: rgba(255,255,255,.045);
    border-radius: 12px;
    padding: 20px;
}

.detail small {
    color: var(--muted);
    display: block;
    margin-bottom: 8px;
}

.detail strong {
    font-size: 17px;
}

/* LEADERSHIP */

.organization-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 22px;
}

.org-card {
    padding: 30px;
    border-radius: 17px;
    background: linear-gradient(135deg, #211438, #171025);
    border: 1px solid rgba(255,255,255,.08);
    transition: .3s;
    position: relative;
    overflow: hidden;
}

.org-card:hover {
    transform: translateY(-7px);
    border-color: var(--purple);
}

.org-number {
    color: rgba(180,92,255,.3);
    font-size: 45px;
    font-weight: 800;
    margin-bottom: 15px;
}

.org-card h3 {
    font-size: 21px;
    margin-bottom: 12px;
}

.org-card p {
    color: var(--lavender);
    font-size: 14px;
}

/* INTERESTS */

.interests {
    background: var(--dark2);
}

.interest-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
}

.interest-card {
    padding: 35px;
    border-radius: 16px;
    background: var(--card);
    border: 1px solid rgba(255,255,255,.07);
}

.interest-card i {
    font-size: 35px;
    color: var(--electric);
    margin-bottom: 20px;
}

.interest-card h3 {
    font-size: 21px;
    margin-bottom: 10px;
}

.interest-card p {
    color: var(--muted);
    font-size: 14px;
    line-height: 1.7;
}

/* CONTACT */

.contact-box {
    padding: 55px;
    border-radius: 22px;
    background: linear-gradient(130deg, #35175a, #1b1030);
    border: 1px solid rgba(180,92,255,.3);
}

.contact-box h2 {
    font-size: clamp(32px, 5vw, 45px);
    margin-bottom: 15px;
}

.contact-box > p {
    color: var(--muted);
    margin-bottom: 30px;
}

.contact-links {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
}

.contact-link {
    display: flex;
    gap: 12px;
    align-items: center;
    padding: 15px 20px;
    border-radius: 10px;
    background: rgba(255,255,255,.07);
    font-size: 14px;
    transition: .3s;
}

.contact-link:hover {
    background: rgba(180,92,255,.2);
}

/* FOOTER */

footer {
    border-top: 1px solid rgba(255,255,255,.08);
    padding: 30px 0;
    text-align: center;
    color: var(--muted);
    font-size: 13px;
}

footer span {
    color: var(--electric);
}

/* REVEAL ANIMATION */

.reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: .8s ease;
}

.reveal.active {
    opacity: 1;
    transform: translateY(0);
}

/* MOBILE */

@media(max-width: 768px) {
    .nav-links {
        display: none;
        position: absolute;
        top: 78px;
        left: 0;
        width: 100%;
        background: #160d25;
        flex-direction: column;
        padding: 25px 7%;
        gap: 22px;
    }

    .nav-links.show {
        display: flex;
    }

    .menu-btn {
        display: block;
    }

    .hero h1 {
        letter-spacing: -2px;
    }

    .info-grid,
    .organization-grid,
    .interest-grid {
        grid-template-columns: 1fr;
    }

    .academic-details {
        grid-template-columns: repeat(2, 1fr);
    }

    .contact-box {
        padding: 30px 22px;
    }
}

@media(max-width: 400px) {
    .academic-details {
        grid-template-columns: 1fr 1fr;
    }
}
</style>
</head>

<body>

<header>
    <div class="container">
        <nav>
            <a href="#home" class="logo">MF<span>.</span></a>

            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="#leadership">Leadership</a></li>
                <li><a href="#interests">Interests</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>

            <div class="menu-btn" id="menuBtn">
                <i class="fas fa-bars"></i>
            </div>
        </nav>
    </div>
</header>

<!-- HOME -->

<section class="hero" id="home">
    <div class="container">
        <div class="hero-content reveal">
            <span class="tag">
                <i class="fas fa-circle" style="font-size:7px;margin-right:8px"></i>
                STUDENT • LEADER • FOUNDER
            </span>

            <h1>Hello, I'm<br><span>Mubtasim Fuad.</span></h1>

            <h2>Learning. Leading. Creating Impact.</h2>

            <p>
                I'm Mubtasim Fuad, a Class XI Business Studies student
                at Rajshahi Cantonment Public School and College.
                I'm passionate about leadership, learning, creativity,
                and social development. As the Founder of LSO,
                RCPLC and Aperture Alliance, I'm driven by a vision
                to learn, lead, and make a difference.
            </p>

            <div class="buttons">
                <a href="#leadership" class="btn btn-primary">
                    Explore My Journey <i class="fas fa-arrow-right"></i>
                </a>

                <a href="#contact" class="btn btn-outline">
                    Get In Touch
                </a>
            </div>
        </div>
    </div>
</section>

<!-- EDUCATION -->

<section class="education" id="education">
    <div class="container reveal">
        <div class="section-label">01 / Academic Journey</div>
        <h2 class="section-title">Education & Background</h2>
        <p class="section-desc">
            Building knowledge, developing skills, and preparing
            for a future driven by purpose and ambition.
        </p>

        <div class="info-grid">

            <div class="info-card">
                <div class="icon"><i class="fas fa-graduation-cap"></i></div>
                <h3>Rajshahi Cantonment Public School & College</h3>
                <p>
                    Secondary School Certificate (SSC) — GPA 5.00<br>
                    Higher Secondary — Currently studying in Class XI,
                    Business Studies.
                </p>
            </div>

            <div class="info-card">
                <div class="icon"><i class="fas fa-book-open"></i></div>
                <h3>Academic Profile</h3>
                <p>
                    Class XI | Business Studies<br>
                    Form: Shimul<br>
                    House: Padma<br>
                    Roll: 404
                </p>
            </div>

        </div>

        <div class="academic-details">
            <div class="detail">
                <small>CLASS</small>
                <strong>XI</strong>
            </div>

            <div class="detail">
                <small>GROUP</small>
                <strong>Business</strong>
            </div>

            <div class="detail">
                <small>ROLL</small>
                <strong>404</strong>
            </div>

            <div class="detail">
                <small>SSC RESULT</small>
                <strong>GPA 5.00</strong>
            </div>
        </div>
    </div>
</section>

<!-- LEADERSHIP -->

<section id="leadership">
    <div class="container reveal">

        <div class="section-label">02 / Leadership & Organizations</div>
        <h2 class="section-title">Leading With Purpose.</h2>
        <p class="section-desc">
            Creating opportunities, building communities, and
            inspiring positive change through leadership.
        </p>

        <div class="organization-grid">

            <div class="org-card">
                <div class="org-number">01</div>
                <h3>Learning and Study Organization</h3>
                <p>Founder, Director General & CEO</p>
            </div>

            <div class="org-card">
                <div class="org-number">02</div>
                <h3>Aperture Alliance</h3>
                <p>Founder</p>
            </div>

            <div class="org-card">
                <div class="org-number">03</div>
                <h3>Rajshahi Cantonment Public Learners' Club</h3>
                <p>Founding President</p>
            </div>

            <div class="org-card">
                <div class="org-number">04</div>
                <h3>Bangladesh National Cadet Corps</h3>
                <p>Cadet</p>
            </div>

        </div>
    </div>
</section>

<!-- INTERESTS -->

<section class="interests" id="interests">
    <div class="container reveal">

        <div class="section-label">03 / Beyond Academics</div>
        <h2 class="section-title">Personal Interests</h2>
        <p class="section-desc">
            Exploring interests that encourage creativity,
            personal growth, and new perspectives.
        </p>

        <div class="interest-grid">

            <div class="interest-card">
                <i class="fas fa-hand-holding-heart"></i>
                <h3>Social Impact</h3>
                <p>
                    Interested in community development,
                    social responsibility, and initiatives
                    that create meaningful change.
                </p>
            </div>

            <div class="interest-card">
                <i class="fas fa-gamepad"></i>
                <h3>Gaming</h3>
                <p>
                    Enjoying games as a way to explore
                    strategy, creativity, and entertainment.
                </p>
            </div>

        </div>
    </div>
</section>

<!-- CONTACT -->

<section id="contact">
    <div class="container reveal">

        <div class="contact-box">
            <div class="section-label">04 / Contact</div>

            <h2>Let's Connect.</h2>

            <p>
                Have an idea, collaboration opportunity,
                or just want to connect? Feel free to reach out.
            </p>

            <div class="contact-links">

                <a class="contact-link"
                   href="https://wa.me/8801892383088"
                   target="_blank">
                    <i class="fab fa-whatsapp"></i>
                    WhatsApp
                </a>

                <a class="contact-link"
                   href="mailto:mubtasimfuad09@gmail.com">
                    <i class="fas fa-envelope"></i>
                    Email Me
                </a>

            </div>
        </div>

    </div>
</section>

<!-- FOOTER -->

<footer>
    <div class="container">
        <p>© 2026 <span>Mubtasim Fuad.</span> All Rights Reserved.</p>
        <p style="margin-top:8px">Designed with purpose. Built for impact.</p>
    </div>
</footer>

<script>
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", () => {
    navLinks.classList.toggle("show");
});

document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
        navLinks.classList.remove("show");
    });
});

const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if(entry.isIntersecting) {
            entry.target.classList.add("active");
        }
    });
}, { threshold: 0.12 });

document.querySelectorAll(".reveal").forEach(element => {
    observer.observe(element);
});
</script>

</body>
</html>
