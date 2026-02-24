# Sam
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz Plantin – Votre Truffe Idéale</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --noir: #0d0b08;
    --truffe: #1a1208;
    --or: #c9a84c;
    --or-clair: #e8cb7a;
    --beige: #f5ede0;
    --beige-fonce: #e8d8c0;
    --blanc: #faf7f2;
    --texte: #2a2018;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Montserrat', sans-serif;
    background: var(--blanc);
    color: var(--texte);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* BANNIÈRE INTRO */
  .quiz-hero {
    background: var(--truffe);
    position: relative;
    overflow: hidden;
    padding: 70px 40px 60px;
    text-align: center;
  }

  .quiz-hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at 50% 0%, rgba(201,168,76,0.18) 0%, transparent 70%);
  }

  .quiz-hero::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--or), transparent);
  }

  .hero-eyebrow {
    font-family: 'Montserrat', sans-serif;
    font-weight: 300;
    font-size: 10px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--or);
    margin-bottom: 20px;
    opacity: 0;
    animation: fadeUp 0.8s 0.2s forwards;
  }

  .hero-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(38px, 6vw, 64px);
    font-weight: 300;
    color: var(--blanc);
    line-height: 1.1;
    margin-bottom: 16px;
    opacity: 0;
    animation: fadeUp 0.8s 0.4s forwards;
  }

  .hero-title em {
    font-style: italic;
    color: var(--or-clair);
  }

  .hero-sub {
    font-weight: 300;
    font-size: 13px;
    letter-spacing: 1px;
    color: rgba(245,237,224,0.65);
    max-width: 480px;
    margin: 0 auto;
    line-height: 1.8;
    opacity: 0;
    animation: fadeUp 0.8s 0.6s forwards;
  }

  .or-line {
    width: 40px;
    height: 1px;
    background: var(--or);
    margin: 24px auto 28px;
    opacity: 0;
    animation: fadeUp 0.8s 0.5s forwards;
  }

  /* WRAPPER QUIZ */
  .quiz-wrapper {
    max-width: 720px;
    margin: 0 auto;
    padding: 60px 24px 80px;
  }

  /* PROGRESS */
  .progress-bar {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 48px;
  }

  .progress-track {
    flex: 1;
    height: 2px;
    background: var(--beige-fonce);
    border-radius: 2px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--or), var(--or-clair));
    border-radius: 2px;
    transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  }

  .progress-label {
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--or);
    font-weight: 500;
    white-space: nowrap;
  }

  /* QUESTION */
  .question-card {
    display: none;
    animation: slideIn 0.5s cubic-bezier(0.4, 0, 0.2, 1) forwards;
  }

  .question-card.active { display: block; }

  .question-number {
    font-family: 'Cormorant Garamond', serif;
    font-size: 13px;
    color: var(--or);
    letter-spacing: 2px;
    margin-bottom: 12px;
    font-weight: 400;
  }

  .question-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(26px, 4vw, 36px);
    font-weight: 300;
    line-height: 1.25;
    color: var(--truffe);
    margin-bottom: 40px;
  }

  .question-text em {
    font-style: italic;
    color: #6b4c1e;
  }

  /* OPTIONS */
  .options-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
  }

  @media (max-width: 520px) {
    .options-grid { grid-template-columns: 1fr; }
  }

  .option-btn {
    background: white;
    border: 1.5px solid var(--beige-fonce);
    border-radius: 4px;
    padding: 22px 24px;
    text-align: left;
    cursor: pointer;
    transition: all 0.25s ease;
    position: relative;
    overflow: hidden;
  }

  .option-btn::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(201,168,76,0.06), transparent);
    opacity: 0;
    transition: opacity 0.25s ease;
  }

  .option-btn:hover {
    border-color: var(--or);
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(201,168,76,0.15);
  }

  .option-btn:hover::before { opacity: 1; }

  .option-btn.selected {
    border-color: var(--or);
    background: linear-gradient(135deg, rgba(201,168,76,0.08), rgba(232,203,122,0.04));
    box-shadow: 0 4px 16px rgba(201,168,76,0.2);
  }

  .option-icon {
    font-size: 22px;
    margin-bottom: 10px;
    display: block;
  }

  .option-label {
    font-family: 'Cormorant Garamond', serif;
    font-size: 17px;
    font-weight: 600;
    color: var(--truffe);
    display: block;
    margin-bottom: 4px;
  }

  .option-desc {
    font-size: 11px;
    font-weight: 300;
    color: #7a6a55;
    letter-spacing: 0.3px;
    line-height: 1.5;
  }

  /* NAVIGATION */
  .nav-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 40px;
  }

  .btn-back {
    background: none;
    border: none;
    font-family: 'Montserrat', sans-serif;
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #9a8870;
    cursor: pointer;
    padding: 8px 0;
    transition: color 0.2s;
  }

  .btn-back:hover { color: var(--truffe); }

  .btn-next {
    background: var(--truffe);
    color: var(--or-clair);
    border: none;
    font-family: 'Montserrat', sans-serif;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 16px 36px;
    cursor: pointer;
    transition: all 0.25s ease;
    position: relative;
    overflow: hidden;
  }

  .btn-next::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(201,168,76,0.15), transparent);
    opacity: 0;
    transition: opacity 0.25s;
  }

  .btn-next:hover { 
    background: #2a1e0a;
    transform: translateY(-1px);
    box-shadow: 0 8px 20px rgba(13,11,8,0.3);
  }

  .btn-next:hover::after { opacity: 1; }
  .btn-next:disabled { opacity: 0.35; cursor: not-allowed; transform: none; }

  /* RÉSULTAT */
  .result-card {
    display: none;
    text-align: center;
    animation: fadeUp 0.7s forwards;
  }

  .result-card.active { display: block; }

  .result-badge {
    display: inline-block;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--or);
    border: 1px solid rgba(201,168,76,0.4);
    padding: 8px 20px;
    margin-bottom: 28px;
  }

  .result-truffe-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(42px, 7vw, 72px);
    font-weight: 300;
    color: var(--truffe);
    line-height: 1;
    margin-bottom: 8px;
  }

  .result-truffe-name em {
    font-style: italic;
    color: #6b4c1e;
  }

  .result-latin {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 15px;
    color: #9a8870;
    margin-bottom: 32px;
    letter-spacing: 1px;
  }

  .result-divider {
    width: 60px;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--or), transparent);
    margin: 0 auto 32px;
  }

  .result-desc {
    font-family: 'Cormorant Garamond', serif;
    font-size: 19px;
    font-weight: 300;
    line-height: 1.75;
    color: #3a2e1e;
    max-width: 540px;
    margin: 0 auto 40px;
  }

  .result-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: center;
    margin-bottom: 44px;
  }

  .tag {
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    background: var(--beige);
    border: 1px solid var(--beige-fonce);
    color: #6b4c1e;
    padding: 8px 16px;
  }

  .result-cta {
    display: inline-block;
    background: var(--truffe);
    color: var(--or-clair);
    font-family: 'Montserrat', sans-serif;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 18px 48px;
    text-decoration: none;
    cursor: pointer;
    border: none;
    transition: all 0.25s;
    margin-bottom: 20px;
  }

  .result-cta:hover {
    background: #2a1e0a;
    box-shadow: 0 8px 24px rgba(13,11,8,0.3);
    transform: translateY(-2px);
  }

  .result-retry {
    display: block;
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #9a8870;
    background: none;
    border: none;
    cursor: pointer;
    margin: 16px auto 0;
    transition: color 0.2s;
  }

  .result-retry:hover { color: var(--truffe); }

  /* NOTE PLACEMENT */
  .placement-note {
    background: linear-gradient(135deg, var(--truffe), #2a1a06);
    color: var(--beige);
    padding: 28px 36px;
    margin: 0 auto;
    max-width: 720px;
    border-left: 3px solid var(--or);
    margin-bottom: 0;
  }

  .placement-note p {
    font-size: 12px;
    letter-spacing: 0.5px;
    line-height: 1.8;
    font-weight: 300;
  }

  .placement-note strong {
    color: var(--or-clair);
    font-weight: 500;
  }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @keyframes slideIn {
    from { opacity: 0; transform: translateX(30px); }
    to { opacity: 1; transform: translateX(0); }
  }
</style>
</head>
<body>

<!-- HERO -->
<div class="quiz-hero">
  <p class="hero-eyebrow">Plantin · Depuis 1930</p>
  <h1 class="hero-title">Quelle truffe est<br><em>faite pour vous ?</em></h1>
  <div class="or-line"></div>
  <p class="hero-sub">Répondez à 5 questions et découvrez la truffe Plantin qui correspond à votre univers, votre palais et vos envies.</p>
</div>

<!-- QUIZ -->
<div class="quiz-wrapper">

  <!-- PROGRESS -->
  <div class="progress-bar">
    <div class="progress-track">
      <div class="progress-fill" id="progressFill" style="width: 0%"></div>
    </div>
    <span class="progress-label" id="progressLabel">Question 1/5</span>
  </div>

  <!-- Q1 -->
  <div class="question-card active" id="q1">
    <p class="question-number">01 —</p>
    <h2 class="question-text">Comment décririez-vous votre rapport<br>à <em>la gastronomie</em> ?</h2>
    <div class="options-grid">
      <button class="option-btn" onclick="select(this, 'noir')">
        <span class="option-icon">🍽️</span>
        <span class="option-label">Passionné averti</span>
        <span class="option-desc">Je cuisine avec soin, j'explore les grands produits et les accords subtils.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'ete')">
        <span class="option-icon">👨‍🍳</span>
        <span class="option-label">Curieux explorateur</span>
        <span class="option-desc">J'aime découvrir de nouveaux ingrédients et surprendre mes convives.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'bourgogne')">
        <span class="option-icon">🎁</span>
        <span class="option-label">Amateur de belles choses</span>
        <span class="option-desc">Je cherche des produits d'exception pour offrir ou me faire plaisir.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'blanche')">
        <span class="option-icon">💎</span>
        <span class="option-label">Collectionneur d'exception</span>
        <span class="option-desc">Je recherche le produit le plus rare et le plus précieux qui soit.</span>
      </button>
    </div>
    <div class="nav-row">
      <span></span>
      <button class="btn-next" id="next1" onclick="nextQ(1)" disabled>Suivant →</button>
    </div>
  </div>

  <!-- Q2 -->
  <div class="question-card" id="q2">
    <p class="question-number">02 —</p>
    <h2 class="question-text">Quelle intensité d'arôme<br>vous <em>attire le plus</em> ?</h2>
    <div class="options-grid">
      <button class="option-btn" onclick="select(this, 'noir')">
        <span class="option-icon">🌑</span>
        <span class="option-label">Puissant & envoûtant</span>
        <span class="option-desc">Des arômes profonds, terreux, qui envahissent toute la pièce.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'bourgogne')">
        <span class="option-icon">🌔</span>
        <span class="option-label">Complexe & équilibré</span>
        <span class="option-desc">Un bouquet élégant avec des notes boisées et légèrement musquées.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'ete')">
        <span class="option-icon">🌤️</span>
        <span class="option-label">Délicat & frais</span>
        <span class="option-desc">Des parfums légers et subtils, plus accessibles en bouche.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'blanche')">
        <span class="option-icon">✨</span>
        <span class="option-label">Intense mais raffiné</span>
        <span class="option-desc">La puissance avec de la finesse, une signature gastronomique hors du commun.</span>
      </button>
    </div>
    <div class="nav-row">
      <button class="btn-back" onclick="prevQ(2)">← Retour</button>
      <button class="btn-next" id="next2" onclick="nextQ(2)" disabled>Suivant →</button>
    </div>
  </div>

  <!-- Q3 -->
  <div class="question-card" id="q3">
    <p class="question-number">03 —</p>
    <h2 class="question-text">Pour quelle occasion souhaitez-vous<br>utiliser <em>votre truffe</em> ?</h2>
    <div class="options-grid">
      <button class="option-btn" onclick="select(this, 'noir')">
        <span class="option-icon">🥂</span>
        <span class="option-label">Un dîner exceptionnel</span>
        <span class="option-desc">Un repas de fête, un anniversaire, une soirée mémorable.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'ete')">
        <span class="option-icon">🍝</span>
        <span class="option-label">Un repas du quotidien</span>
        <span class="option-desc">Sublimer des pâtes, des œufs, un risotto en semaine.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'bourgogne')">
        <span class="option-icon">🎀</span>
        <span class="option-label">Un cadeau gourmand</span>
        <span class="option-desc">Offrir un produit rare et raffiné à quelqu'un que j'apprécie.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'noir')">
        <span class="option-icon">👨‍🍳</span>
        <span class="option-label">Expérimenter en cuisine</span>
        <span class="option-desc">Tester des recettes, explorer les accords et développer ma créativité.</span>
      </button>
    </div>
    <div class="nav-row">
      <button class="btn-back" onclick="prevQ(3)">← Retour</button>
      <button class="btn-next" id="next3" onclick="nextQ(3)" disabled>Suivant →</button>
    </div>
  </div>

  <!-- Q4 -->
  <div class="question-card" id="q4">
    <p class="question-number">04 —</p>
    <h2 class="question-text">Quelle saison vous inspire<br>le plus <em>en cuisine</em> ?</h2>
    <div class="options-grid">
      <button class="option-btn" onclick="select(this, 'noir')">
        <span class="option-icon">❄️</span>
        <span class="option-label">L'hiver</span>
        <span class="option-desc">Les plats mijotés, les truffes en plein cœur de saison, le feu de cheminée.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'bourgogne')">
        <span class="option-icon">🍂</span>
        <span class="option-label">L'automne</span>
        <span class="option-desc">Les champignons, le gibier, les couleurs chaudes et les premiers froids.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'ete')">
        <span class="option-icon">☀️</span>
        <span class="option-label">L'été</span>
        <span class="option-desc">Les saveurs fraîches, les terrasses, les repas légers et ensoleillés.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'bourgogne')">
        <span class="option-icon">🌸</span>
        <span class="option-label">Le printemps</span>
        <span class="option-desc">Le renouveau, les premières asperges, les produits qui éclosent.</span>
      </button>
    </div>
    <div class="nav-row">
      <button class="btn-back" onclick="prevQ(4)">← Retour</button>
      <button class="btn-next" id="next4" onclick="nextQ(4)" disabled>Suivant →</button>
    </div>
  </div>

  <!-- Q5 -->
  <div class="question-card" id="q5">
    <p class="question-number">05 —</p>
    <h2 class="question-text">Quel budget envisagez-vous pour<br>votre <em>expérience truffe</em> ?</h2>
    <div class="options-grid">
      <button class="option-btn" onclick="select(this, 'ete')">
        <span class="option-icon">💛</span>
        <span class="option-label">Découverte</span>
        <span class="option-desc">Un premier contact avec la truffe, accessible et savoureux.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'bourgogne')">
        <span class="option-icon">🥈</span>
        <span class="option-label">Plaisir</span>
        <span class="option-desc">Un beau produit pour se faire plaisir ou offrir avec élégance.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'noir')">
        <span class="option-icon">🥇</span>
        <span class="option-label">Exception</span>
        <span class="option-desc">Le meilleur, sans compromis. La reine des truffes.</span>
      </button>
      <button class="option-btn" onclick="select(this, 'blanche')">
        <span class="option-icon">♾️</span>
        <span class="option-label">Pas de limite</span>
        <span class="option-desc">Seule la qualité compte. Je veux le nec plus ultra — la Truffe Blanche d'Alba.</span>
      </button>
    </div>
    <div class="nav-row">
      <button class="btn-back" onclick="prevQ(5)">← Retour</button>
      <button class="btn-next" id="next5" onclick="showResult()" disabled>Découvrir ma truffe ✦</button>
    </div>
  </div>

  <!-- RÉSULTAT -->
  <div class="result-card" id="result"></div>

</div>

<!-- NOTE PLACEMENT -->
<div class="placement-note">
  <p>💡 <strong>Où placer ce quiz sur votre site ?</strong> Idéalement en <strong>page d'accueil</strong>, dans une section dédiée après votre mise en avant produits — ou en <strong>page catégorie boutique</strong> pour aider les clients hésitants à choisir. Il peut aussi figurer dans un <strong>pop-up d'entrée</strong> déclenché après 10 secondes de navigation.</p>
</div>

<script>
  const answers = {};
  const truffes = {
    noir: {
      nom: "Truffe Noire",
      nomItalique: "du Périgord",
      latin: "Tuber melanosporum",
      desc: "La plus prestigieuse des truffes françaises. Ses arômes puissants et envoûtants, ses notes de sous-bois et de musc en font la reine incontestée de la gastronomie. Récoltée en hiver, elle sublime chaque plat d'exception.",
      tags: ["Arôme intense", "Hiver", "Gastronomie", "Exception"],
      cta: "Découvrir la Truffe Noire",
      url: "https://www.truffe-plantin.com/fr/11-truffe-noire-tuber-melanosporum"
    },
    bourgogne: {
      nom: "Truffe de",
      nomItalique: "Bourgogne",
      latin: "Tuber aestivum var. uncinatum",
      desc: "Élégante et complexe, la truffe de Bourgogne séduit par ses notes boisées et noisettées. Récoltée en automne, elle est la truffe des connaisseurs qui recherchent finesse et équilibre dans leurs créations culinaires.",
      tags: ["Notes boisées", "Automne", "Finesse", "Raffinement"],
      cta: "Découvrir la Truffe de Bourgogne",
      url: "https://www.truffe-plantin.com/fr/14-truffe-de-bourgogne-tuber-uncinatum"
    },
    ete: {
      nom: "Truffe d'",
      nomItalique: "Été",
      latin: "Tuber aestivum",
      desc: "Légère, fraîche et accessible, la truffe d'été est la porte d'entrée idéale vers l'univers Plantin. Ses arômes délicats et sa chair crémeuse en font une alliée parfaite pour s'initier à l'art de la truffe au quotidien.",
      tags: ["Arôme délicat", "Été", "Accessible", "Initiation"],
      cta: "Découvrir la Truffe d'Été",
      url: "https://www.truffe-plantin.com/fr/truffe-d-ete/57-truffes-d-ete-fraiches-entieres.html"
    },
    blanche: {
      nom: "Truffe Blanche",
      nomItalique: "d'Alba",
      latin: "Tuber magnatum",
      desc: "Le Saint-Graal de la truffe. Rare, éphémère et d'une complexité aromatique incomparable, la Truffe Blanche d'Alba est la plus convoitée des gastronomes du monde entier. Une expérience unique, à vivre au moins une fois dans sa vie.",
      tags: ["Ultra rare", "Arôme unique", "Prestige absolu", "Collection"],
      cta: "Découvrir la Truffe Blanche d'Alba",
      url: "https://www.truffe-plantin.com/fr/truffe-blanche-tuber-magnatum/261-632-truffe-blanche-d-alba-fraiche-15g.html#/8-format-15g"
    }
  };

  function select(btn, value) {
    const card = btn.closest('.question-card');
    const qNum = card.id.replace('q', '');
    card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected'));
    btn.classList.add('selected');
    answers[qNum] = value;
    document.getElementById('next' + qNum).disabled = false;
  }

  function nextQ(current) {
    document.getElementById('q' + current).classList.remove('active');
    document.getElementById('q' + (current + 1)).classList.add('active');
    updateProgress(current + 1);
  }

  function prevQ(current) {
    document.getElementById('q' + current).classList.remove('active');
    document.getElementById('q' + (current - 1)).classList.add('active');
    updateProgress(current - 1);
  }

  function updateProgress(q) {
    const pct = ((q - 1) / 5) * 100;
    document.getElementById('progressFill').style.width = pct + '%';
    document.getElementById('progressLabel').textContent = 'Question ' + q + '/5';
  }

  function showResult() {
    // Compter les votes
    const counts = { noir: 0, bourgogne: 0, ete: 0, blanche: 0 };
    Object.values(answers).forEach(v => counts[v]++);
    const winner = Object.entries(counts).sort((a, b) => b[1] - a[1])[0][0];
    const t = truffes[winner];

    document.getElementById('q5').classList.remove('active');
    updateProgress(6);
    document.getElementById('progressLabel').textContent = 'Résultat';
    document.getElementById('progressFill').style.width = '100%';

    const resultEl = document.getElementById('result');
    resultEl.innerHTML = `
      <div class="result-badge">Votre truffe idéale</div>
      <h2 class="result-truffe-name">${t.nom} <em>${t.nomItalique}</em></h2>
      <p class="result-latin">${t.latin}</p>
      <div class="result-divider"></div>
      <p class="result-desc">${t.desc}</p>
      <div class="result-tags">${t.tags.map(tag => `<span class="tag">${tag}</span>`).join('')}</div>
      <a class="result-cta" href="${t.url}" target="_blank">${t.cta}</a>
      <button class="result-retry" onclick="restart()">Recommencer le quiz</button>
    `;
    resultEl.classList.add('active');
  }

  function restart() {
    document.getElementById('result').classList.remove('active');
    document.getElementById('result').innerHTML = '';
    Object.keys(answers).forEach(k => delete answers[k]);
    document.querySelectorAll('.question-card').forEach(c => c.classList.remove('active'));
    document.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected'));
    document.querySelectorAll('.btn-next').forEach(b => b.disabled = true);
    document.getElementById('q1').classList.add('active');
    updateProgress(1);
  }
</script>
</body>
</html>
