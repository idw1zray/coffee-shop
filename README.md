<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MONO — Coffee House</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #f7f5f0;
    color: #292720;
    font-family: 'DM Sans', sans-serif;
}

header {
    height: 85px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 8%;
    border-bottom: 1px solid #e8e5de;
    background: #f7f5f0;
}

.logo {
    font-size: 27px;
    font-weight: 700;
    letter-spacing: 5px;
}

nav {
    display: flex;
    gap: 35px;
}

nav a {
    color: #555148;
    text-decoration: none;
    font-size: 13px;
    transition: .3s;
}

nav a:hover {
    color: #a4774d;
}

.header-btn {
    background: #292720;
    color: white;
    padding: 13px 23px;
    text-decoration: none;
    font-size: 12px;
    transition: .3s;
}

.header-btn:hover {
    background: #a4774d;
}

.hero {
    min-height: 650px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    padding: 65px 8%;
    gap: 60px;
}

.hero-text small {
    color: #a4774d;
    letter-spacing: 4px;
    font-size: 11px;
    font-weight: 600;
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(55px, 6vw, 85px);
    line-height: 1.08;
    font-weight: 500;
    margin: 25px 0;
}

.hero h1 span {
    color: #a4774d;
    font-style: italic;
}

.hero p {
    color: #77736a;
    max-width: 390px;
    line-height: 1.9;
    font-size: 14px;
}

.hero-btn {
    display: inline-block;
    margin-top: 35px;
    background: #292720;
    color: white;
    text-decoration: none;
    padding: 17px 30px;
    font-size: 12px;
    transition: .3s;
}

.hero-btn:hover {
    background: #a4774d;
    transform: translateY(-3px);
}

.hero-image {
    width: 100%;
    height: 510px;
    object-fit: cover;
}

.section {
    padding: 100px 8%;
}

.section-label {
    color: #a4774d;
    font-size: 11px;
    letter-spacing: 4px;
    margin-bottom: 18px;
}

.section-title {
    font-family: 'Playfair Display', serif;
    font-size: 48px;
    font-weight: 500;
    margin-bottom: 45px;
}

.about {
    background: #eeece5;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 80px;
}

.about img {
    width: 100%;
    height: 450px;
    object-fit: cover;
}

.about-text p {
    color: #77736a;
    line-height: 2;
    font-size: 14px;
    max-width: 440px;
}

.menu {
    text-align: center;
}

.menu-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    text-align: left;
}

.menu-card {
    background: #eeece5;
    padding-bottom: 25px;
    transition: .3s;
}

.menu-card:hover {
    transform: translateY(-7px);
}

.menu-card img {
    width: 100%;
    height: 260px;
    object-fit: cover;
}

.menu-info {
    padding: 22px;
}

.menu-info h3 {
    font-family: 'Playfair Display', serif;
    font-size: 23px;
    font-weight: 500;
}

.menu-info p {
    color: #817c72;
    font-size: 12px;
    margin: 10px 0 17px;
}

.price {
    color: #a4774d;
    font-weight: 600;
    font-size: 14px;
}

.gallery {
    background: #eeece5;
    text-align: center;
}

.gallery-grid {
    display: grid;
    grid-template-columns: 1.2fr 1fr 1fr;
    gap: 15px;
}

.gallery-grid img {
    width: 100%;
    height: 330px;
    object-fit: cover;
    transition: .4s;
}

.gallery-grid img:hover {
    filter: brightness(.8);
}

.contact {
    text-align: center;
}

.contact p {
    color: #77736a;
    line-height: 2;
    font-size: 14px;
}

.contact-btn {
    display: inline-block;
    background: #292720;
    color: white;
    padding: 16px 35px;
    margin-top: 30px;
    text-decoration: none;
    font-size: 12px;
    transition: .3s;
}

.contact-btn:hover {
    background: #a4774d;
}

footer {
    background: #292720;
    color: #eeeae2;
    padding: 45px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

footer .logo {
    font-size: 23px;
}

footer p {
    color: #aaa69d;
    font-size: 11px;
}

.reveal {
    opacity: 0;
    transform: translateY(25px);
    transition: .8s;
}

.reveal.visible {
    opacity: 1;
    transform: translateY(0);
}

.mobile-toggle {
    display: none;
    background: none;
    border: none;
    font-size: 26px;
    cursor: pointer;
    color: #292720;
}

@media(max-width: 800px) {
    header {
        padding: 0 6%;
    }

    .mobile-toggle {
        display: block;
    }

    nav {
        display: none;
        position: absolute;
        top: 85px;
        left: 0;
        width: 100%;
        background: #f7f5f0;
        flex-direction: column;
        padding: 25px 8%;
        gap: 22px;
        z-index: 10;
        border-bottom: 1px solid #e8e5de;
    }

    nav.active {
        display: flex;
    }

    .header-btn {
        display: none;
    }

    .hero {
        grid-template-columns: 1fr;
        padding: 65px 6%;
        gap: 35px;
    }

    .hero-image {
        height: 370px;
    }

    .about {
        grid-template-columns: 1fr;
        gap: 35px;
    }

    .section {
        padding: 75px 6%;
    }

    .menu-grid {
        grid-template-columns: 1fr;
    }

    .gallery-grid {
        grid-template-columns: 1fr 1fr;
    }

    .gallery-grid img {
        height: 230px;
    }

    .section-title {
        font-size: 38px;
    }

    footer {
        flex-direction: column;
        gap: 20px;
        text-align: center;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">MONO.</div>

    <nav id="navigation">
        <a href="#home">Главная</a>
        <a href="#about">О нас</a>
        <a href="#menu">Меню</a>
        <a href="#gallery">Галерея</a>
        <a href="#contact">Контакты</a>
    </nav>

    <a href="#menu" class="header-btn">НАШЕ МЕНЮ</a>

    <button class="mobile-toggle" onclick="toggleMenu()">☰</button>
</header>

<section class="hero" id="home">
    <div class="hero-text reveal">
        <small>COFFEE · SLOW LIFE · MOMENTS</small>
        <h1>Простота<br>в каждой <span>чашке.</span></h1>
        <p>
            MONO — место, где время замедляется.
            Отборный кофе, приятная атмосфера
            и маленькие моменты счастья каждый день.
        </p>
        <a href="#menu" class="hero-btn">ПОПРОБОВАТЬ НАШ КОФЕ →</a>
    </div>

    <img class="hero-image"
    src="https://images.unsplash.com/photo-1442512595331-e89e73853f31?w=1000"
    alt="Уютная кофейня">
</section>

<section class="section about" id="about">
    <img class="reveal"
    src="https://images.unsplash.com/photo-1445116572660-236099ec97a0?w=1000"
    alt="Интерьер кофейни">

    <div class="about-text reveal">
        <div class="section-label">OUR PHILOSOPHY</div>
        <h2 class="section-title">Меньше шума.<br>Больше вкуса.</h2>
        <p>
            Мы верим, что хорошие вещи не нуждаются
            в лишних словах. Именно поэтому MONO —
            это пространство простоты, спокойствия
            и качественного кофе.
            <br><br>
            Каждое зерно отбирается с любовью,
            каждый напиток готовится с вниманием
            к деталям.
        </p>
    </div>
