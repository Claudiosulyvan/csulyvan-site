# csulyvan-site
Couverture charpente 
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>C.Sulyvan Couverture - Couvreur & Charpentier</title>

<style>
body {
    margin:0;
    font-family:Arial, sans-serif;
    background:#0a0a0a;
    color:white;
}

/* HEADER */
header {
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px 40px;
    background:black;
}

header img {
    width:70px;
}

nav a {
    color:#39ff14;
    margin:15px;
    text-decoration:none;
    font-weight:bold;
}

/* HERO */
.hero {
    background:url('https://images.unsplash.com/photo-1590650153855-d9e808231d41?q=80&w=2070') center/cover;
    padding:120px 40px;
}

.hero h1 {
    font-size:50px;
}

.green {
    color:#39ff14;
}

.btn {
    display:inline-block;
    margin-top:20px;
    padding:15px 30px;
    background:#39ff14;
    color:black;
    text-decoration:none;
    font-weight:bold;
    border-radius:5px;
}

/* SERVICES */
.section {
    padding:60px 20px;
    text-align:center;
}

.services {
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
}

.card {
    background:#111;
    margin:15px;
    width:260px;
    border-radius:10px;
    overflow:hidden;
}

.card img {
    width:100%;
    height:160px;
    object-fit:cover;
}

.card h3 {
    padding:10px;
}

/* STATS */
.stats {
    display:flex;
    justify-content:space-around;
    background:#111;
    padding:30px;
    flex-wrap:wrap;
}

/* CONTACT */
.contact {
    background:#111;
    padding:50px;
    text-align:center;
}

footer {
    background:black;
    padding:20px;
    text-align:center;
}
</style>
</head>

<body>

<header>
    <img src="logo.png">
    <nav>
        <a href="#">Accueil</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero">
    <h1>Votre expert en <span class="green">toiture & charpente</span></h1>
    <p>Intervention rapide à Saint-Médard-en-Jalles</p>
    <a href="tel:0644109129" class="btn">📞 06 44 10 91 29</a>
</section>

<section class="section" id="services">
    <h2>Nos services</h2>

    <div class="services">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c">
            <h3>Couverture</h3>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1581578731548-c64695cc6952">
            <h3>Charpente</h3>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1621905252507-b35492cc74b4">
            <h3>Zinguerie</h3>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1599422314077-f4dfdaa4cd8b">
            <h3>Nettoyage toiture</h3>
        </div>

    </div>
</section>

<section class="stats">
    <div>10+ ans d’expérience</div>
    <div>250+ chantiers</div>
    <div>100% clients satisfaits</div>
</section>

<section class="contact" id="contact">
    <h2>Contact</h2>
    <p>📍 Saint-Médard-en-Jalles</p>
    <p>📞 06 44 10 91 29</p>
    <a href="tel:0644109129" class="btn">Demander un devis</a>
</section>

<footer>
    <p>© C.Sulyvan Couverture</p>
</footer>

</body>
</html>
