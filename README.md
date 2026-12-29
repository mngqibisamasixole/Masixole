
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Khayelitsha Hardware Advertisement</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: #101827;
    padding: 25px 12px;
}

.advert {
    max-width: 750px;
    margin: auto;
    background: #ffffff;
    overflow: hidden;
    border-radius: 18px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.4);
}

.header {
    background: linear-gradient(135deg, #071c3a, #123c70);
    color: white;
    text-align: center;
    padding: 35px 20px;
    border-bottom: 8px solid #ffbd00;
}

.logo {
    font-size: 48px;
    margin-bottom: 10px;
}

.header h1 {
    font-size: clamp(30px, 6vw, 48px);
    font-weight: 900;
    letter-spacing: 1px;
}

.header p {
    color: #ffbd00;
    font-size: 17px;
    font-weight: bold;
    margin-top: 10px;
}

.rating {
    display: inline-block;
    background: #ffbd00;
    color: #10213c;
    padding: 9px 20px;
    border-radius: 30px;
    font-weight: bold;
    margin-top: 18px;
}

.hero {
    background:
    linear-gradient(rgba(5,17,35,0.78), rgba(5,17,35,0.78)),
    url("https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=1200&q=85");
    background-size: cover;
    background-position: center;
    color: white;
    text-align: center;
    padding: 65px 20px;
}

.hero h2 {
    color: #ffbd00;
    font-size: clamp(28px, 5vw, 42px);
    font-weight: 900;
    margin-bottom: 15px;
}

.hero p {
    font-size: 19px;
    line-height: 1.5;
}

.products {
    padding: 30px 20px;
    text-align: center;
}

.products h2 {
    color: #102d52;
    font-size: 28px;
    margin-bottom: 22px;
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
}

.product {
    background: #f1f4f8;
    border-bottom: 4px solid #ffbd00;
    border-radius: 12px;
    padding: 20px 8px;
    font-weight: bold;
    color: #142c4c;
}

.product span {
    display: block;
    font-size: 35px;
    margin-bottom: 10px;
}

.slogan {
    background: #ffbd00;
    color: #10213c;
    padding: 25px 15px;
    text-align: center;
    font-size: 21px;
    font-weight: 900;
    font-style: italic;
}

.details {
    background: #10213c;
    color: white;
    padding: 30px 25px;
}

.details h2 {
    text-align: center;
    color: #ffbd00;
    margin-bottom: 22px;
    font-size: 27px;
}

.detail {
    display: flex;
    gap: 13px;
    align-items: flex-start;
    margin: 18px 0;
    line-height: 1.5;
    font-size: 16px;
}

.detail span {
    font-size: 23px;
}

.hours {
    background: #f0f3f8;
    color: #10213c;
    padding: 22px;
    text-align: center;
}

.hours h2 {
    margin-bottom: 10px;
}

.hours p {
    line-height: 1.5;
}

.cta {
    background: #f47b00;
    color: white;
    text-align: center;
    padding: 30px 15px;
}

.cta h2 {
    font-size: 30px;
    margin-bottom: 12px;
}

.phone {
    display: inline-block;
    background: #ffffff;
    color: #10213c;
    text-decoration: none;
    padding: 14px 25px;
    border-radius: 35px;
    font-size: 22px;
    font-weight: 900;
    margin-top: 12px;
}

.footer {
    background: #071629;
    color: white;
    padding: 20px;
    text-align: center;
    font-size: 13px;
    line-height: 1.7;
}

@media(max-width: 450px) {
    .product-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .hero {
        padding: 45px 15px;
    }
}
</style>
</head>

<body>

<div class="advert">

    <header class="header">
        <div class="logo">🔨 🏗️</div>
        <h1>KHAYELITSHA<br>HARDWARE</h1>
        <p>QUALITY • VALUE • RELIABILITY</p>
        <div class="rating">⭐ 4.2 / 5 | 30 REVIEWS</div>
    </header>

    <section class="hero">
        <h2>YOUR ONE-STOP<br>HARDWARE STORE!</h2>
        <p>
            Everything you need to build,
            repair and improve your home.
        </p>
    </section>

    <section class="products">
        <h2>WE HAVE WHAT YOU NEED!</h2>

        <div class="product-grid">
            <div class="product">
                <span>🧱</span>
                Building Materials
            </div>

            <div class="product">
                <span>🎨</span>
                Paint Supplies
            </div>

            <div class="product">
                <span>🔧</span>
                Tools & Equipment
            </div>

            <div class="product">
                <span>🏗️</span>
                Cement & Bricks
            </div>

            <div class="product">
                <span>🚰</span>
                Plumbing Supplies
            </div>

            <div class="product">
                <span>🪚</span>
                Construction Tools
            </div>
        </div>
    </section>

    <section class="slogan">
        "Building Your Dreams,<br>
        One Project at a Time!"
    </section>

    <section class="details">
        <h2>FIND OUR STORE</h2>

        <div class="detail">
            <span>📍</span>
            <div>
                <strong>ADDRESS</strong><br>
                Khayelitsha Mall, Shop No. 34,<br>
                Corner Walter Sisulu Road,<br>
                Khayelitsha, Cape Town, 7784.
            </div>
        </div>

        <div class="detail">
            <span>📞</span>
            <div>
                <strong>CONTACT NUMBER</strong><br>
                021 361 5000
            </div>
        </div>

        <div class="detail">
            <span>⭐</span>
            <div>
                <strong>CUSTOMER RATING</strong><br>
                4.2 out of 5 stars (30 reviews)
            </div>
        </div>
    </section>

    <section class="hours">
        <h2>🕒 OPENING HOURS</h2>
        <p>
            Please call 021 361 5000<br>
            to confirm today's trading hours.
        </p>
    </section>

    <section class="cta">
        <h2>VISIT US TODAY!</h2>
        <p>For your building and hardware needs.</p>

        <a class="phone" href="tel:0213615000">
            📞 CALL NOW
        </a>
    </section>

    <footer class="footer">
        <strong>KHAYELITSHA HARDWARE</strong><br>
        Your Trusted Local Hardware Store<br>
        Khayelitsha Mall • Cape Town
    </footer>

</div>

</body>
</html>
# Masixole
