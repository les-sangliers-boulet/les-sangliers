# les-sangliers
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Les Sangliers - Sport et convivialité</title>

<style>
* { box-sizing: border-box; }

body {
 margin: 0;
 font-family: Arial, sans-serif;
 background: #f5f1e6;
 color: #263d2b;
}

header {
 background: #193b29;
 color: white;
 padding: 22px;
 display: flex;
 justify-content: space-between;
 align-items: center;
 flex-wrap: wrap;
}

.logo {
 font-size: 25px;
 font-weight: bold;
}

nav {
 display: flex;
 flex-wrap: wrap;
 gap: 16px;
}

nav a {
 color: white;
 text-decoration: none;
 font-size: 14px;
 font-weight: bold;
}

nav a:hover { color: #f5a342; }

.hero {
 text-align: center;
 padding: 85px 20px;
 color: white;
 background: linear-gradient(135deg,#274d32,#66804b,#b38a51);
}

.hero h1 {
 font-size: clamp(40px,7vw,76px);
 margin: 15px 0;
}

.hero p {
 font-size: 21px;
}

.mascottes {
 font-size: 65px;
}

.btn {
 display: inline-block;
 background: #e87919;
 color: white;
 padding: 15px 28px;
 border-radius: 30px;
 text-decoration: none;
 font-weight: bold;
 margin-top: 20px;
}

section {
 max-width: 1100px;
 margin: auto;
 padding: 45px 20px;
 text-align: center;
}

h2 {
 font-size: 30px;
 color: #24452e;
}

.cards {
 display: grid;
 grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
 gap: 20px;
 margin-top: 30px;
}

.card {
 background: white;
 padding: 28px;
 border-radius: 16px;
 box-shadow: 0 4px 12px #00000012;
}

.card .emoji {
 font-size: 45px;
}

.card h3 {
 color: #315a3b;
}

.about {
 background: #e8e4d3;
 max-width: none;
}

footer {
 background: #193b29;
 color: white;
 text-align: center;
 padding: 30px;
}

@media(max-width:600px) {
 header { justify-content: center; gap: 15px; }
 nav { justify-content: center; }
}
</style>
</head>

<body>

<header>
<div class="logo">🐗 LES SANGLIERS</div>
<nav>
<a href="#accueil">Accueil</a>
<a href="#club">Le groupe</a>
<a href="#activites">Activités</a>
<a href="#sorties">Sorties</a>
<a href="#galerie">Galerie</a>
<a href="#contact">Contact</a>
</nav>
</header>

<div class="hero" id="accueil">
<div class="mascottes">🐗 🐗 🐗 🐱‍🚀</div>
<h1>LES SANGLIERS</h1>
<p>Sport, convivialité et bonne humeur !</p>
<p>Des aventures, des rencontres et du plaisir !</p>
<a class="btn" href="#club">Découvrir notre univers</a>
</div>

<section id="club">
<h2>Bienvenue chez les Sangliers !</h2>
<p>Un groupe d'amis réunis autour du sport, du partage et de la convivialité.</p>
<p>Ensemble, nous partageons nos aventures sportives et nos bons moments.</p>
</section>

<section id="activites">
<h2>Nos activités sportives</h2>
<div class="cards">
<div class="card">
<div class="emoji">🏃</div>
<h3>Course à pied</h3>
<p>Courses, entraînements et trails.</p>
</div>
<div class="card">
<div class="emoji">🚴</div>
<h3>Vélo</h3>
<p>Balades et aventures à deux roues.</p>
</div>
<div class="card">
<div class="emoji">🎿</div>
<h3>Ski</h3>
<p>Montagne et plaisirs de la glisse.</p>
</div>
<div class="card">
<div class="emoji">🌲</div>
<h3>Et bien plus !</h3>
<p>Toutes les disciplines et découvertes.</p>
</div>
</div>
</section>

<section class="about" id="sorties">
<h2>Nos sorties et rendez-vous</h2>
<p>Retrouvez nos aventures et événements sportifs.</p>
</section>

<section id="galerie">
<h2>Nos souvenirs</h2>
<p>Photos, affiches et moments inoubliables des Sangliers.</p>
</section>

<section id="contact">
<h2>Envie de nous rejoindre ?</h2>
<p>Le sport est encore plus sympa quand il se partage !</p>
</section>

<footer>
<p>🐗 LES SANGLIERS – Toujours dans la bonne humeur !</p>
<p>© 2026</p>
</footer>

</body>
</html>
