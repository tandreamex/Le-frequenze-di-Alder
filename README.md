<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>La Frequenza di Adler</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Courier+Prime:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --nero: #0a0a08;
    --fumo: #111110;
    --cenere: #1e1e1b;
    --grigio: #3a3a35;
    --nebbia: #6b6b62;
    --polvere: #9a9a8e;
    --carta: #e8e4d8;
    --crema: #f2edd8;
    --rosso: #8b1a1a;
    --rosso-vivo: #b02020;
    --font-titolo: 'Cormorant Garamond', serif;
    --font-mono: 'Courier Prime', monospace;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--nero);
    color: var(--carta);
    font-family: var(--font-titolo);
    font-weight: 300;
    overflow-x: hidden;
    cursor: default;
  }

  /* NOISE OVERLAY */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    opacity: 0.35;
    pointer-events: none;
    z-index: 100;
  }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 8vw 10vw 6vw;
    position: relative;
    overflow: hidden;
  }

  .hero::after {
    content: '';
    position: absolute;
    right: -5vw;
    top: 50%;
    transform: translateY(-50%);
    width: 40vw;
    height: 70vh;
    background: radial-gradient(ellipse at center, rgba(139,26,26,0.08) 0%, transparent 70%);
    pointer-events: none;
  }

  .interferenza {
    font-family: var(--font-mono);
    font-size: clamp(0.55rem, 1vw, 0.7rem);
    color: var(--nebbia);
    letter-spacing: 0.3em;
    text-transform: uppercase;
    margin-bottom: 3rem;
    opacity: 0;
    animation: fadeSlide 1s ease forwards 0.2s;
  }

  .interferenza span {
    color: var(--rosso);
  }

  .titolo {
    font-size: clamp(3.5rem, 9vw, 9rem);
    font-weight: 300;
    line-height: 0.92;
    letter-spacing: -0.02em;
    color: var(--crema);
    opacity: 0;
    animation: fadeSlide 1.2s ease forwards 0.5s;
  }

  .titolo em {
    font-style: italic;
    color: var(--polvere);
    font-weight: 300;
  }

  .titolo .di {
    font-size: 0.45em;
    font-style: italic;
    color: var(--nebbia);
    display: block;
    margin: 0.3em 0 0.1em 0.05em;
    letter-spacing: 0.05em;
  }

  .sottotitolo {
    margin-top: 3rem;
    max-width: 520px;
    font-size: clamp(1rem, 1.8vw, 1.2rem);
    font-style: italic;
    color: var(--polvere);
    line-height: 1.7;
    opacity: 0;
    animation: fadeSlide 1.2s ease forwards 0.9s;
  }

  .linea-rossa {
    width: 60px;
    height: 1px;
    background: var(--rosso-vivo);
    margin: 2.5rem 0;
    opacity: 0;
    animation: fadeSlide 1s ease forwards 1.2s;
  }

  .cta-group {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-top: 2rem;
    opacity: 0;
    animation: fadeSlide 1s ease forwards 1.4s;
  }

  .btn {
    font-family: var(--font-mono);
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    padding: 1rem 2rem;
    text-decoration: none;
    transition: all 0.3s ease;
    display: inline-block;
    position: relative;
  }

  .btn-primario {
    background: var(--carta);
    color: var(--nero);
    border: 1px solid var(--carta);
  }

  .btn-primario:hover {
    background: var(--crema);
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(139,26,26,0.2);
  }

  .btn-secondario {
    background: transparent;
    color: var(--polvere);
    border: 1px solid var(--grigio);
  }

  .btn-secondario:hover {
    color: var(--carta);
    border-color: var(--polvere);
    transform: translateY(-2px);
  }

  /* SEZIONE FRAMMENTO */
  .frammento {
    padding: 8vw 10vw;
    border-top: 1px solid var(--cenere);
    position: relative;
  }

  .label-sezione {
    font-family: var(--font-mono);
    font-size: 0.62rem;
    letter-spacing: 0.35em;
    color: var(--rosso);
    text-transform: uppercase;
    margin-bottom: 3rem;
  }

  .citazione {
    font-size: clamp(1.3rem, 3vw, 2rem);
    font-style: italic;
    font-weight: 300;
    line-height: 1.6;
    color: var(--carta);
    max-width: 780px;
    border-left: 1px solid var(--rosso);
    padding-left: 2.5rem;
    margin-bottom: 2rem;
  }

  .citazione-attrib {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    color: var(--nebbia);
    letter-spacing: 0.2em;
    padding-left: 2.5rem;
  }

  /* SEZIONE PERSONAGGI */
  .personaggi {
    padding: 8vw 10vw;
    border-top: 1px solid var(--cenere);
  }

  .griglia-voci {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 0;
    margin-top: 3rem;
    border: 1px solid var(--cenere);
  }

  .voce {
    padding: 2.5rem 2rem;
    border-right: 1px solid var(--cenere);
    border-bottom: 1px solid var(--cenere);
    position: relative;
    overflow: hidden;
    transition: background 0.4s ease;
  }

  .voce:hover {
    background: var(--cenere);
  }

  .voce::before {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 1px;
    background: var(--rosso-vivo);
    transition: width 0.4s ease;
  }

  .voce:hover::before {
    width: 100%;
  }

  .voce-nome {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    letter-spacing: 0.25em;
    color: var(--rosso);
    text-transform: uppercase;
    margin-bottom: 1rem;
  }

  .voce-desc {
    font-size: 0.95rem;
    font-style: italic;
    color: var(--polvere);
    line-height: 1.6;
  }

  /* SEZIONE ACQUISTO */
  .acquisto {
    padding: 8vw 10vw;
    border-top: 1px solid var(--cenere);
    background: var(--fumo);
  }

  .acquisto-griglia {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1px;
    margin-top: 3rem;
    background: var(--cenere);
    border: 1px solid var(--cenere);
  }

  .piano {
    background: var(--fumo);
    padding: 3rem 2.5rem;
    position: relative;
    transition: background 0.3s ease;
  }

  .piano:hover {
    background: var(--cenere);
  }

  .piano-etichetta {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.3em;
    color: var(--nebbia);
    text-transform: uppercase;
    margin-bottom: 1.5rem;
  }

  .piano-titolo {
    font-size: clamp(1.4rem, 2.5vw, 1.8rem);
    font-weight: 400;
    color: var(--crema);
    margin-bottom: 0.5rem;
    line-height: 1.2;
  }

  .piano-prezzo {
    font-family: var(--font-mono);
    font-size: 0.85rem;
    color: var(--rosso-vivo);
    margin-bottom: 2rem;
    letter-spacing: 0.05em;
  }

  .piano-desc {
    font-size: 0.9rem;
    font-style: italic;
    color: var(--polvere);
    line-height: 1.7;
    margin-bottom: 2.5rem;
  }

  .piano-evidenziato {
    background: var(--cenere);
  }

  .piano-evidenziato::before {
    content: 'consigliato';
    font-family: var(--font-mono);
    font-size: 0.55rem;
    letter-spacing: 0.3em;
    color: var(--rosso);
    text-transform: uppercase;
    display: block;
    margin-bottom: 1rem;
  }

  /* NEWSLETTER */
  .newsletter {
    padding: 8vw 10vw;
    border-top: 1px solid var(--cenere);
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6vw;
    align-items: center;
  }

  @media (max-width: 768px) {
    .newsletter { grid-template-columns: 1fr; }
  }

  .newsletter-titolo {
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 300;
    line-height: 1.1;
    color: var(--crema);
  }

  .newsletter-titolo em {
    font-style: italic;
    color: var(--polvere);
  }

  .form-gruppo {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .form-gruppo p {
    font-size: 0.9rem;
    font-style: italic;
    color: var(--nebbia);
    line-height: 1.6;
    margin-bottom: 0.5rem;
  }

  .input-email {
    background: var(--cenere);
    border: 1px solid var(--grigio);
    color: var(--carta);
    font-family: var(--font-mono);
    font-size: 0.75rem;
    padding: 1rem 1.5rem;
    letter-spacing: 0.1em;
    outline: none;
    transition: border-color 0.3s;
    width: 100%;
  }

  .input-email::placeholder {
    color: var(--nebbia);
  }

  .input-email:focus {
    border-color: var(--polvere);
  }

  /* FOOTER */
  footer {
    padding: 4vw 10vw;
    border-top: 1px solid var(--cenere);
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
  }

  .footer-logo {
    font-family: var(--font-mono);
    font-size: 0.62rem;
    letter-spacing: 0.25em;
    color: var(--nebbia);
    text-transform: uppercase;
  }

  .footer-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }

  .footer-links a {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    color: var(--nebbia);
    text-decoration: none;
    text-transform: uppercase;
    transition: color 0.3s;
  }

  .footer-links a:hover {
    color: var(--carta);
  }

  /* NUMERO CAPITOLO DECORATIVO */
  .num-decorativo {
    position: absolute;
    right: 8vw;
    top: 50%;
    transform: translateY(-50%);
    font-family: var(--font-titolo);
    font-size: clamp(8rem, 18vw, 22rem);
    font-weight: 300;
    font-style: italic;
    color: transparent;
    -webkit-text-stroke: 1px rgba(255,255,255,0.04);
    pointer-events: none;
    user-select: none;
    line-height: 1;
  }

  /* TORINO TAGLINE */
  .torino-line {
    position: absolute;
    bottom: 4vw;
    right: 10vw;
    font-family: var(--font-mono);
    font-size: 0.55rem;
    letter-spacing: 0.4em;
    color: var(--grigio);
    text-transform: uppercase;
    writing-mode: vertical-rl;
    text-orientation: mixed;
    opacity: 0;
    animation: fadeSlide 1s ease forwards 1.8s;
  }

  /* ANIMAZIONI */
  @keyframes fadeSlide {
    from { opacity: 0; transform: translateY(16px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* SEPARATORE */
  .sep {
    width: 100%;
    height: 1px;
    background: linear-gradient(to right, transparent, var(--rosso) 30%, var(--rosso) 70%, transparent);
    opacity: 0.3;
    margin: 0;
  }

  /* RESPONSIVE */
  @media (max-width: 600px) {
    .hero { padding: 12vw 6vw 8vw; }
    .frammento, .personaggi, .acquisto, .newsletter { padding: 12vw 6vw; }
    footer { padding: 8vw 6vw; flex-direction: column; align-items: flex-start; }
    .torino-line { display: none; }
    .num-decorativo { display: none; }
  }
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div class="num-decorativo">I</div>
  <div class="torino-line">Torino — frequenza disturbata</div>

  <p class="interferenza">— segnale disturbato — <span>■</span> — in trasmissione —</p>

  <h1 class="titolo">
    La<br>
    <span class="di">frequenza</span>
    <em>di Adler</em>
  </h1>

  <p class="sottotitolo">
    Un uomo. Una città. Le voci che abitano la mente quando la realtà comincia a sfaldarsi. Noir visionario ambientato a Torino.
  </p>

  <div class="linea-rossa"></div>

  <div class="cta-group">
    <a href="#acquisto" class="btn btn-primario">Leggi adesso</a>
    <a href="#frammento" class="btn btn-secondario">Ascolta un frammento</a>
  </div>
</section>

<!-- FRAMMENTO -->
<section class="frammento" id="frammento">
  <p class="label-sezione">dal romanzo</p>
  <blockquote class="citazione">
    A volte quando cammino per Torino vedo i fantasmi. Passano sulle strisce pedonali. I piedi non toccano il selciato. Lo sorvolano di poco, di niente — e lasciano dietro una scia sottile di polvere che si disperde prima che qualcuno possa vederla.
  </blockquote>
  <p class="citazione-attrib">— Adler, capitolo II</p>
</section>

<div class="sep"></div>

<!-- VOCI -->
<section class="personaggi" id="voci">
  <p class="label-sezione">le voci nella mente di Adler</p>
  <div class="griglia-voci">
    <div class="voce">
      <p class="voce-nome">Omen</p>
      <p class="voce-desc">Non è luce. È la linea d'ombra che permette alle cose di esistere. Osserva. Non interviene mai.</p>
    </div>
    <div class="voce">
      <p class="voce-nome">Carnival</p>
      <p class="voce-desc">Il giudizio incarnato. Tenente di polizia. Cerca un colpevole. Forse lo ha già trovato.</p>
    </div>
    <div class="voce">
      <p class="voce-nome">Andrew</p>
      <p class="voce-desc">Il desiderio. Il corpo. Le droghe. La risata secca e il ghigno. L'istinto che non si vergogna di niente.</p>
    </div>
    <div class="voce">
      <p class="voce-nome">Natan</p>
      <p class="voce-desc">La bussola. La voce che guida quando tutto il resto si disorienta. Parla raramente. Quando parla, conta.</p>
    </div>
    <div class="voce">
      <p class="voce-nome">Sam</p>
      <p class="voce-desc">Un bambino che non parla. Ha disegnato una porta nera su un foglio bianco. Dietro la porta c'è lui.</p>
    </div>
    <div class="voce">
      <p class="voce-nome">Caroline</p>
      <p class="voce-desc">La psicologa. La donna che Adler ama senza averla mai incontrata davvero. Il rifugio. Il pericolo.</p>
    </div>
  </div>
</section>

<!-- ACQUISTO -->
<section class="acquisto" id="acquisto">
  <p class="label-sezione">come leggerlo</p>
  <div class="acquisto-griglia">
    <div class="piano">
      <p class="piano-etichetta">singolo</p>
      <h3 class="piano-titolo">Racconto<br>singolo</h3>
      <p class="piano-prezzo">da 2,50 €</p>
      <p class="piano-desc">Un frammento del mondo di Adler. PDF scaricabile. Ideale per chi vuole entrare nel segnale prima di perdersi nel rumore.</p>
      <a href="#" class="btn btn-secondario">Scegli il racconto</a>
    </div>
    <div class="piano piano-evidenziato">
      <p class="piano-etichetta">abbonamento</p>
      <h3 class="piano-titolo">Puntate<br>mensili</h3>
      <p class="piano-prezzo">5 € / mese</p>
      <p class="piano-desc">Ogni mese un nuovo capitolo. Il romanzo cresce. Il segnale si fa più chiaro — o più disturbato. Decidi tu fino a dove seguire Adler.</p>
      <a href="#" class="btn btn-primario">Abbonati</a>
    </div>
    <div class="piano">
      <p class="piano-etichetta">completo</p>
      <h3 class="piano-titolo">Il romanzo<br>intero</h3>
      <p class="piano-prezzo">14 €</p>
      <p class="piano-desc">La frequenza di Adler nella sua forma definitiva. Ebook PDF. Per chi vuole attraversare tutto in una volta sola, senza fermarsi.</p>
      <a href="#" class="btn btn-secondario">Acquista</a>
    </div>
  </div>
</section>

<!-- NEWSLETTER -->
<section class="newsletter" id="newsletter">
  <div>
    <h2 class="newsletter-titolo">Resta<br>nel <em>segnale</em></h2>
  </div>
  <div class="form-gruppo">
    <p>Nuovi frammenti, capitoli in anteprima, note dall'autore. Niente di superfluo — solo quello che filtra attraverso il rumore.</p>
    <input type="email" class="input-email" placeholder="la tua email">
    <a href="#" class="btn btn-primario" style="text-align:center">Entra nel segnale</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p class="footer-logo">La Frequenza di Adler — Torino</p>
  <ul class="footer-links">
    <li><a href="#frammento">Frammento</a></li>
    <li><a href="#acquisto">Acquista</a></li>
    <li><a href="#newsletter">Newsletter</a></li>
  </ul>
</footer>

</body>
</html>
