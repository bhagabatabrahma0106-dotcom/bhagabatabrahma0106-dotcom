<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Bhagabata Brahma — Data Analyst | Power BI • SQL • Data Governance</title>
<style>
  :root{
    --ink:#0B1220;
    --teal:#0F766E;
    --teal-soft:#E6F4F1;
    --amber:#B45309;
    --amber-soft:#FDF1E0;
    --violet:#5B4BC4;
    --violet-soft:#F0EDFB;
    --rose:#B42342;
    --rose-soft:#FBE9EC;
    --muted:#64748B;
    --line:#E2E8F0;
    --bg:#FFFFFF;
    --surface:#F8FAFC;
  }
  *{box-sizing:border-box}
  body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;color:var(--ink);background:var(--bg);line-height:1.5;margin:0;padding:0}
  .container{max-width:980px;margin:0 auto;padding:32px 20px}
  /* Hero */
  .hero{border-radius:16px;padding:40px 32px;margin-bottom:32px;background:linear-gradient(135deg,#0B1220 0%,#10202D 55%,#0A141E 100%);color:#FBF6EA;position:relative;overflow:hidden;border:1px solid #223244}
  .hero::before{content:"";position:absolute;right:-60px;top:-80px;width:260px;height:260px;border-radius:50%;background:radial-gradient(circle,rgba(94,234,212,.14),transparent 70%);pointer-events:none}
  .hero .name{font-size:34px;font-weight:800;margin:0 0 8px;letter-spacing:-0.5px}
  .hero .role{font-size:18px;font-weight:600;margin:0 0 6px;color:#5EEAD4}
  .hero .tagline{font-size:15px;margin:0 0 18px;color:#DCE7EF;max-width:62ch}
  .hero .stats{display:flex;gap:24px;flex-wrap:wrap;margin-top:22px;border-top:1px solid rgba(255,255,255,.12);padding-top:16px}
  .hero .stat{flex:1;min-width:110px}
  .hero .stat .num{font-size:24px;font-weight:800;color:#5EEAD4;display:block}
  .hero .stat .lbl{font-size:11px;color:#94A3B8;text-transform:uppercase;letter-spacing:.08em}
  .hero .badges{display:flex;gap:8px;flex-wrap:wrapx;margin-top:16px}
  .hero .badge{display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:8px;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.16);color:#DCE7EF;font-size:12px;font-weight:600;text-decoration:none}
  .hero .badge svg{width:14px;height:14px}
  .hero .cta{display:inline-flex;align-items:center;gap:8px;background:#5EEAD4;color:#0B1220;border:none;padding:10px 18px;border-radius:8px;font-weight:700;font-size:14px;text-decoration:none;margin-top:16px;box-shadow:0 4px 12px rgba(94,234,212,.35)}
  .hero .cta:hover{background:#86EFAC}
  /* Sections */
  section{margin-bottom:40px}
  .section-head{display:flex;align-items:center;gap:12px;margin-bottom:16px}
  .section-head .num{width:32px;height:32px;border-radius:8px;background:var(--teal-soft);color:var(--teal);display:flex;align-items:center;justify-content:center;font-weight:800;font-size:14px}
  .section-head h2{font-size:20px;margin:0;color:var(--ink)}
  .divider{border:none;border-top:1px solid var(--line);margin:24px 0}
  /* Quick links bar */
  .quicklinks{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:8px}
  .quicklinks a{display:inline-flex;align-items:center;gap:6px;padding:8px 14px;border-radius:8px;border:1px solid var(--line);background:var(--surface);color:var(--ink);font-size:13px;font-weight:600;text-decoration:none;transition:all .2s}
  .quicklinks a:hover{border-color:var(--teal);background:var(--teal-soft);color:var(--teal)}
  .quicklinks a svg{width:14px;height:14px}
  /* Tech badges */
  .badge-grid{display:flex;flex-wrap:wrap;gap:8px}
  .tech-badge{display:inline-flex;align-items:center;gap:6px;padding:7px 14px;border-radius:99px;border:1px solid var(--line);background:#FFFFFF;color:#475569;font-size:12.5px;font-weight:600;text-decoration:none;transition:all .2s}
  .tech-badge:hover{border-color:var(--teal);background:var(--teal-soft);color:var(--teal)}
  .tech-badge.sql{border-left:3px solid var(--teal)}
  .tech-badge.powerbi{border-left:3px solid #F2C811;color:#E09422}
  .tech-badge.python{border-left:3px solid #3776AB;color:#3776AB}
  .tech-badge.excel{border-left:3px solid #217346;color:#217346}
  .tech-badge.python:hover{background:#EAF1FB;color:#3776AB;border-color:#3776AB}
  .tech-badge.excel:hover{background:#F0F9EC;color:#217346;border-color:#217346}
  /* Cards */
  .card-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:16px}
  .card{border:1px solid var(--line);border-radius:12px;padding:18px 20px;background:#FFFFFF;transition:transform .2s,box-shadow .2s}
  .card:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(0,0,0,.06);border-color:#CBD5E1}
  .card .card-head{display:flex;align-items:center;gap:10px;margin-bottom:10px}
  .card .card-num{width:26px;height:26px;border-radius:6px;background:var(--surface);color:var(--muted);display:flex;align-items:center;justify-content:center;font-weight:800;font-size:12px}
  .card .card-title{font-size:15px;font-weight:700;color:var(--ink);margin:0}
  .card .card-meta{font-size:12px;color:var(--muted);margin:4px 0 10px}
  .card p{font-size:13.5px;color:#334155;margin:0 0 12px}
  .card .links{display:flex;gap:10px}
  .card .links a{font-size:12px;color:var(--teal);font-weight:600;text-decoration:none}
  .card .links a:hover{text-decoration:underline}
  /* Experience timeline */
  .timeline{border-left:3px solid var(--teal);padding-left:24px;margin-left:4px}
  .tl-item{position:relative;margin-bottom:22px;padding-bottom:16px;border-bottom:1px solid var(--line)}
  .tl-item:last-child{border-bottom:none;margin-bottom:0}
  .tl-item::before{content:"";position:absolute;left:-27px;top:6px;width:12px;height:12px;border-radius:50%;background:var(--teal);border:3px solid #FFFFFF;box-shadow:0 0 0 2px var(--teal)}
  .tl-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:4px}
  .tl-title{font-size:15px;font-weight:700;color:var(--ink);margin:0}
  .tl-date{font-size:12px;color:var(--muted);font-weight:600;white-space:nowrap}
  .tl-org{font-size:13.5px;font-weight:600;color:var(--teal-ink);margin:2px 0}
  .tl-org span{color:var(--muted);font-weight:500}
  .tl-bullet{font-size:13px;color:#334155;margin:6px 0 0;padding-left:0}
  .tl-bullet::marker{color:var(--teal);font-weight:800}
  /* Lists */
  .checklist{list-style:none;padding:0;margin:0}
  .checklist li{padding:8px 0;border-bottom:1px solid var(--line);font-size:14px;color:#334155;display:flex;align-items:center;gap:10px}
  .checklist li:last-child{border-bottom:none}
  .checklist li::before{content:"✓";color:var(--teal);font-weight:800}
  /* Connect */
  .connect{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:28px 32px;margin-bottom:32px}
  .connect h2{margin:0 0 16px;font-size:20px;color:var(--ink)}
  .connect-grid{display:flex;gap:16px;flex-wrap:wrap}
  .connect-card{flex:1;min-width:150px;background:#FFFFFF;border:1px solid var(--line);border-radius:10px;padding:18px;text-align:center;transition:transform .2s}
  .connect-card:hover{transform:translateY(-2px);border-color:var(--teal)}
  .connect-card .icon{font-size:28px;margin-bottom:10px;display:block}
  .connect-card .label{font-size:12px;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;display:block;margin-bottom:4px}
  .connect-card .value{font-size:16px;font-weight:700;color:var(--ink);display:block;word-break:break-word}
  .connect-card .value a{color:inherit;text-decoration:none}
  .connect-card .value a:hover{color:var(--teal)}
  /* CTA */
  .cta-box{border:2px dashed var(--line);border-radius:14px;padding:32px;text-align:center;background:var(--surface);margin-bottom:32px}
  .cta-box h3{margin:0 0 10px;font-size:18px;color:var(--ink)}
  .cta-box p{margin:0 0 18px;color:var(--muted);font-size:14px}
  .cta-box .btn{background:var(--ink);color:#FFFFFF;border:none;padding:12px 24px;border-radius:8px;font-weight:700;font-size:14px;text-decoration:none;display:inline-block}
  .cta-box .btn:hover{background:#1A2633}
  /* Footer */
  footer{border-top:1px solid var(--line);padding:24px 0;color:var(--muted);font-size:12px;text-align:center}
  footer a{color:var(--muted);text-decoration:none;margin:0 12px}
  footer a:hover{color:var(--teal)}
  /* Responsive */
  @media(max-width:640px){
    .hero{padding:28px 20px}
    .hero .name{font-size:26px}
    .hero .role{font-size:16px}
    .hero .stats{flex-direction:column;gap:12px}
    .hero .stat{min-width:auto}
    .card-grid{grid-template-columns:1fr}
    .connect-grid{flex-direction:column}
  }
  @media print{
    body{background:#FFFFFF;color:#000}
    .hero{background:#FFFFFF;color:#000;border:1px solid #CCC}
    .hero .role{color:#000}
    .hero .tagline{color:#000}
    .hero .stat .num{color:#000}
    .hero .cta{background:#000;color:#FFF}
  }
</style>
</head>
<body>
<div class="container">

  <!-- ============ HERO ============ -->
  <section class="hero">
    <div style="display:flex;align-items:center;gap:16px;margin-bottom:12px">
      <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="#5EEAD4" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <circle cx="12" cy="12" r="10"></circle>
        <polyline points="12 6 12 18 15 15"></polyline>
      </svg>
      <h1 class="name">Bhagabata Brahma</h1>
    </div>
    <h2 class="role">Data Analyst · Power BI Developer · Data Quality &amp; Governance</h2>
    <p class="tagline">Turning messy data into clear, dependable, and explainable analytics. I build validated metrics, clean models, and reporting that stakeholders can trust and act on.</p>
    <div class="stats">
      <div class="stat"><span class="num">6</span><span class="lbl">Portfolio case studies</span></div>
      <div class="stat"><span class="num">3</span><span class="lbl">Core tech domains</span></div>
      <div class="stat"><span class="num">2</span><span class="lbl">Internships completed</span></div>
      <div class="stat"><span class="num">8.04</span><span class="lbl">B.Tech CGPA</span></div>
    </div>
    <div class="badges">
      <a class="badge" href="https://www.linkedin.com/in/bhagabata-brahma/" target="_blank"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M19 0h-14C6.479 0 5 1.479 5 3v18c0 1.521 1.479 3 3 3h14c1.521 0 3-1.479 3-3V3c0-1.521-1.479-3-3-3zm-1 19h-3V10.638h3V19zm-5.5-8.906c0-1.281-1.01-2.318-2.266-2.318-1.268 0-2.273 1.047-2.273 2.318v3.875h-3V10.007h3V8.692c0-1.612 1.002-2.535 2.539-2.535 1.53 0 2.542.923 2.542 2.535v3.625zm8.5 8.906h-3V14.56c0-1.323-.18-2.018-1.172-2.018-1.008 0-1.18.695-1.18 1.468v1.943h-3V10.007h3v1.886c0-.377.107-.846.742-.846.636 0 .745.47.745.846v3.876h-3V19h3z"/></svg> LinkedIn
      </a>
      <a class="badge" href="https://bhagabata-brahma-data-analyst.vercel.app/" target="_blank"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M0 0h24v24H0z" fill="none"/><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/></svg> Portfolio
      </a>
      <a class="badge" href="mailto:bhagabatabrahma0106@gmail.com"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg> Email
      </a>
    </div>
    <a class="cta" href="https://github.com/bhagabatabrahma0106-dotcom?tab=repositories" target="_blank">View all repositories →</a>
  </section>

  <!-- ============ QUICK LINKS ============ -->
  <section>
    <div class="quicklinks">
      <a href="#featured-projects">🚀 Featured projects</a>
      <a href="#technology-stack">🧰 Technology stack</a>
      <a href="#experience">💼 Experience</a>
      <a href="https://bhagabata-brahma-data-analyst.vercel.app/" target="_blank">🌐 Portfolio</a>
      <a href="https://www.linkedin.com/in/bhagabata-brahma/" target="_blank">💼 LinkedIn</a>
    </div>
  </section>

  <!-- ============ ABOUT ============ -->
  <section>
    <div class="section-head">
      <div class="num">01</div>
      <h2>About me</h2>
    </div>
    <p>I'm <strong>Bhagabata Brahma</strong>, a Computer Science &amp; Engineering graduate focused on building <strong>clear, dependable, and explainable analytics</strong>.</p>
    <p>My work sits at the intersection of <strong>SQL Server, Power BI, Excel, Python, and data governance</strong>. I translate business questions into structured datasets, validated metrics, and reports people can understand and act on — with documentation that shows what was built, what is reproducible, and what still needs a local environment.</p>
    <p><strong>Professional focus:</strong> Early-career opportunities in <strong>Data Analysis, Business Intelligence, Power BI reporting, and Data Quality / Governance.</strong></p>
    <ul class="checklist">
      <li>Business requirements → structured datasets &amp; validated metrics</li>
      <li>Data quality profiling, deduplication, and stewardship concepts</li>
      <li>Metadata, lineage, and governance documentation</li>
      <li>Microsoft Dynamics 365 Finance &amp; Operations (X++) development</li>
    </ul>
  </section>

  <!-- ============ TECH STACK ============ -->
  <section id="technology-stack">
    <div class="section-head">
      <div class="num">02</div>
      <h2>Technology stack</h2>
    </div>
    <div class="badge-grid">
      <a class="tech-badge sql" href="#projects" title="SQL Server & T-SQL">SQL Server &amp; T-SQL</a>
      <a class="tech-badge powerbi" href="#projects" title="Power BI & DAX">Power BI &amp; DAX</a>
      <a class="tech-badge excel" href="#projects" title="Advanced Excel">Advanced Excel</a>
      <a class="tech-badge python" href="#projects" title="Python analytics">Python &amp; pandas</a>
      <a class="tech-badge" href="#projects" title="Data quality & governance">Data Quality &amp; Governance</a>
      <a class="tech-badge" href="#projects" title="Dynamics 365 F&amp;O">Dynamics 365 F&amp;O / X++</a>
      <a class="tech-badge" href="#projects" title="Metadata &amp; lineage">Metadata &amp; Lineage</a>
      <a class="tech-badge" href="#projects" title="Git &amp; GitHub">Git &amp; GitHub</a>
    </div>
  </section>

  <!-- ============ PROJECTS ============ -->
  <section id="featured-projects">
    <div class="section-head">
      <div class="num">03</div>
      <h2>Featured projects</h2>
    </div>
    <p class="card-meta" style="margin:0 0 16px">Six independent portfolio case studies. Each links to source code and documentation.</p>
    <div class="card-grid">
      <div class="card">
        <div class="card-head">
          <div class="card-num">01</div>
          <h3 class="card-title">UrbanCart — Retail Analytics</h3>
        </div>
        <div class="card-meta">SQL Server • Power BI • Excel • Synthetic retail data</div>
        <p>Sales, customers, returns and channel analysis with SQL reporting views and a Power BI report package. Data-quality concerns documented.</p>
        <div class="links">
          <a href="https://github.com/bhagabatabrahma0106-dotcom/UrbanCartAnalysis" target="_blank">Source code →</a>
          <a href="https://github.com/bhagabatabrahma0106-dotcom/UrbanCartAnalysis/blob/main/docs/SETUP.md" target="_blank">Setup →</a>
        </div>
      </div>
      <div class="card">
        <div class="card-head">
          <div class="card-num">02</div>
          <h3 class="card-title">Pizza Sales — Performance Analysis</h3>
        </div>
        <div class="card-meta">T-SQL • Power BI • Transactional CSV</div>
        <p>Sales value, orders, product performance and category/size mix analysis.</p>
        <div class="links">
          <a href="https://github.com/bhagabatabrahma0106-dotcom/Pizza_Sales_Analysis" target="_blank">Source code →</a>
          <a href="https://github.com/bhagabatabrahma0106-dotcom/Pizza_Sales_Analysis/blob/main/docs/REPRODUCTION.md" target="_blank">Guide →</a>
        </div>
      </div>
      <div class="card">
        <div class="card-head">
          <div class="card-num">03</div>
          <h3 class="card-title">EdTech App — Market Analysis</h3>
        </div>
        <div class="card-meta">Python • pandas • SQL • K-Means clustering</div>
        <p>Education mobile apps: installs, reviews, ratings, visualizations and clustering.</p>
        <div class="links">
          <a href="https://github.com/bhagabatabrahma0106-dotcom/EdTech-Analysis" target="_blank">Source code →</a>
          <a href="https://github.com/bhagabatabrahma0106-dotcom/EdTech-Analysis/blob/main/docs/REPRODUCTION.md" target="_blank">Guide →</a>
        </div>
      </div>
      <div class="card">
        <div class="card-head">
          <div class="card-num">04</div>
          <h3 class="card-title">SuperStore — Data Management</h3>
        </div>
        <div class="card-meta">Python • SQL Server • Excel/CSV</div>
        <p>Extract → clean → model → analyze workflow with dashboard walkthrough video.</p>
        <div class="links">
          <a href="https://github.com/bhagabatabrahma0106-dotcom/End-To-End-Data-Management" target="_blank">Source code →</a>
          <a href="https://github.com/bhagabatabrahma0106-dotcom/End-To-End-Data-Management/blob/main/docs/REPRODUCTION.md" target="_blank">Guide →</a>
        </div>
      </div>
      <div class="card">
        <div class="card-head">
          <div class="card-num">05</div>
          <h3 class="card-title">Banking Transaction Analysis</h3>
        </div>
        <div class="card-meta">Python • Excel • SQL Server • EDA</div>
        <p>Transaction types, channels, monthly patterns and exploratory risk indicators.</p>
        <div class="links">
          <a href="https://github.com/bhagabatabrahma0106-dotcom/Python-Data_Anlysis" target="_blank">Source code →</a>
          <a href="https://github.com/bhagabatabrahma0106-dotcom/Python-Data_Anlysis/blob/main/docs/REPRODUCTION.md" target="_blank">Guide →</a>
        </div>
      </div>
      <div class="card">
        <div class="card-head">
          <div class="card-num">06</div>
          <h3 class="card-title">Dynamics 365 F&amp;O — ERP Samples</h3>
        </div>
        <div class="card-meta">X++ • SSRS • Functional design</div>
        <p>Dynamics 365 Finance &amp; Operations exports, reporting material and customization examples.</p>
        <div class="links">
          <a href="https://github.com/bhagabatabrahma0106-dotcom/ERP-Reporting-Data-Analysis-using-Microsoft-Dynamics-365-F-O" target="_blank">Source code →</a>
          <a href="https://github.com/bhagabatabrahma0106-dotcom/ERP-Reporting-Data-Analysis-using-Microsoft-Dynamics-365-F-O/blob/main/docs/SETUP_AND_REVIEW.md" target="_blank">Review →</a>
        </div>
      </div>
    </div>
    <p style="margin-top:16px;color:var(--muted);font-size:13px">More: <a href="https://github.com/bhagabatabrahma0106-dotcom/INTERVIEW-GUIDE" target="_blank">Interview Preparation Guide</a> · <a href="https://github.com/bhagabatabrahma0106-dotcom/Excel-Advanced-Website" target="_blank">Advanced Excel Reference</a> · <a href="https://github.com/bhagabatabrahma0106-dotcom?tab=repositories" target="_blank">All repositories</a></p>
  </section>

  <div class="divider"></div>

  <!-- ============ EXPERIENCE ============ -->
  <section id="experience">
    <div class="section-head">
      <div class="num">04</div>
      <h2>Experience &amp; education</h2>
    </div>
    <div class="timeline">
      <div class="tl-item">
        <div class="tl-head">
          <span class="tl-title">Data Analyst Intern</span>
          <span class="tl-date">Oct 2025 – Feb 2026</span>
        </div>
        <div class="tl-org">Data Gyan</div>
        <ul class="tl-bullet">
          <li>Profiled 5,000+ B2B customer records with SQL validation</li>
          <li>Removed 300+ duplicates through cleaning workflows</li>
          <li>Prepared three Power BI reports for stakeholder review</li>
        </ul>
      </div>
      <div class="tl-item">
        <div class="tl-head">
          <span class="tl-title">Finance Operations / Dynamics 365 F&amp;O Intern → Trainee</span>
          <span class="tl-date">Oct 2025 – Present</span>
        </div>
        <div class="tl-org">Gohra Technologies · Delhi, NCR</div>
        <ul class="tl-bullet">
          <li>X++ development, application metadata and F&amp;O finance workflows</li>
          <li>Treasury-related data structures and reconciliation-oriented reporting</li>
        </ul>
      </div>
      <div class="tl-item">
        <div class="tl-head">
          <span class="tl-title">B.Tech — Computer Science &amp; Engineering</span>
          <span class="tl-date">2022 – 2026</span>
        </div>
        <div class="tl-org">Satyasai Engineering College, BPUT · <span>CGPA 8.04</span></div>
      </div>
    </div>
  </section>

  <div class="divider"></div>

  <!-- ============ EXPLORING ============ -->
  <section>
    <div class="section-head">
      <div class="num">05</div>
      <h2>Currently exploring</h2>
    </div>
    <ul class="checklist">
      <li>SQL Server query optimization and relational modeling</li>
      <li>Advanced DAX and Power BI semantic models</li>
      <li>Data governance, metadata, lineage and data quality</li>
      <li>Reproducible analytics projects and clearer READMEs</li>
    </ul>
  </section>

  <div class="divider"></div>

  <!-- ============ CONNECT ============ -->
  <section class="connect">
    <h2>Let's connect</h2>
    <p style="margin:0 0 16px;color:var(--muted)">I'm open to conversations about Data Analyst, Power BI / BI reporting, SQL, and Data Quality &amp; Governance roles.</p>
    <div class="connect-grid">
      <div class="connect-card">
        <span class="icon">💼</span>
        <span class="label">LinkedIn</span>
        <span class="value"><a href="https://www.linkedin.com/in/bhagabata-brahma/" target="_blank">in/bhagabata-brahma</a></span>
      </div>
      <div class="connect-card">
        <span class="icon">🌐</span>
        <span class="label">Portfolio</span>
        <span class="value"><a href="https://bhagabata-brahma-data-analyst.vercel.app/" target="_blank">bhagabata-brahma-data-analyst.vercel.app</a></span>
      </div>
      <div class="connect-card">
        <span class="icon">✉️</span>
        <span class="label">Email</span>
        <span class="value"><a href="mailto:bhagabatabrahma0106@gmail.com">bhagabatabrahma0106@gmail.com</a></span>
      </div>
      <div class="connect-card">
        <span class="icon">🐙</span>
        <span class="label">GitHub</span>
        <span class="value"><a href="https://github.com/bhagabatabrahma0106-dotcom" target="_blank">bhagabatabrahma0106-dotcom</a></span>
      </div>
    </div>
  </section>

  <div class="cta-box">
    <h3>Want to see the work?</h3>
    <p>Browse all repositories, or start with the featured projects above.</p>
    <a class="btn" href="https://github.com/bhagabatabrahma0106-dotcom?tab=repositories" target="_blank">Explore repositories →</a>
  </div>

  <footer>
    © 2026 Bhagabata Brahma · Built with GitHub · <a href="https://www.linkedin.com/in/bhagabata-brahma/" target="_blank">LinkedIn</a> · <a href="https://bhagabata-brahma-data-analyst.vercel.app/" target="_blank">Portfolio</a>
  </footer>

</div>
</body>
</html>
