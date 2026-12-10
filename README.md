<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Valentina Supino – Scrittrice, psichiatra</title>
<meta name="description" content="Opere di Valentina Supino: libri, articoli, traduzioni, presentazioni e recensioni.">
<style>
  :root{
    --bg:#faf6ef; --card:#fffdf9; --ink:#2a2420; --muted:#7a6d62;
    --accent:#8c3b2e; --accent-soft:#f1e1da; --line:#e6dccd;
  }
  @media (prefers-color-scheme: dark){
    :root{ --bg:#1c1816; --card:#26211e; --ink:#f0e8df; --muted:#b2a597; --accent:#e0907f; --accent-soft:#3b2924; --line:#3a332e; }
  }
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--ink);font-family:Georgia,"Times New Roman",serif;line-height:1.55}
  .wrap{max-width:1100px;margin:0 auto;padding:0 20px}
  header.hero{text-align:center;padding:48px 20px 28px;border-bottom:1px solid var(--line)}
  .portrait{width:170px;height:170px;border-radius:50%;object-fit:cover;border:4px solid var(--card);box-shadow:0 4px 18px rgba(0,0,0,.18);background:var(--accent-soft)}
  .hero h1{font-size:2.4rem;margin:18px 0 4px;letter-spacing:.5px}
  .hero .role{font-size:1.1rem;color:var(--accent);letter-spacing:3px;text-transform:uppercase;font-family:system-ui,sans-serif;font-size:.9rem}
  .filters{position:sticky;top:0;z-index:5;background:var(--bg);border-bottom:1px solid var(--line);padding:14px 0;font-family:system-ui,sans-serif}
  .filter-row{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin:6px 0}
  .filter-row .label{font-size:.78rem;text-transform:uppercase;letter-spacing:1.5px;color:var(--muted);min-width:70px}
  .chip{border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:999px;padding:6px 14px;font-size:.88rem;cursor:pointer;transition:.15s}
  .chip:hover{border-color:var(--accent)}
  .chip[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:#fff}
  .status{font-family:system-ui,sans-serif;font-size:.85rem;color:var(--muted);margin:18px 0 6px}
  h2.section{font-size:1.5rem;margin:34px 0 14px;border-bottom:2px solid var(--accent-soft);padding-bottom:6px}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:22px}
  .book{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden;display:flex;flex-direction:column}
  .cover-box{background:var(--accent-soft);display:flex;justify-content:center;padding:18px 0}
  .cover{width:150px;height:220px;object-fit:cover;border-radius:3px;box-shadow:0 6px 16px rgba(0,0,0,.28);background:#ddd}
  .cover-fallback{width:150px;height:220px;border-radius:3px;box-shadow:0 6px 16px rgba(0,0,0,.28);display:flex;align-items:center;justify-content:center;text-align:center;padding:12px;color:#fff;font-size:.95rem;font-weight:bold}
  .book-body{padding:16px 18px 18px;flex:1;display:flex;flex-direction:column;gap:8px}
  .book h3{margin:0;font-size:1.2rem}
  .meta{font-family:system-ui,sans-serif;font-size:.85rem;color:var(--muted)}
  .badges{display:flex;flex-wrap:wrap;gap:6px}
  .badge{font-family:system-ui,sans-serif;font-size:.72rem;padding:2px 9px;border-radius:999px;background:var(--accent-soft);color:var(--accent)}
  .badge.lang.active{background:var(--accent);color:#fff}
  .award{font-size:.9rem}
  .award::before{content:"🏆 "}
  .editions{font-size:.88rem;margin:0;padding-left:18px}
  .editions li.active{font-weight:bold;color:var(--accent)}
  details{font-family:system-ui,sans-serif;font-size:.86rem;border-top:1px solid var(--line);padding-top:6px}
  details summary{cursor:pointer;color:var(--accent);padding:3px 0}
  details ul{margin:6px 0 4px;padding-left:18px}
  details li{margin:2px 0}
  .articles{list-style:none;padding:0;margin:0}
  .articles li{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:10px 14px;margin-bottom:8px}
  .articles .t{font-weight:bold}
  .articles .r{font-size:.9rem;color:var(--muted);font-family:system-ui,sans-serif}
  .empty{text-align:center;color:var(--muted);padding:40px 0;font-style:italic}
  footer{text-align:center;color:var(--muted);font-family:system-ui,sans-serif;font-size:.8rem;padding:40px 20px}
</style>
</head>
<body>

<header class="hero">
  <img class="portrait" src="images/valentina-supino.jpg" alt="Ritratto di Valentina Supino"
       onerror="this.onerror=null;this.src=fallbackPortrait()">
  <h1>Valentina Supino</h1>
  <div class="role">Scrittrice · Psichiatra</div>
</header>

<div class="filters">
  <div class="wrap">
    <div class="filter-row" id="theme-row"><span class="label">Tema</span></div>
    <div class="filter-row" id="lang-row"><span class="label">Lingua</span></div>
  </div>
</div>

<main class="wrap">
  <div class="status" id="status"></div>

  <h2 class="section">Libri</h2>
  <div class="grid" id="books"></div>

  <h2 class="section" id="articles-title">Articoli</h2>
  <ul class="articles" id="articles"></ul>
</main>

<footer>Pagina dedicata alle opere di Valentina Supino</footer>

<script>
/* ------------------------------------------------------------------
   DATI  — per modificare contenuti basta intervenire qui.
   Le copertine vanno messe nella cartella images/covers/ con i nomi indicati.
------------------------------------------------------------------- */
const THEMES = {
  narrativa: "Narrativa",
  psico:     "Psicologia e psicoanalisi",
  memoria:   "Memoria, guerra e persecuzione",
  dosto:     "Dostoevskij e letteratura",
  arte:      "Arte e storia di famiglia",
  altro:     "Altri scritti"
};

const LANGS = {
  it: "Italiano", fr: "Français", es: "Español",
  pt: "Português", el: "Ελληνικά", ru: "Русский", en: "English"
};

const BOOKS = [
  {
    id: "nome-delle-serpi",
    title: "Il nome delle serpi",
    subtitle: "Le Nom des serpents",
    type: "Racconto", publisher: "Laterza, Bari", year: 1995,
    cover: "images/covers/il-nome-delle-serpi.jpg",
    themes: ["narrativa", "memoria"],
    editions: [
      { lang: "it", text: "Edizione italiana — Laterza, Bari, 1995" },
      { lang: "el", text: "Traduzione in greco — Éditions de l’Institut culturel italien, Salonicco, 1998" }
    ],
    awards: ["Premio letterario «Mario Tobino», novembre 1995"],
    events: [
      "Istituto Italiano di Cultura, Salonicco, settembre 1995",
      "Cabinet Voltaire, Bologna, dicembre 1995",
      "Libreria Seeber, Firenze, 1996",
      "Università degli Studi di Bari (con articolo su Corriere del Mezzogiorno)",
      "Conferenza su «Scrittura e Memoria» e presentazione della traduzione in greco, giugno 1997",
      "Centro Culturale Italiano di Parigi, con Jean-Michel Gardair e Maria Letizia Cravetto, 1998"
    ],
    reviews: []
  },
  {
    id: "enfant-mal-aime",
    title: "L’Enfant mal-aimé",
    subtitle: "",
    type: "Saggio", publisher: "Flammarion, Parigi", year: 1999, pages: "193 p.",
    cover: "images/covers/enfant-mal-aime.jpg",
    themes: ["psico"],
    editions: [
      { lang: "fr", text: "Edizione originale — Flammarion, Parigi, 1999, 193 p." },
      { lang: "es", text: "El niño mal amado — Ediciones Acento, Madrid, 2001" },
      { lang: "pt", text: "A criança mal amada — Ed. Nova Vega, Lisbona, 2005" }
    ],
    awards: [],
    events: [],
    reviews: [
      "Madame Figaro: intervista di Guillemette de Sairigné, 29 ottobre 1999",
      "Psychologies, novembre 1999",
      "Lunes, n. 11, 1999",
      "Rencontres, 1° dicembre 1999",
      "TV – Les Mots de minuit: intervista con Philippe Lefait, France 2, 17 novembre 1999",
      "Notes bibliographiques, gennaio 2000",
      "Esprit, febbraio 2000, p. 216",
      "Journal du Centre, 30 marzo 2000 (Salon des Dames de Nevers)",
      "Journal du Dimanche, 3 aprile 2000",
      "Le Lien social, 27 aprile 2000",
      "Lu pour vous, 2° trimestre 2000",
      "Nice-Matin, 18 giugno 2000",
      "Les Cahiers de l'enfance et de l'adolescence: intervista con S. Boukris, n. 10, settembre 2000",
      "Le Républicain Lorrain, 30 gennaio 2001",
      "Clefs de lecture pour le médico-social, luglio 2004"
    ]
  },
  {
    id: "habiter-maison",
    title: "Habiter sa maison intérieure",
    subtitle: "",
    type: "Saggio", publisher: "Fayard, Parigi", year: 2004, pages: "189 p.",
    cover: "images/covers/habiter-sa-maison-interieure.jpg",
    themes: ["psico"],
    editions: [
      { lang: "fr", text: "Edizione originale — Fayard, Parigi, 2004, 189 p." }
    ],
    awards: [],
    events: [],
    reviews: [
      "Le Républicain Lorrain, 30 maggio 2004",
      "Psychologies, ottobre 2004",
      "Nervure, ottobre 2004",
      "Nice-Matin, 5 dicembre 2005"
    ]
  },
  {
    id: "memorie-di-guerra",
    title: "Memorie di guerra e di persecuzione (1943-1944). Tre generazioni a confronto",
    subtitle: "",
    type: "Saggio", publisher: "Edizioni dell’Assemblea, Firenze", year: 2012,
    cover: "images/covers/memorie-di-guerra.jpg",
    themes: ["memoria", "arte"],
    editions: [
      { lang: "it", text: "Edizioni dell’Assemblea, Firenze, 2012" },
      { lang: "it", text: "Ristampa: Donne in guerra scrivono, prefazione di Dacia Maraini, Edizioni ASKA, Firenze, 2018" },
      { lang: "fr", text: "Trois générations de femmes dans la tourmente (trad. Eric Vial) — Presses Universitaires de Grenoble, 2018" }
    ],
    awards: [],
    events: [
      "Istituto Storico della Resistenza, Palazzo Bastogi, Firenze, con Marta Baiardi e Patrizia Gabrielli, 6 febbraio 2012",
      "Archiginnasio di Bologna, presentazione di Carlo Ginzburg, 16 maggio 2012",
      "Liceo Aristofane, Taranto: conversazione con gli studenti, 29 settembre 2012",
      "Archimovi, Biblioteca Civica Berio, Genova, 7 dicembre 2012",
      "Istituto Italiano di Cultura, Parigi, con Marina Valensise, 28 gennaio 2013",
      "Archivio di Stato, Firenze, 10 ottobre 2013",
      "Gerusalemme e Haifa (Società Dante Alighieri), 2-4 gennaio 2014",
      "Villa Bertelli, Forte dei Marmi, 2015",
      "Montevarchi, 8 marzo 2018",
      "Comune di Dicomano, 11 maggio 2018",
      "La Dispensa, Strada in Chianti, con Valdo Spini e Marta Baiardi, 27 giugno 2018",
      "Maison de l’Italie, Parigi, 6 marzo 2019",
      "Circolo Rosselli, con Sandra Bonsanti e Valdo Spini, 30 settembre 2019",
      "Rendez-vous de l’histoire, Blois, 9-13 ottobre 2019",
      "Università di Pisa, Palazzo Blu, 4 ottobre 2019",
      "Salon du livre de Versailles, 23-24 novembre 2019",
      "ANPI, Milano, 28 ottobre 2021",
      "Unicoop Coop.fi, Arezzo (Pomeriggi in Biblioteca), 21 aprile 2023"
    ],
    reviews: [
      "Il Secolo XIX, 7 dicembre 2012",
      "Viviana Agostini-Ouafi, in Transalpina, n. 16, 2013",
      "Patrizia Gabrielli, in Quale Storia, 2013",
      "Intervista su Radici, febbraio 2019, pp. 54-57",
      "Podcast su Fréquence protestante, novembre 2019"
    ]
  },
  {
    id: "nonna-alice",
    title: "Una nonna nel paese di Alice. In Versilia sulle orme del passato",
    subtitle: "",
    type: "Racconto", publisher: "Edizioni ASKA, Firenze", year: 2012,
    cover: "images/covers/una-nonna-nel-paese-di-alice.jpg",
    themes: ["narrativa", "arte"],
    editions: [
      { lang: "it", text: "Edizioni ASKA, Firenze, 2012" }
    ],
    awards: [],
    events: [
      "Archivio di Stato, Firenze, 10 ottobre 2013",
      "Villa Bertelli, Forte dei Marmi, 2015"
    ],
    reviews: []
  },
  {
    id: "dostoevskij",
    title: "I soggiorni di Dostoevskij in Europa e la loro influenza sulla sua opera",
    subtitle: "",
    type: "Saggio", publisher: "Edizioni LoGisma, Firenze", year: 2016,
    cover: "images/covers/dostoevskij-in-europa.jpg",
    themes: ["dosto"],
    editions: [
      { lang: "it", text: "Edizioni LoGisma, Firenze, 2016" },
      { lang: "ru", text: "Traduzione parziale di Stefano Aloe (Presidente della International Dostoevsky Society), pubblicata su Neizvestnyj Dostoevskij, 4 aprile 2019" }
    ],
    awards: ["Premio «Fiorino d’oro di Firenze», dicembre 2016"],
    events: [
      "Palazzo Strozzi / Gabinetto Vieusseux, con Carlo Sisi, Firenze, 15 settembre 2016",
      "Libreria Pellegrini, Pisa, con il Prof. Stefano Garzonio, 9 ottobre 2017",
      "Archiginnasio di Bologna, presentazione di Marco Bazzocchi, 24 settembre 2018",
      "Comune di Lucca (Sala Maria Elettra Martini), con Margherita Loy, 17 giugno 2019",
      "17ª Riunione della International Dostoevsky Society, Università di Boston, 14-17 luglio 2019"
    ],
    reviews: [
      "Laura Desideri, in Cultura Commestibile, ottobre 2016, p. 3",
      "La Repubblica (edizione di Firenze), 14 ottobre 2016",
      "Jordi Morillas, in Estudios Dostoievski, n. 3, gennaio-giugno 2020",
      "Podcast di Academia.edu"
    ]
  },
  {
    id: "edipo",
    title: "Edipo, storia di un infanticidio mancato",
    subtitle: "",
    type: "Saggio", publisher: "Edizioni ASKA, Firenze", year: 2019,
    cover: "images/covers/edipo.jpg",
    themes: ["psico", "dosto"],
    editions: [
      { lang: "it", text: "Edizioni ASKA, Firenze, 2019" }
    ],
    awards: [],
    events: [
      "Museo della Follia (Cavallerizza), Lucca, 7 settembre 2019",
      "Università di Pisa, con Maria Antonella Galanti, 24 settembre 2019"
    ],
    reviews: []
  },
  {
    id: "ombre-del-passato",
    title: "Ombre del passato",
    subtitle: "",
    type: "Romanzo", publisher: "Edizioni ASKA, Firenze", year: 2023,
    cover: "images/covers/ombre-del-passato.jpg",
    themes: ["narrativa", "memoria"],
    editions: [
      { lang: "it", text: "Edizioni ASKA, Firenze, 2023" }
    ],
    awards: [],
    events: [
      "Giornata della cultura ebraica: presentazione di Jenny Del Chiocca, 7 settembre 2023",
      "Palazzo Blu, Pisa, con Gabriella Puntoni, 7 settembre 2023",
      "Accademia Valdarnese del Poggio, Montevarchi, 16 settembre 2023",
      "Circolo Rosselli, con Valdo Spini e Sandra Bonsanti, 3 ottobre 2023",
      "Maison d’Italie, Parigi, con Fabrizio Franceschini e Paola Bassani, marzo 2024"
    ],
    reviews: [
      "Articolo su Mosaico, settembre 2023",
      "Articolo su Toscana Ebraica, luglio 2024"
    ]
  }
];

const ARTICLES = [
  /* Riviste italiane */
  { t: "Undici mesi", r: "«Il Ponte», vol. XLVII, n. 3, Vallecchi, Firenze, 1991, pp. 107-122", lang: "it", themes: ["altro"] },
  { t: "I tanti volti di Amelia Rosselli", r: "«Quaderni del Circolo Rosselli», anno XXXVI, fasc. 94, n. 3, 2006, pp. 75-80", lang: "it", themes: ["arte"] },
  { t: "Igino Benvenuto Supino visto dagli artisti del suo tempo", r: "in Igino Benvenuto Supino 1858-1940. Omaggio a un padre fondatore, Polistampa, Firenze, 2006, pp. 121-128", lang: "it", themes: ["arte"] },
  { t: "Giovanni Fattori e Igino Benvenuto Supino - lettere e quadri inediti", r: "«Nuovi Studi Livornesi», vol. XV, 2008, pp. 271-298", lang: "it", themes: ["arte"] },
  { t: "Il mondo di Supino (tre contributi)", r: "in Il metodo e il talento - Igino Benvenuto Supino, primo direttore del Bargello (1896-1906), catalogo della mostra, Museo Nazionale del Bargello, Firenze, 2010, pp. 147-168", lang: "it", themes: ["arte"] },
  { t: "Dostoïevski a Firenze e la scrittura dell'Idiota", r: "«Antologia Vieusseux», n. 46-47, Firenze, 2010, pp. 71-92", lang: "it", themes: ["dosto"] },
  { t: "L’origine di Giustizia e Libertà", r: "«Quaderni del Circolo Rosselli», anno XXXIV, fasc. 120, n. 4, 2014, pp. 137-139", lang: "it", themes: ["memoria"] },
  { t: "Igino Benvenuto Supino: gli anni giovanili", r: "in I Supino, una dinastia di ebrei pisani…, Biblioteca del Bollettino Storico Pisano, 3, 2015, pp. 107-114", lang: "it", themes: ["arte"] },
  { t: "Nuove scoperte sulle dimore fiorentine di Dostoevskij", r: "«Antologia Vieusseux», n. 66, Firenze, 2017, pp. 21-31", lang: "it", themes: ["dosto"] },
  { t: "Quando splende il sole è quasi il paradiso", r: "atti del convegno di Mosca del 22/04/2021, Dostoevskij e l’Italia (disponibile online)", lang: "it", themes: ["dosto"] },
  { t: "Dostoevskij a Firenze", r: "«Il Pagliaio», 1, 20, 24, pp. 4-5", lang: "it", themes: ["dosto"] },
  { t: "Ricordando Vincenzo Attanasio (testimonianza)", r: "in “Fecero la scelta giusta”. I poliziotti italiani che si opposero al nazifascismo…, Ufficio Storico della Polizia di Stato, Roma, 2025, p. 236", lang: "it", themes: ["memoria"] },
  { t: "Solo i vivi possono morire", r: "«Rivista italiana di cure palliative», Il Pensiero Scientifico Editore, febbraio 2027 (in uscita)", lang: "it", themes: ["psico"] },
  /* Inglese */
  { t: "When the sun shines it’s almost heaven", r: "«Language and Text», vol. 8, n. 1, pp. 69-75", lang: "en", themes: ["dosto"] },
  /* Francese */
  { t: "Deuil de l’enfant et maladie dépressive", r: "«Psychosomatique», Parigi, 13, 1988, pp. 69-74", lang: "fr", themes: ["psico"] },
  { t: "Les Récits Lazaréens", r: "«Psychiatrie Française», 2/2005, pp. 70-83", lang: "fr", themes: ["psico"] },
  { t: "Les représentations du sacrifice d’Isaac au risque de la psychanalyse", r: "«Bulletin de l’Association des historiens de l’Art italien», 12, 2006, pp. 68-75", lang: "fr", themes: ["psico", "arte"] },
  { t: "Leone Ambron et la Fondation Ambron Castiglioni", r: "«Bulletin de l’Association des historiens de l’Art italien», 14, 2008, pp. 105-107", lang: "fr", themes: ["arte"] },
  { t: "Les enfants face à la guerre", r: "in Récits de Guerre France-Italie, a cura di V. Agostini-Ouafi, E. Leroy du Cardonnay, C. Bérenger, Éditions INDIGO, 2015, pp. 229-235", lang: "fr", themes: ["memoria"] }
];

/* ------------------------------------------------------------------
   LOGICA
------------------------------------------------------------------- */
const state = { theme: "all", lang: "all" };
const $ = (id) => document.getElementById(id);
const esc = (s) => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

function fallbackPortrait(){
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="170" height="170"><rect width="170" height="170" fill="#e8d4cb"/><text x="50%" y="56%" text-anchor="middle" font-family="Georgia" font-size="60" fill="#8c3b2e">VS</text></svg>`;
  return "data:image/svg+xml;utf8," + encodeURIComponent(svg);
}

function coverFallbackHTML(title, i){
  const hues = [8, 28, 200, 160, 280, 340, 45, 100];
  const h = hues[i % hues.length];
  return `<div class="cover-fallback" style="background:linear-gradient(160deg,hsl(${h} 45% 38%),hsl(${h} 50% 22%))">${esc(title.length > 50 ? title.slice(0,48) + "…" : title)}</div>`;
}

function makeChips(rowId, entries, key){
  const row = $(rowId);
  const all = [["all", key === "theme" ? "Tutti" : "Tutte"], ...entries];
  all.forEach(([val, label]) => {
    const b = document.createElement("button");
    b.className = "chip"; b.type = "button";
    b.textContent = label; b.dataset.val = val;
    b.setAttribute("aria-pressed", val === "all");
    b.addEventListener("click", () => {
      state[key] = val;
      row.querySelectorAll(".chip").forEach(c => c.setAttribute("aria-pressed", c.dataset.val === val));
      render();
    });
    row.appendChild(b);
  });
}

function listBlock(title, items){
  if (!items.length) return "";
  return `<details><summary>${title} (${items.length})</summary><ul>${items.map(i => `<li>${esc(i)}</li>`).join("")}</ul></details>`;
}

function bookCard(b, idx){
  const langs = [...new Set(b.editions.map(e => e.lang))];
  const badges = [
    ...b.themes.map(t => `<span class="badge">${esc(THEMES[t])}</span>`),
    ...langs.map(l => `<span class="badge lang ${state.lang === l ? "active" : ""}">${esc(LANGS[l])}</span>`)
  ].join("");
  const editions = b.editions.map(e =>
    `<li class="${state.lang === e.lang ? "active" : ""}">${esc(e.text)} <span class="meta">[${esc(LANGS[e.lang])}]</span></li>`
  ).join("");
  const el = document.createElement("article");
  el.className = "book";
  el.innerHTML = `
    <div class="cover-box"></div>
    <div class="book-body">
      <h3>${esc(b.title)}</h3>
      ${b.subtitle ? `<div class="meta"><em>${esc(b.subtitle)}</em></div>` : ""}
      <div class="meta">${esc(b.type)} · ${esc(b.publisher)} · ${b.year}${b.pages ? " · " + esc(b.pages) : ""}</div>
      <div class="badges">${badges}</div>
      ${b.awards.map(a => `<div class="award">${esc(a)}</div>`).join("")}
      <ul class="editions">${editions}</ul>
      ${listBlock("Presentazioni ed eventi", b.events)}
      ${listBlock("Recensioni, interviste e media", b.reviews)}
    </div>`;
  const box = el.querySelector(".cover-box");
  const img = new Image();
  img.className = "cover";
  img.alt = "Copertina: " + b.title;
  img.loading = "lazy";
  img.onerror = () => { box.innerHTML = coverFallbackHTML(b.title, idx); };
  img.src = b.cover;
  box.appendChild(img);
  return el;
}

function render(){
  const books = BOOKS
    .map((b, i) => ({ b, i }))
    .filter(({ b }) =>
      (state.theme === "all" || b.themes.includes(state.theme)) &&
      (state.lang === "all" || b.editions.some(e => e.lang === state.lang)));

  const arts = ARTICLES.filter(a =>
    (state.theme === "all" || a.themes.includes(state.theme)) &&
    (state.lang === "all" || a.lang === state.lang));

  const grid = $("books");
  grid.innerHTML = "";
  if (!books.length) grid.innerHTML = `<div class="empty" style="grid-column:1/-1">Nessun libro corrisponde a questa selezione.</div>`;
  books.forEach(({ b, i }) => grid.appendChild(bookCard(b, i)));

  $("articles").innerHTML = arts.length
    ? arts.map(a => `<li><div class="t">${esc(a.t)}</div><div class="r">${esc(a.r)} · <span class="badge">${esc(LANGS[a.lang])}</span></div></li>`).join("")
    : `<li class="empty">Nessun articolo corrisponde a questa selezione.</li>`;

  $("status").textContent =
    `${books.length} ${books.length === 1 ? "libro" : "libri"} e ${arts.length} ${arts.length === 1 ? "articolo" : "articoli"}` +
    (state.theme !== "all" ? ` · tema: ${THEMES[state.theme]}` : "") +
    (state.lang !== "all" ? ` · lingua: ${LANGS[state.lang]}` : "");
}

makeChips("theme-row", Object.entries(THEMES), "theme");
makeChips("lang-row", Object.entries(LANGS), "lang");
render();
</script>
</body>
</html>
