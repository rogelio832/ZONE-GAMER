# ZONE-GAMER<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GAMER UNIVERSE</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
scroll-behavior:smooth;
font-family:'Orbitron', sans-serif;
}

body{
background:linear-gradient(135deg,#050505,#0f0f0f,#190028);
color:white;
overflow-x:hidden;
}

/* Fondo */

body::before{
content:'';
position:fixed;
width:200%;
height:200%;
background:
radial-gradient(circle,#00ffff22 1px, transparent 1px);
background-size:40px 40px;
animation:fondo 20s linear infinite;
z-index:-1;
}

@keyframes fondo{
0%{
transform:translate(0,0);
}
100%{
transform:translate(-100px,-100px);
}
}

/* HEADER */

header{
text-align:center;
padding:60px 20px;
border-bottom:3px solid cyan;
box-shadow:0 0 20px cyan;
}

header h1{
font-size:65px;
color:cyan;
text-shadow:0 0 20px cyan;
}

header p{
margin-top:15px;
color:#ccc;
font-size:18px;
}

/* MENU */

nav{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:20px;
padding:25px;
}

nav a{
text-decoration:none;
color:white;
padding:12px 25px;
border:2px solid cyan;
border-radius:15px;
transition:.3s;
box-shadow:0 0 10px cyan;
}

nav a:hover{
background:cyan;
color:black;
transform:scale(1.1);
}

/* SECCIONES */

.seccion{
padding:70px 25px;
max-width:1200px;
margin:auto;
}

.card{
background:#111;
border:2px solid #ff00ff;
border-radius:25px;
overflow:hidden;
margin-bottom:40px;
box-shadow:0 0 20px #ff00ff55;
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
box-shadow:0 0 35px #ff00ff;
}

.card img{
width:100%;
height:400px;
object-fit:cover;
}

.card-content{
padding:30px;
}

.card h2{
color:cyan;
margin-bottom:20px;
font-size:35px;
}

.card p{
line-height:1.9;
color:#ddd;
font-size:16px;
}

/* BOTONES */

.boton{
display:inline-block;
margin-top:20px;
padding:14px 25px;
background:cyan;
color:black;
text-decoration:none;
font-weight:bold;
border-radius:15px;
transition:.3s;
}

.boton:hover{
background:#ff00ff;
color:white;
box-shadow:0 0 20px #ff00ff;
}

/* FAQ */

.faq{
margin-top:20px;
background:#1a1a1a;
padding:20px;
border-radius:15px;
border-left:5px solid cyan;
margin-bottom:20px;
}

/* GALERIA */

.galeria{
position:relative;
max-width:900px;
margin:auto;
overflow:hidden;
border-radius:20px;
border:2px solid cyan;
box-shadow:0 0 20px cyan;
}

.slides{
display:flex;
width:300%;
animation:slide 15s infinite;
}

.slides img{
width:100%;
height:500px;
object-fit:cover;
}

@keyframes slide{

0%{
transform:translateX(0%);
}

30%{
transform:translateX(0%);
}

35%{
transform:translateX(-100%);
}

65%{
transform:translateX(-100%);
}

70%{
transform:translateX(-200%);
}

100%{
transform:translateX(-200%);
}

}

/* TABLAS */

table{
width:100%;
border-collapse:collapse;
margin-top:20px;
}

table th,
table td{
border:1px solid cyan;
padding:15px;
text-align:center;
}

table th{
background:cyan;
color:black;
}

/* FOOTER */

footer{
text-align:center;
padding:35px;
border-top:3px solid cyan;
color:#aaa;
margin-top:40px;
}

</style>
</head>

<body>

<header>

<h1>🎮 GAMER UNIVERSE 🎮</h1>

<p>
Noticias, recomendaciones y el mundo gamer completo 🔥
</p>

</header>

<nav>

<a href="#historia">Historia</a>
<a href="#recomendaciones">Recomendaciones</a>
<a href="#galeria">Galería</a>
<a href="#esports">eSports</a>
<a href="#faq">Preguntas</a>

</nav>

<!-- HISTORIA -->

<section class="seccion" id="historia">

<div class="card">

<img src="https://images.unsplash.com/photo-1593305841991-05c297ba4575?q=80&w=1400&auto=format&fit=crop">

<div class="card-content">

<h2>🕹️ Historia gamer</h2>

<p>
Los videojuegos comenzaron como juegos arcade simples y actualmente
son una industria gigantesca con millones de jugadores alrededor del mundo.
</p>

<p>
Consolas como PlayStation, Xbox y Nintendo revolucionaron completamente
la forma de jugar.
</p>

<a class="boton" href="#recomendaciones">
Ver recomendaciones
</a>

</div>
</div>

</section>

<!-- RECOMENDACIONES -->

<section class="seccion" id="recomendaciones">

<div class="card">

<img src="https://images.unsplash.com/photo-1511882150382-421056c89033?q=80&w=1400&auto=format&fit=crop">

<div class="card-content">

<h2>🔥 Juegos recomendados</h2>

<div class="faq">
<h3>🎯 ¿Qué juego es mejor para jugar con amigos?</h3>
<p>
Minecraft y Fortnite son de los más recomendables porque puedes jugar
con amigos fácilmente y hay muchísimo contenido.
</p>
</div>

<div class="faq">
<h3>⚔️ ¿Qué juego tiene mejor historia?</h3>
<p>
Red Dead Redemption 2 es considerado uno de los mejores videojuegos
por su historia, personajes y mundo abierto.
</p>
</div>

<div class="faq">
<h3>💻 ¿Qué juego ocupa menos requisitos?</h3>
<p>
Minecraft, Roblox y Valorant funcionan incluso en computadoras no tan potentes.
</p>
</div>

<div class="faq">
<h3>🏆 ¿Qué juego competitivo recomiendan?</h3>
<p>
Valorant y Counter Strike 2 son de los shooters competitivos más populares actualmente.
</p>
</div>

</div>
</div>

</section>

<!-- GALERIA -->

<section class="seccion" id="galeria">

<h2 style="text-align:center; margin-bottom:30px;">
📸 Galería Gamer
</h2>

<div class="galeria">

<div class="slides">

<img src="https://images.unsplash.com/photo-1493711662062-fa541adb3fc8?q=80&w=1400&auto=format&fit=crop">

<img src="https://images.unsplash.com/photo-1511512578047-dfb367046420?q=80&w=1400&auto=format&fit=crop">

<img src="https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=1400&auto=format&fit=crop">

</div>

</div>

</section>

<!-- ESPORTS -->

<section class="seccion" id="esports">

<div class="card">

<img src="https://images.unsplash.com/photo-1548686304-89d188a80029?q=80&w=1400&auto=format&fit=crop">

<div class="card-content">

<h2>🏆 Mundo eSports</h2>

<p>
Los eSports son competencias profesionales donde equipos y jugadores
participan por premios millonarios.
</p>

<table>

<tr>
<th>Juego</th>
<th>Torneo famoso</th>
</tr>

<tr>
<td>Valorant</td>
<td>Champions</td>
</tr>

<tr>
<td>League of Legends</td>
<td>Worlds</td>
</tr>

<tr>
<td>CS2</td>
<td>Major</td>
</tr>

</table>

</div>
</div>

</section>

<!-- FAQ -->

<section class="seccion" id="faq">

<div class="card">

<img src="https://images.unsplash.com/photo-1603481546238-487240415921?q=80&w=1400&auto=format&fit=crop">

<div class="card-content">

<h2>❓ Preguntas frecuentes</h2>

<div class="faq">
<h3>🎮 ¿Los videojuegos ayudan?</h3>
<p>
Sí, pueden mejorar reflejos, creatividad y trabajo en equipo.
</p>
</div>

<div class="faq">
<h3>⌛ ¿Cuánto tiempo se recomienda jugar?</h3>
<p>
Lo ideal es jugar con descansos y mantener equilibrio con escuela,
ejercicio y sueño.
</p>
</div>

<div class="faq">
<h3>🧠 ¿Qué juego recomiendan para empezar?</h3>
<p>
Minecraft es perfecto para principiantes porque es fácil y divertido.
</p>
</div>

</div>
</div>

</section>

<footer>

<p>
© 2026 Gamer Universe | Página gamer mamalona 😎🔥
</p>

</footer>

</body>
</html>