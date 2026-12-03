# mundo-futbol
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Mundo Fútbol: historia, equipos, jugadores, ligas y torneos del fútbol.">
<title>Mundo Fútbol | Todo sobre el soccer</title>
<style>
:root{--bg:#07140f;--panel:#10251b;--panel2:#163323;--green:#75e09a;--lime:#b6f36b;--text:#f4f8f4;--muted:#b3c5b8;--line:#294535}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:82px}body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,Helvetica,sans-serif;line-height:1.6}
header{position:sticky;top:0;z-index:10;background:#081710ed;border-bottom:1px solid var(--line);backdrop-filter:blur(12px)}
.nav{max-width:1120px;margin:auto;padding:13px 22px;display:flex;align-items:center;justify-content:space-between;gap:18px}
.logo{font-size:1.2rem;font-weight:900;letter-spacing:.5px;color:var(--text);text-decoration:none}.logo span{color:var(--green)}
nav{display:flex;gap:17px;align-items:center;flex-wrap:wrap}nav a{color:var(--muted);text-decoration:none;font-size:.92rem}nav a:hover{color:var(--lime)}
.menu-btn{display:none;background:var(--panel2);border:1px solid var(--line);color:white;border-radius:9px;padding:8px 11px}
.hero{min-height:440px;display:flex;align-items:center;background:linear-gradient(90deg,#06130fee 0%,#06130fb8 55%,#06130f55),url('https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=1800&q=85') center/cover}
.hero-inner{max-width:1120px;width:100%;margin:auto;padding:76px 22px}
.eyebrow{color:var(--lime);font-weight:800;text-transform:uppercase;letter-spacing:2px;font-size:.78rem}
h1{font-size:clamp(2.6rem,6vw,5rem);line-height:1.02;max-width:700px;margin:14px 0}.hero p{max-width:580px;color:#d7e5da;font-size:1.08rem}
.btn{display:inline-block;background:var(--green);color:#092015;padding:12px 19px;border-radius:9px;text-decoration:none;font-weight:800;border:0;cursor:pointer}.btn:hover{background:var(--lime)}
main{max-width:1120px;margin:auto;padding:42px 22px 70px}.section{margin:30px 0 58px}.section-head{display:flex;align-items:end;justify-content:space-between;gap:20px;margin-bottom:20px}
h2{font-size:2rem;margin:0 0 5px}.muted{color:var(--muted);margin:0}
.index{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}.index a{padding:17px;background:var(--panel);border:1px solid var(--line);border-radius:12px;color:var(--text);text-decoration:none;font-weight:700}.index a:hover{border-color:var(--green);transform:translateY(-2px)}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}.card{background:var(--panel);border:1px solid var(--line);border-radius:15px;overflow:hidden}.card img{width:100%;height:170px;object-fit:cover;display:block}.card-body{padding:17px}.tag{font-size:.72rem;color:var(--lime);text-transform:uppercase;font-weight:800;letter-spacing:1px}.card h3{margin:5px 0 7px;font-size:1.2rem}.card p{color:var(--muted);margin:0 0 12px}.card a{color:var(--green);font-weight:700;text-decoration:none}
.searchbar{display:flex;gap:10px;margin:16px 0}.searchbar input{width:100%;padding:13px 15px;border-radius:9px;border:1px solid var(--line);background:var(--panel);color:white;font-size:1rem}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0 18px}.filter{border:1px solid var(--line);background:var(--panel);color:var(--muted);padding:8px 13px;border-radius:30px;cursor:pointer}.filter.active,.filter:hover{background:var(--green);color:#092015;border-color:var(--green)}
.info{background:linear-gradient(135deg,#143824,#10251b);border:1px solid var(--line);padding:24px;border-radius:15px}.info ul{color:var(--muted);padding-left:20px}
form{display:grid;gap:12px;max-width:620px}form input,form textarea{padding:12px;border:1px solid var(--line);border-radius:8px;background:var(--panel);color:white;font:inherit}form textarea{min-height:110px;resize:vertical}#form-msg{color:var(--lime);min-height:24px}
footer{border-top:1px solid var(--line);padding:25px 22px;text-align:center;color:var(--muted)}
.hidden{display:none!important}
@media(max-width:760px){.menu-btn{display:block}nav{display:none;position:absolute;top:60px;left:0;right:0;background:#081710;padding:18px 22px;border-bottom:1px solid var(--line);flex-direction:column;align-items:flex-start}nav.open{display:flex}.index{grid-template-columns:repeat(2,1fr)}.cards{grid-template-columns:1fr 1fr}.hero{min-height:390px}}
@media(max-width:520px){.cards{grid-template-columns:1fr}.section-head{display:block}.index a{padding:13px}}
</style>
</head>
<body>
<header><div class="nav">
<a class="logo" href="#inicio">⚽ MUNDO <span>FÚTBOL</span></a>
<button class="menu-btn" id="menuBtn" aria-label="Abrir menú">☰ Menú</button>
<nav id="nav"><a href="#inicio">Inicio</a><a href="#historia">Historia</a><a href="#equipos">Equipos</a><a href="#jugadores">Jugadores</a><a href="#ligas">Ligas</a><a href="#torneos">Torneos</a><a href="#contacto">Contacto</a></nav>
</div></header>
<section class="hero" id="inicio"><div class="hero-inner">
<div class="eyebrow">La pasión que nos une</div><h1>EL FÚTBOL SE VIVE AQUÍ.</h1>
<p>Descubre la historia, los equipos, las grandes figuras y las competiciones que hacen del fútbol uno de los deportes más emocionantes del mundo.</p>
<a class="btn" href="#categorias">Explorar la página ↓</a>
</div></section>
<main>
<section class="section" id="categorias"><div class="section-head"><div><div class="eyebrow">Navega por el sitio</div><h2>Índice de contenidos</h2><p class="muted">Selecciona una categoría para ir directamente a ella.</p></div></div>
<div class="index">
<a href="#historia">01 · Historia del fútbol</a><a href="#equipos">02 · Equipos</a><a href="#jugadores">03 · Jugadores</a><a href="#ligas">04 · Ligas</a><a href="#torneos">05 · Torneos</a><a href="#datos">06 · Datos interesantes</a><a href="#noticias">07 · Actualidad</a><a href="#contacto">08 · Contacto</a>
</div></section>
<section class="section" id="historia"><div class="eyebrow">Conoce sus orígenes</div><h2>Historia del fútbol</h2>
<div class="info"><p>El fútbol moderno tomó forma en Inglaterra durante el siglo XIX. En 1863 se fundó la Football Association, que ayudó a establecer reglas comunes para el juego. Con el paso del tiempo, el deporte se extendió por el mundo y se convirtió en una actividad seguida por millones de personas.</p><p>Actualmente se juega en clubes, escuelas y selecciones nacionales. Su atractivo está en el trabajo en equipo, la estrategia, la habilidad y la emoción de cada partido.</p></div></section>
<section class="section" id="equipos"><div class="eyebrow">Clubes destacados</div><h2>Equipos de fútbol</h2><p class="muted">Algunos clubes reconocidos internacionalmente.</p>
<div class="cards">
<article class="card"><img src="https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=800&q=80" alt="Estadio de fútbol"><div class="card-body"><span class="tag">España</span><h3>Real Madrid</h3><p>Club de Madrid conocido por su historia en competiciones europeas.</p></div></article>
<article class="card"><img src="https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=800&q=80" alt="Cancha de fútbol"><div class="card-body"><span class="tag">España</span><h3>FC Barcelona</h3><p>Equipo de Barcelona con una identidad futbolística muy reconocida.</p></div></article>
<article class="card"><img src="https://images.unsplash.com/photo-1459865264687-595d652de67e?auto=format&fit=crop&w=800&q=80" alt="Estadio lleno"><div class="card-body"><span class="tag">México</span><h3>Club América</h3><p>Uno de los clubes con mayor afición e historia del fútbol mexicano.</p></div></article>
</div></section>
<section class="section" id="jugadores"><div class="eyebrow">Figuras del deporte</div><h2>Jugadores</h2><p class="muted">Busca un nombre o filtra por categoría.</p>
<div class="searchbar"><input id="searchInput" type="search" placeholder="Buscar jugador o equipo..." aria-label="Buscar jugador o equipo"></div>
<div class="filters"><button class="filter active" data-filter="todos">Todos</button><button class="filter" data-filter="delantero">Delanteros</button><button class="filter" data-filter="mediocampista">Mediocampistas</button><button class="filter" data-filter="portero">Porteros</button></div>
<div class="cards" id="playerCards">
<article class="card player" data-type="delantero"><div class="card-body"><span class="tag">Delantero</span><h3>Lionel Messi</h3><p>Futbolista argentino reconocido por su creatividad, control y capacidad goleadora.</p></div></article>
<article class="card player" data-type="delantero"><div class="card-body"><span class="tag">Delantero</span><h3>Cristiano Ronaldo</h3><p>Futbolista portugués conocido por su potencia, disciplina y capacidad goleadora.</p></div></article>
<article class="card player" data-type="mediocampista"><div class="card-body"><span class="tag">Mediocampista</span><h3>Luka Modrić</h3><p>Jugador croata destacado por su visión de juego y distribución del balón.</p></div></article>
<article class="card player" data-type="portero"><div class="card-body"><span class="tag">Portero</span><h3>Guillermo Ochoa</h3><p>Guardameta mexicano conocido por sus actuaciones con la selección nacional.</p></div></article>
</div><p id="noResults" class="muted hidden">No se encontraron resultados.</p></section>
<section class="section" id="ligas"><div class="eyebrow">Fútbol nacional e internacional</div><h2>Ligas populares</h2><div class="cards">
<article class="card"><div class="card-body"><span class="tag">México</span><h3>Liga MX</h3><p>Principal competición de clubes del fútbol mexicano.</p></div></article>
<article class="card"><div class="card-body"><span class="tag">Inglaterra</span><h3>Premier League</h3><p>Una de las ligas más seguidas y competitivas del mundo.</p></div></article>
<article class="card"><div class="card-body"><span class="tag">España</span><h3>LaLiga</h3><p>Competición española en la que participan clubes históricos.</p></div></article>
</div></section>
<section class="section" id="torneos"><div class="eyebrow">Grandes competiciones</div><h2>Torneos importantes</h2><div class="cards">
<article class="card"><div class="card-body"><span class="tag">Selecciones</span><h3>Copa Mundial</h3><p>Competición internacional organizada por la FIFA que reúne selecciones nacionales.</p></div></article>
<article class="card"><div class="card-body"><span class="tag">Clubes</span><h3>UEFA Champions League</h3><p>Torneo europeo en el que compiten clubes de distintas ligas.</p></div></article>
<article class="card"><div class="card-body"><span class="tag">América</span><h3>Copa Libertadores</h3><p>Uno de los campeonatos de clubes más importantes de Sudamérica.</p></div></article>
</div></section>
<section class="section" id="datos"><div class="eyebrow">¿Sabías que...?</div><h2>Datos interesantes</h2><div class="info"><ul><li>Un partido profesional normalmente dura 90 minutos, dividido en dos tiempos.</li><li>Cada equipo inicia el partido con 11 jugadores en el campo.</li><li>El árbitro es responsable de aplicar las reglas durante el encuentro.</li><li>La tarjeta amarilla es una advertencia y la roja significa expulsión.</li></ul></div></section>
<section class="section" id="noticias"><div class="eyebrow">Mantente informado</div><h2>Actualidad del fútbol</h2><div class="info"><p>Esta sección está preparada para agregar noticias, resultados, entrevistas y novedades de tus equipos favoritos. Para publicar información actualizada, agrega aquí artículos con su fecha y fuente.</p></div></section>
<section class="section" id="contacto"><div class="eyebrow">Escríbenos</div><h2>Contacto</h2><p class="muted">Este formulario comprueba los datos y muestra una confirmación en esta página.</p>
<form id="contactForm"><input id="name" type="text" placeholder="Tu nombre" required><input id="email" type="email" placeholder="Tu correo electrónico" required><textarea id="message" placeholder="Escribe tu mensaje..." required></textarea><button class="btn" type="submit">Enviar mensaje</button><div id="form-msg" role="status"></div></form></section>
</main>
<footer>© 2026 Mundo Fútbol · Página creada para compartir la pasión por el soccer.</footer>
<script>
const menuBtn=document.getElementById('menuBtn'),nav=document.getElementById('nav');
menuBtn.addEventListener('click',()=>nav.classList.toggle('open'));
nav.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>nav.classList.remove('open')));
let currentFilter='todos';
const search=document.getElementById('searchInput');
function filterPlayers(){
 const q=search.value.toLowerCase().trim();let visible=0;
 document.querySelectorAll('.player').forEach(card=>{
  const matchType=currentFilter==='todos'||card.dataset.type===currentFilter;
  const matchText=card.textContent.toLowerCase().includes(q);
  const show=matchType&&matchText;card.classList.toggle('hidden',!show);if(show)visible++;
 });
 document.getElementById('noResults').classList.toggle('hidden',visible!==0);
}
search.addEventListener('input',filterPlayers);
document.querySelectorAll('.filter').forEach(btn=>btn.addEventListener('click',()=>{
 document.querySelectorAll('.filter').forEach(b=>b.classList.remove('active'));
 btn.classList.add('active');currentFilter=btn.dataset.filter;filterPlayers();
}));
document.getElementById('contactForm').addEventListener('submit',e=>{
 e.preventDefault();document.getElementById('form-msg').textContent='¡Gracias, '+document.getElementById('name').value+'! El formulario se validó correctamente. Para recibir mensajes reales, conecta este formulario a un servicio de envío.';
 e.target.reset();
});
</script>
</body></html>