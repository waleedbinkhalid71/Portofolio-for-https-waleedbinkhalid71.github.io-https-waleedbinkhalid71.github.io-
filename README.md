# Portofolio-for-https-waleedbinkhalid71.github.io-https-waleedbinkhalid71.github.io-
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
    <meta name="color-scheme" content="dark" />
    <meta
      name="description"
      content="Waleed Bin Khalid — BSCS student at AIOU, C++ & Python developer, voiceover artist, and mobile cinematographer."
    />
    <title>Waleed Bin Khalid — Portfolio</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />
    <style>
      :root {
        --bg: #0b0d10;
        --surface: #12161c;
        --surface-hover: #181e27;
        --text: #f3f5f8;
        --muted: #9aa4b2;
        --line: rgba(255, 255, 255, 0.1);
        --accent: #38bdf8;
        --accent-soft: rgba(56, 189, 248, 0.14);
      }

      * {
        box-sizing: border-box;
      }

      html {
        scroll-behavior: smooth;
      }

      body {
        margin: 0;
        background:
          radial-gradient(circle at 85% 10%, rgba(56, 189, 248, 0.12), transparent 36%),
          radial-gradient(circle at 15% 85%, rgba(255, 255, 255, 0.04), transparent 40%),
          var(--bg);
        color: var(--text);
        font-family: "Inter", system-ui, -apple-system, sans-serif;
        line-height: 1.6;
        -webkit-font-smoothing: antialiased;
      }

      .wrap {
        width: min(1040px, 92vw);
        margin: 0 auto;
      }

      header {
        position: sticky;
        top: 0;
        z-index: 10;
        backdrop-filter: blur(12px);
        background: rgba(11, 13, 16, 0.78);
        border-bottom: 1px solid var(--line);
      }

      .nav {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 16px 0;
        gap: 16px;
      }

      .brand {
        font-weight: 700;
        letter-spacing: 0.04em;
        text-decoration: none;
        color: var(--text);
      }

      .nav-links {
        display: flex;
        gap: 20px;
        flex-wrap: wrap;
      }

      .nav-links a {
        color: var(--muted);
        text-decoration: none;
        font-size: 0.92rem;
        transition: color 0.2s ease;
      }

      .nav-links a:hover {
        color: var(--text);
      }

      .hero {
        padding: 76px 0 56px;
        border-bottom: 1px solid var(--line);
      }

      .eyebrow {
        display: inline-block;
        padding: 6px 12px;
        border-radius: 999px;
        background: var(--accent-soft);
        color: var(--accent);
        font-size: 0.8rem;
        font-weight: 600;
        letter-spacing: 0.05em;
        text-transform: uppercase;
      }

      h1 {
        margin: 18px 0 14px;
        font-family: "Anton", Impact, sans-serif;
        font-weight: 400;
        font-size: clamp(3rem, 9vw, 6.2rem);
        line-height: 0.96;
        letter-spacing: 0.02em;
        text-transform: uppercase;
      }

      .lead {
        max-width: 62ch;
        color: var(--muted);
        font-size: 1.08rem;
        margin: 0 0 28px;
      }

      .actions {
        display: flex;
        flex-wrap: wrap;
        gap: 12px;
      }

      .btn {
        display: inline-flex;
        align-items: center;
        padding: 12px 18px;
        border-radius: 10px;
        text-decoration: none;
        font-weight: 600;
        font-size: 0.95rem;
        border: 1px solid var(--line);
        transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease;
      }

      .btn:hover {
        transform: translateY(-1px);
      }

      .btn-primary {
        background: var(--text);
        color: var(--bg);
        border-color: transparent;
      }

      .btn-ghost {
        background: var(--surface);
        color: var(--text);
      }

      section {
        padding: 56px 0;
        border-bottom: 1px solid var(--line);
      }

      .section-title {
        margin: 0 0 22px;
        font-size: 1.35rem;
        letter-spacing: -0.01em;
      }

      .grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
        gap: 16px;
      }

      .card {
        background: var(--surface);
        border: 1px solid var(--line);
        border-radius: 14px;
        padding: 20px;
        transition: background 0.2s ease, border-color 0.2s ease;
      }

      .card:hover {
        background: var(--surface-hover);
        border-color: rgba(56, 189, 248, 0.35);
      }

      .card h3 {
        margin: 0 0 8px;
        font-size: 1.08rem;
      }

      .card p {
        margin: 0 0 14px;
        color: var(--muted);
        font-size: 0.94rem;
      }

      .tags {
        display: flex;
        flex-wrap: wrap;
        gap: 8px;
      }

      .tag {
        font-size: 0.78rem;
        padding: 4px 10px;
        border-radius: 999px;
        border: 1px solid var(--line);
        color: var(--text);
        background: rgba(255, 255, 255, 0.03);
      }

      footer {
        padding: 34px 0 48px;
        color: var(--muted);
        font-size: 0.9rem;
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        gap: 12px;
      }

      footer a {
        color: var(--text);
        text-decoration: none;
      }
    </style>
  </head>
  <body>
    <header>
      <div class="wrap nav">
        <a class="brand" href="#">WBK</a>
        <nav class="nav-links" aria-label="Primary">
          <a href="#projects">Projects</a>
          <a href="#skills">Skills</a>
          <a href="#contact">Contact</a>
        </nav>
      </div>
    </header>

    <main>
      <section class="hero">
        <div class="wrap">
          <span class="eyebrow">BSCS • AIOU Islamabad</span>
          <h1>Waleed Bin Khalid</h1>
          <p class="lead">
            Computer Science undergraduate building C++ and Python programs, narrating
            documentary voiceovers, and shooting mobile cinematography with custom Lightroom
            presets.
          </p>
          <div class="actions">
            <a class="btn btn-primary" href="https://github.com/waleedbinkhalid71" target="_blank" rel="noreferrer">
              GitHub Profile
            </a>
            <a class="btn btn-ghost" href="#projects">View Work</a>
          </div>
        </div>
      </section>

      <section id="projects">
        <div class="wrap">
          <h2 class="section-title">Featured Projects</h2>
          <div class="grid">
            <article class="card">
              <h3>Cinema Ticket Reservation System</h3>
              <p>
                Console-based C++ seat booking and revenue management tool built with
                classmates for BSCS 1-B coursework.
              </p>
              <div class="tags">
                <span class="tag">C++</span>
                <span class="tag">CLI</span>
                <span class="tag">Team Project</span>
              </div>
            </article>

            <article class="card">
              <h3>Mobile CineFilters &amp; Autumn Cine</h3>
              <p>
                Custom DNG color-grading presets crafted for mobile RAW workflows and
                documentary reels.
              </p>
              <div class="tags">
                <span class="tag">Lightroom</span>
                <span class="tag">DNG</span>
                <span class="tag">Color Grading</span>
              </div>
            </article>

            <article class="card">
              <h3>Documentary Narration &amp; Audio</h3>
              <p>
                Clean script narration, pacing, and bilingual voiceover work for short
                visual stories and client briefs.
              </p>
              <div class="tags">
                <span class="tag">Voiceover</span>
                <span class="tag">Audio</span>
                <span class="tag">Storytelling</span>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section id="skills">
        <div class="wrap">
          <h2 class="section-title">Stack &amp; Focus</h2>
          <div class="tags">
            <span class="tag">C++</span>
            <span class="tag">Python</span>
            <span class="tag">Discrete Math &amp; Calculus</span>
            <span class="tag">HTML / CSS</span>
            <span class="tag">Git &amp; GitHub</span>
            <span class="tag">Mobile Cinematography</span>
            <span class="tag">German (B1/B2 Track)</span>
          </div>
        </div>
      </section>
    </main>

    <footer id="contact">
      <div class="wrap" style="display:flex;flex-wrap:wrap;justify-content:space-between;gap:12px;">
        <span>© 2027 Waleed Bin Khalid</span>
        <a href="https://github.com/waleedbinkhalid71" target="_blank" rel="noreferrer">
          github.com/waleedbinkhalid71
        </a>
      </div>
    </footer>
  </body>
</html>
