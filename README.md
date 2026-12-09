# Ex.05 Complex Problem: Restaurant Website
## Date: 04-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```

<!DOCTYPE html>
<html>
<head>
    <title>Saffron & Sage | Home</title>
    <link rel="stylesheet" href="style.css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>

<header>
    <div class="logo">Saffron <span>&</span> Sage</div>
    <nav>
        <a class="active" href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="team.html">Our Team</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section class="hero">
    <div class="hero-content">
        <p class="tagline">FRESH • NATURAL • DELICIOUS</p>
        <h1>A Little Taste<br>Of <span>Happiness.</span></h1>
        <p>Discover beautiful flavours made with fresh
        ingredients and a whole lot of love.</p>
        <a href="menu.html" class="main-btn">Explore Our Menu →</a>
    </div>
</section>

<section class="intro">
    <div class="intro-image">
        <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=900">
    </div>

    <div class="intro-text">
        <p class="tagline">OUR STORY</p>
        <h2>Food Made With<br><span>Passion & Care</span></h2>
        <p>Welcome to Saffron & Sage, a place where
        fresh ingredients meet creative cooking.
        We believe every meal should be a memorable
        experience.</p>
        <a href="contact.html" class="dark-btn">Visit Us →</a>
    </div>
</section>

<section class="features">
    <div>
        <h2>✿</h2>
        <h3>Fresh Ingredients</h3>
        <p>Quality ingredients every day.</p>
    </div>
    <div>
        <h2>♡</h2>
        <h3>Made With Love</h3>
        <p>Every dish prepared with care.</p>
    </div>
    <div>
        <h2>✧</h2>
        <h3>Beautiful Ambience</h3>
        <p>A relaxing dining experience.</p>
    </div>
</section>

<section class="special">
    <p class="tagline">A FEW FAVOURITES</p>
    <h2>Our Special <span>Dishes</span></h2>

    <div class="special-grid">
        <div class="special-card">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=500">
            <h3>Italian Pasta</h3>
            <p>₹180</p>
        </div>

        <div class="special-card">
            <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=500">
            <h3>Garden Salad</h3>
            <p>₹140</p>
        </div>

        <div class="special-card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500">
            <h3>Classic Pizza</h3>
            <p>₹220</p>
        </div>
    </div>

    <a href="menu.html" class="main-btn">View Full Menu →</a>
</section>

<footer>
    <h2>Saffron <span>&</span> Sage</h2>
    <p>Good Food. Good Mood. Great Memories.</p>
    <p>© 2026 Saffron & Sage Restaurant</p>
</footer>

</body>
</html>
```
```

@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@400;600;700&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'DM Sans', sans-serif;
    background: #f7f5eb;
    color: #263b32;
}

:root {
    --green: #294b3b;
    --light-green: #dce5d6;
    --cream: #f7f5eb;
    --orange: #c77b50;
    --gold: #c9a46a;
}

/* HEADER */

header {
    background: var(--cream);
    padding: 22px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    border-bottom: 1px solid #ddd5c4;
}

.logo {
    font-family: 'Playfair Display', serif;
    font-size: 28px;
    font-weight: bold;
    color: var(--green);
}

.logo span {
    color: var(--orange);
}

nav {
    display: flex;
    flex-wrap: wrap;
    gap: 25px;
}

nav a {
    color: var(--green);
    text-decoration: none;
    font-size: 15px;
    font-weight: 600;
    transition: 0.3s;
}

nav a:hover,
nav a.active {
    color: var(--orange);
}

/* HERO SECTION */

.hero {
    min-height: 570px;
    display: flex;
    align-items: center;
    padding: 70px 9%;
    background:
    linear-gradient(90deg, rgba(15,38,27,.88), rgba(15,38,27,.12)),
    url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1600");
    background-size: cover;
    background-position: center;
    color: white;
}

.hero-content {
    max-width: 580px;
}

.tagline {
    color: var(--orange);
    font-size: 13px;
    font-weight: bold;
    letter-spacing: 3px;
    margin-bottom: 18px;
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(45px, 6vw, 75px);
    line-height: 1.15;
    margin-bottom: 20px;
}

.hero h1 span,
.hero-content > p:not(.tagline) {
    color: white;
}

.hero-content > p:not(.tagline) {
    line-height: 1.8;
    margin-bottom: 30px;
    max-width: 460px;
}

.main-btn,
.dark-btn {
    display: inline-block;
    padding: 14px 27px;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.main-btn {
    background: var(--orange);
    color: white;
}

.main-btn:hover {
    background: var(--green);
    transform: translateY(-3px);
}

.dark-btn {
    background: var(--green);
    color: white;
}

.dark-btn:hover {
    background: var(--orange);
}

/* INTRO SECTION */

.intro {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 65px;
    padding: 90px 9%;
}

.intro-image img {
    width: 100%;
    max-width: 480px;
    height: 350px;
    object-fit: cover;
    border-radius: 150px 150px 15px 15px;
}

.intro-text {
    max-width: 470px;
}

.intro-text h2 {
    font-family: 'Playfair Display', serif;
    font-size: 40px;
    margin-bottom: 20px;
    line-height: 1.3;
}

.intro-text h2 span {
    color: var(--orange);
}

.intro-text p:not(.tagline) {
    line-height: 1.9;
    margin-bottom: 25px;
}

/* FEATURES */

.features {
    background: var(--light-green);
    padding: 55px 8%;
    display: flex;
    justify-content: space-around;
    text-align: center;
    flex-wrap: wrap;
    gap: 30px;
}

.features div {
    max-width: 250px;
}

.features h2 {
    font-size: 40px;
    color: var(--orange);
    margin-bottom: 10px;
}

.features h3 {
    font-family: 'Playfair Display', serif;
    margin-bottom: 10px;
}

.features p {
    font-size: 14px;
}

/* SPECIAL DISHES */

.special {
    text-align: center;
    padding: 80px 8%;
}

.special h2,
.menu-section h2 {
    font-family: 'Playfair Display', serif;
    font-size: 38px;
    margin-bottom: 35px;
}

.special h2 span,
.menu-section h4,
.contact-section h2 span {
    color: var(--orange);
}

.special-grid {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    margin-bottom: 40px;
}

.special-card {
    width: 300px;
    background: white;
    padding: 12px;
    border-radius: 15px;
    box-shadow: 0 5px 20px #263b3215;
    transition: 0.3s;
}

.special-card:hover {
    transform: translateY(-8px);
}

.special-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    border-radius: 12px;
}

.special-card h3 {
    font-family: 'Playfair Display', serif;
    margin: 14px 0 8px;
}

.special-card p {
    color: var(--orange);
    font-weight: bold;
    padding-bottom: 10px;
}

/* INNER PAGE BANNER */

.page-banner {
    text-align: center;
    padding: 75px 20px;
    background: var(--green);
    color: white;
}

.page-banner h1 {
    font-family: 'Playfair Display', serif;
    font-size: 48px;
    margin-bottom: 15px;
}

.page-banner h1 span {
    color: #e8b58e;
}

.page-banner > p:last-child {
    line-height: 1.8;
}

/* MENU PAGE */

.menu-section {
    padding: 65px 7%;
    text-align: center;
}

.menu-section h2 {
    color: var(--green);
}

.menu-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 25px;
}

.menu-card {
    background: white;
    border-radius: 15px;
    padding: 12px;
    box-shadow: 0 5px 20px #263b3215;
    transition: 0.3s;
}

.menu-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 10px 25px #263b3230;
}

.menu-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}

.menu-card h3 {
    font-family: 'Playfair Display', serif;
    margin: 14px 0 8px;
}

.menu-card p {
    color: #777;
    font-size: 13px;
    margin-bottom: 10px;
}

.menu-card h4 {
    font-size: 20px;
    padding: 8px;
}

/* TEAM PAGE */

.team-section {
    padding: 70px 7%;
}

.team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
}

.team-card {
    background: white;
    padding: 20px;
    text-align: center;
    border-radius: 15px;
    box-shadow: 0 5px 20px #263b3215;
    transition: 0.3s;
}

.team-card:hover {
    transform: translateY(-8px);
}

.team-card img {
    width: 160px;
    height: 160px;
    border-radius: 50%;
    object-fit: cover;
    border: 5px solid var(--light-green);
    margin-bottom: 15px;
}

.team-card h3 {
    font-family: 'Playfair Display', serif;
    margin-bottom: 8px;
}

.team-card p {
    color: var(--orange);
    font-size: 14px;
}

/* CONTACT PAGE */

.contact-section {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 55px;
    padding: 70px 9%;
}

.contact-info h2,
.contact-form h2 {
    font-family: 'Playfair Display', serif;
    font-size: 30px;
    margin-bottom: 30px;
}

.contact-item {
    margin-bottom: 25px;
}

.contact-item h3 {
    color: var(--green);
    margin-bottom: 8px;
}

.contact-item p {
    color: #777;
    line-height: 1.7;
}

.contact-form {
    background: white;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 5px 20px #263b3215;
}

.contact-form form {
    display: flex;
    flex-direction: column;
}

.contact-form label {
    margin: 12px 0 7px;
    font-weight: 600;
}

.contact-form input,
.contact-form textarea {
    padding: 13px;
    border: 1px solid #ddd5c4;
    border-radius: 8px;
    font-family: inherit;
    background: #faf9f4;
}

.contact-form input:focus,
.contact-form textarea:focus {
    outline: 1px solid var(--orange);
}

.contact-form button {
    margin-top: 20px;
    background: var(--green);
    color: white;
    border: none;
    padding: 14px;
    border-radius: 8px;
    font-size: 15px;
    cursor: pointer;
    transition: 0.3s;
}

.contact-form button:hover {
    background: var(--orange);
}

/* FOOTER */

footer {
    background: #203b30;
    color: white;
    text-align: center;
    padding: 35px 15px;
    line-height: 2;
}

footer h2 {
    font-family: 'Playfair Display', serif;
    font-size: 30px;
}

footer span {
    color: #e8b58e;
}

footer p {
    font-size: 13px;
}

/* RESPONSIVE DESIGN */

@media (max-width: 900px) {
    .menu-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .team-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .intro {
        gap: 30px;
    }
}

@media (max-width: 600px) {
    header {
        justify-content: center;
        text-align: center;
    }

    nav {
        justify-content: center;
        gap: 15px;
    }

    nav a {
        font-size: 13px;
    }

    .hero {
        min-height: 480px;
        padding: 40px 7%;
    }

    .intro {
        flex-direction: column;
        padding: 50px 7%;
        text-align: center;
    }

    .intro-image img {
        height: 260px;
    }

    .features {
        flex-direction: column;
        align-items: center;
    }

    .menu-grid,
    .team-grid {
        grid-template-columns: 1fr;
    }

    .contact-section {
        grid-template-columns: 1fr;
        padding: 45px 7%;
    }

    .page-banner h1 {
        font-size: 36px;
    }

    .special h2 {
        font-size: 30px;
    }
}
```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.