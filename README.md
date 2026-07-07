<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pooja — Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0f1320;
    --bg-panel: #151a2c;
    --bg-panel-2: #1b2138;
    --line: #262d47;
    --text: #e7e9f3;
    --text-dim: #8b92ad;
    --accent-green: #7ee2a8;
    --accent-amber: #f2b866;
    --accent-blue: #7cb3f2;
    --accent-pink: #e18ad4;
  }
  *{ box-sizing: border-box; margin:0; padding:0; }
  html{ scroll-behavior: smooth; }
  body{
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    line-height: 1.6;
    overflow-x: hidden;
  }
  ::selection{ background: var(--accent-green); color: #0f1320; }

  h1,h2,h3, .mono{
    font-family: 'Space Grotesk', sans-serif;
  }
  .code-font{ font-family: 'JetBrains Mono', monospace; }

  a{ color: var(--accent-blue); text-decoration: none; }

  .wrap{
    max-width: 900px;
    margin: 0 auto;
    padding: 0 24px;
  }

  /* Nav */
  nav{
    position: sticky;
    top: 0;
    z-index: 50;
    background: rgba(15,19,32,0.85);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--line);
  }
  nav .wrap{
    display:flex;
    align-items:center;
    justify-content:space-between;
    height: 60px;
  }
  .brand{
    font-family: 'JetBrains Mono', monospace;
    font-size: 15px;
    color: var(--accent-green);
    display:flex;
    align-items:center;
    gap: 8px;
  }
  .brand .dot{ color: var(--text-dim); }
  .navlinks{
    display:flex;
    gap: 24px;
    font-size: 14px;
    font-family: 'JetBrains Mono', monospace;
  }
  .navlinks a{ color: var(--text-dim); }
  .navlinks a:hover{ color: var(--accent-green); }

  /* Terminal Hero */
  header.hero{
    padding: 90px 0 60px;
  }
  .terminal{
    background: var(--bg-panel);
    border: 1px solid var(--line);
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 20px 60px -20px rgba(0,0,0,0.6);
  }
  .term-bar{
    display:flex;
    align-items:center;
    gap: 8px;
    padding: 12px 16px;
    background: var(--bg-panel-2);
    border-bottom: 1px solid var(--line);
  }
  .term-dot{
    width: 11px; height: 11px; border-radius: 50%;
  }
  .term-dot.r{ background:#ef6b5f; }
  .term-dot.y{ background:#f2b866; }
  .term-dot.g{ background:#7ee2a8; }
  .term-title{
    margin-left: 8px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    color: var(--text-dim);
  }
  .term-body{
    padding: 28px 24px 32px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 14px;
  }
  .term-line{ margin-bottom: 6px; color: var(--text-dim); }
  .term-line .prompt{ color: var(--accent-green); }
  .term-line .cmd{ color: var(--text); }
  .term-output h1{
    font-size: clamp(32px, 6vw, 52px);
    margin: 18px 0 4px;
    color: var(--text);
    line-height: 1.1;
  }
  .term-output .role{
    color: var(--accent-amber);
    font-size: 16px;
    margin-bottom: 18px;
  }
  .term-output p{
    color: var(--text-dim);
    font-family: 'Inter', sans-serif;
    font-size: 15.5px;
    max-width: 560px;
  }
  .caret{
    display:inline-block;
    width: 8px; height: 18px;
    background: var(--accent-green);
    vertical-align: middle;
    animation: blink 1s step-end infinite;
    margin-left: 2px;
  }
  @keyframes blink{ 50%{ opacity: 0; } }

  .cta-row{
    margin-top: 24px;
    display:flex;
    gap: 12px;
    flex-wrap: wrap;
  }
  .btn{
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    padding: 10px 18px;
    border-radius: 6px;
    border: 1px solid var(--line);
    color: var(--text);
    transition: all .15s ease;
  }
  .btn.primary{
    background: var(--accent-green);
    color: #0f1320;
    border-color: var(--accent-green);
    font-weight: 700;
  }
  .btn:hover{ transform: translateY(-2px); }
  .btn.primary:hover{ box-shadow: 0 8px 20px -6px rgba(126,226,168,0.5); }

  /* Section headers */
  .section{ padding: 70px 0; }
  .section-head{
    display:flex;
    align-items:baseline;
    gap: 10px;
    margin-bottom: 32px;
  }
  .section-head .tag{
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    color: var(--accent-green);
  }
  .section-head h2{
    font-size: 26px;
  }
  .section-head .rule{
    flex:1;
    height:1px;
    background: var(--line);
  }

  /* About */
  .about-grid{
    display:grid;
    grid-template-columns: 1fr;
    gap: 24px;
  }
  .about-card{
    background: var(--bg-panel);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 24px;
  }
  .about-card p{ color: var(--text-dim); font-size: 15px; }

  /* Skills */
  .skills-grid{
    display:grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 16px;
  }
  .skill-block{
    background: var(--bg-panel);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 18px 20px;
  }
  .skill-block h3{
    font-size: 13px;
    font-family: 'JetBrains Mono', monospace;
    color: var(--accent-amber);
    margin-bottom: 12px;
    letter-spacing: 0.03em;
  }
  .tag-row{ display:flex; flex-wrap:wrap; gap: 8px; }
  .tag{
    font-family: 'JetBrains Mono', monospace;
    font-size: 12.5px;
    padding: 5px 10px;
    border-radius: 5px;
    background: var(--bg-panel-2);
    border: 1px solid var(--line);
    color: var(--text);
  }

  /* Projects */
  .project-list{
    display:flex;
    flex-direction: column;
    gap: 18px;
  }
  .project-card{
    background: var(--bg-panel);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 24px;
    position: relative;
    transition: border-color .15s ease, transform .15s ease;
  }
  .project-card:hover{
    border-color: var(--accent-green);
    transform: translateY(-3px);
  }
  .project-top{
    display:flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 10px;
  }
  .project-top h3{ font-size: 19px; }
  .project-index{
    font-family: 'JetBrains Mono', monospace;
    color: var(--text-dim);
    font-size: 13px;
  }
  .project-card p{ color: var(--text-dim); font-size: 14.5px; margin-bottom: 14px; }
  .stack-row{ display:flex; flex-wrap:wrap; gap:6px; margin-bottom: 14px;}
  .stack-pill{
    font-family: 'JetBrains Mono', monospace;
    font-size: 11.5px;
    padding: 3px 8px;
    border-radius: 4px;
    color: var(--bg);
    font-weight: 700;
  }
  .stack-pill.green{ background: var(--accent-green); }
  .stack-pill.blue{ background: var(--accent-blue); }
  .stack-pill.amber{ background: var(--accent-amber); }
  .stack-pill.pink{ background: var(--accent-pink); }
  .project-links{ display:flex; gap: 16px; font-size: 13.5px; font-family:'JetBrains Mono', monospace;}

  /* Contact */
  .contact-panel{
    background: var(--bg-panel);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 32px;
    text-align: center;
  }
  .contact-panel h2{ font-size: 24px; margin-bottom: 8px; }
  .contact-panel p{ color: var(--text-dim); margin-bottom: 22px; }
  .contact-links{
    display:flex;
    justify-content:center;
    gap: 14px;
    flex-wrap: wrap;
  }

  footer{
    border-top: 1px solid var(--line);
    padding: 26px 0;
    text-align:center;
    color: var(--text-dim);
    font-family: 'JetBrains Mono', monospace;
    font-size: 12.5px;
  }

  @media (min-width: 640px){
    .about-grid{ grid-template-columns: 1fr 1fr; }
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="brand"><span class="dot">&gt;</span> pooja<span class="dot">.dev</span></div>
    <div class="navlinks">
      <a href="#about">about</a>
      <a href="#skills">skills</a>
      <a href="#projects">projects</a>
      <a href="#contact">contact</a>
    </div>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div class="terminal">
      <div class="term-bar">
        <span class="term-dot r"></span>
        <span class="term-dot y"></span>
        <span class="term-dot g"></span>
        <span class="term-title">pooja@portfolio: ~</span>
      </div>
      <div class="term-body">
        <div class="term-line"><span class="prompt">$</span> <span class="cmd">whoami</span></div>
        <div class="term-output">
          <h1>Pooja<span class="caret"></span></h1>
          <div class="role">Full-Stack Developer &middot; Building things end to end</div>
          <p>I design and build complete web applications — from responsive
          interfaces to the APIs and databases running underneath them.
          This portfolio is one of them.</p>
        </div>
        <div class="cta-row">
          <a class="btn primary" href="#projects">./view-projects</a>
          <a class="btn" href="#contact">./get-in-touch</a>
        </div>
      </div>
    </div>
  </div>
</header>

<section class="section" id="about">
  <div class="wrap">
    <div class="section-head">
      <span class="tag">01</span>
      <h2>about</h2>
      <div class="rule"></div>
    </div>
    <div class="about-grid">
      <div class="about-card">
        <p>I'm a developer who enjoys the whole stack — shaping how a
        product feels on the frontend, and making sure the backend and
        database underneath are solid, fast, and easy to maintain.</p>
      </div>
      <div class="about-card">
        <p>Currently focused on sharpening full-stack fundamentals: clean
        component architecture on the frontend, RESTful API design on the
        backend, and schema design that scales with real data.</p>
      </div>
    </div>
  </div>
</section>

<section class="section" id="skills">
  <div class="wrap">
    <div class="section-head">
      <span class="tag">02</span>
      <h2>skills</h2>
      <div class="rule"></div>
    </div>
    <div class="skills-grid">
      <div class="skill-block">
        <h3>FRONTEND</h3>
        <div class="tag-row">
          <span class="tag">HTML5</span>
          <span class="tag">CSS3</span>
          <span class="tag">JavaScript</span>
          <span class="tag">React.js</span>
        </div>
      </div>
      <div class="skill-block">
        <h3>BACKEND</h3>
        <div class="tag-row">
          <span class="tag">Node.js</span>
          <span class="tag">Express.js</span>
          <span class="tag">REST APIs</span>
        </div>
      </div>
      <div class="skill-block">
        <h3>DATABASE</h3>
        <div class="tag-row">
          <span class="tag">MongoDB</span>
          <span class="tag">MySQL</span>
          <span class="tag">PostgreSQL</span>
        </div>
      </div>
      <div class="skill-block">
        <h3>TOOLS &amp; DEPLOY</h3>
        <div class="tag-row">
          <span class="tag">Git</span>
          <span class="tag">Vercel</span>
          <span class="tag">Netlify</span>
          <span class="tag">Render</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section" id="projects">
  <div class="wrap">
    <div class="section-head">
      <span class="tag">03</span>
      <h2>projects</h2>
      <div class="rule"></div>
    </div>
    <div class="project-list">

      <div class="project-card">
        <div class="project-top">
          <h3>Personal Portfolio Website</h3>
          <span class="project-index">proj_01</span>
        </div>
        <p>This site — a full-stack portfolio with a React frontend,
        an Express API serving project data, and MongoDB storing content.
        Deployed and live.</p>
        <div class="stack-row">
          <span class="stack-pill green">React</span>
          <span class="stack-pill blue">Node.js</span>
          <span class="stack-pill amber">MongoDB</span>
          <span class="stack-pill pink">Vercel</span>
        </div>
        <div class="project-links">
          <a href="#">Live demo →</a>
          <a href="#">Source code →</a>
        </div>
      </div>

      <div class="project-card">
        <div class="project-top">
          <h3>Project Name Here</h3>
          <span class="project-index">proj_02</span>
        </div>
        <p>Short one-line description of what this project does and the
        problem it solves.</p>
        <div class="stack-row">
          <span class="stack-pill green">JavaScript</span>
          <span class="stack-pill blue">Express</span>
          <span class="stack-pill amber">MySQL</span>
        </div>
        <div class="project-links">
          <a href="#">Live demo →</a>
          <a href="#">Source code →</a>
        </div>
      </div>

      <div class="project-card">
        <div class="project-top">
          <h3>Project Name Here</h3>
          <span class="project-index">proj_03</span>
        </div>
        <p>Short one-line description of what this project does and the
        problem it solves.</p>
        <div class="stack-row">
          <span class="stack-pill blue">Django</span>
          <span class="stack-pill amber">PostgreSQL</span>
          <span class="stack-pill pink">Render</span>
        </div>
        <div class="project-links">
          <a href="#">Live demo →</a>
          <a href="#">Source code →</a>
        </div>
      </div>

    </div>
  </div>
</section>

<section class="section" id="contact">
  <div class="wrap">
    <div class="section-head">
      <span class="tag">04</span>
      <h2>contact</h2>
      <div class="rule"></div>
    </div>
    <div class="contact-panel">
      <h2>Let's build something.</h2>
      <p>Open to internships, collaborations, and full-stack projects.</p>
      <div class="contact-links">
        <a class="btn primary" href="mailto:pooja@example.com">email me</a>
        <a class="btn" href="#">LinkedIn</a>
        <a class="btn" href="#">GitHub</a>
      </div>
    </div>
  </div>
</section>

<footer>
  built by Pooja &middot; last commit: 2026
</footer>

</body>
</html>
