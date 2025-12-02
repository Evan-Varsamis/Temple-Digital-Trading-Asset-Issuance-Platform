<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Temple Digital Group | Canton Network & Google Cloud Powered Digital Asset Platform</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta
    name="description"
    content="Temple Digital Group is a compliant, privacy-focused trading, liquidity, and asset issuance platform built on the Canton Network and powered by Google Cloud."
  />
  <style>
    :root {
      --bg: #f5f5f7;
      --bg-elevated: #ffffff;
      --border-subtle: #d2d2d7;
      --border-soft: #e5e5ea;
      --text-main: #111111;
      --text-muted: #6e6e73;
      --text-soft: #a1a1a6;
      --accent: #0071e3;
      --accent-soft: #e8f2ff;
      --radius-lg: 26px;
      --radius-md: 16px;
      --max-width: 1080px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text-main);
      -webkit-font-smoothing: antialiased;
      line-height: 1.6;
      margin: 0;
    }

    .page {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: #ffffff;
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 14px 20px 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo-mark {
      width: 28px;
      height: 28px;
      border-radius: 9px;
      background: linear-gradient(135deg, #f5f5f7, #d2d2d7);
      border: 0.5px solid #c7c7cc;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
    }

    .logo-mark::before {
      content: "";
      width: 16px;
      height: 16px;
      border-radius: 50%;
      border: 1px solid #a1a1a6;
    }

    .logo-text-main {
      font-size: 0.95rem;
      font-weight: 600;
      letter-spacing: 0.04em;
    }

    .logo-text-sub {
      font-size: 0.72rem;
      color: var(--text-soft);
      text-transform: uppercase;
      letter-spacing: 0.16em;
    }

    .nav-right {
      display: flex;
      align-items: center;
      gap: 16px;
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .pill {
      border-radius: 999px;
      padding: 3px 10px 3px 4px;
      border: 1px solid var(--border-soft);
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #f9f9fb;
    }

    .pill-dot {
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: #34c759;
    }

    .primary-btn {
      border-radius: 999px;
      padding: 6px 14px;
      border: 0.5px solid transparent;
      font-size: 0.8rem;
      font-weight: 500;
      cursor: pointer;
      color: #ffffff;
      background: #0071e3;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
      line-height: 1.2;
    }

    .primary-btn span.icon {
      font-size: 0.9rem;
    }

    .primary-btn:hover {
      background: #0077ed;
      transition: background-color 0.15s ease-out;
    }

    .hero {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 26px 20px 40px;
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr);
      gap: 32px;
      align-items: center;
    }

    .hero-title-pill {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      border-radius: 999px;
      padding: 4px 10px;
      background: #f5f5f7;
      border: 1px solid var(--border-soft);
      font-size: 0.72rem;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .hero-title-pill-badge {
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.7rem;
      background: #111111;
      color: #f5f5f7;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

    .hero h1 {
      font-size: 2.3rem;
      line-height: 1.15;
      letter-spacing: -0.03em;
      margin-bottom: 12px;
      font-weight: 600;
    }

    .hero h1 span.em {
      color: #111111;
    }

    .hero-subtitle {
      color: var(--text-muted);
      font-size: 0.96rem;
      max-width: 520px;
      margin-bottom: 16px;
    }

    .hero-sub-highlight {
      color: #111111;
      font-weight: 500;
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      margin-bottom: 18px;
      font-size: 0.82rem;
      color: var(--text-soft);
    }

    .hero-meta span.dot {
      width: 3px;
      height: 3px;
      border-radius: 999px;
      background: var(--text-soft);
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      margin-bottom: 10px;
    }

    .secondary-link {
      font-size: 0.82rem;
      color: var(--accent);
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }

    .secondary-link span.icon {
      font-size: 0.9rem;
    }

    .secondary-link:hover {
      text-decoration: underline;
    }

    .hero-footnote {
      font-size: 0.76rem;
      color: var(--text-soft);
      margin-top: 6px;
    }

    .hero-footnote span.tag {
      padding: 2px 8px;
      border-radius: 999px;
      border: 1px solid var(--border-soft);
      background: #f9f9fb;
      margin-right: 6px;
      font-size: 0.72rem;
    }

    .hero-right {
      position: relative;
    }

    .panel {
      background: var(--bg-elevated);
      border-radius: var(--radius-lg);
      border: 1px solid var(--border-subtle);
      padding: 18px 18px 14px;
    }

    .panel-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
    }

    .panel-title {
      font-size: 0.9rem;
      font-weight: 500;
    }

    .panel-badge {
      font-size: 0.7rem;
      padding: 3px 8px;
      border-radius: 999px;
      border: 1px solid var(--border-subtle);
      background: #f5f5f7;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-soft);
    }

    .panel-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
      margin-bottom: 10px;
    }

    .chip {
      border-radius: 12px;
      background: #fafafa;
      border: 1px solid var(--border-soft);
      padding: 7px 9px;
      font-size: 0.78rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .chip-label {
      color: var(--text-soft);
    }

    .chip-value {
      font-weight: 500;
      font-size: 0.8rem;
      color: #111111;
    }

    .chip-value.badge {
      padding: 2px 6px;
      border-radius: 999px;
      background: var(--accent-soft);
      border: 0.5px solid #b2cfff;
      font-size: 0.76rem;
    }

    .panel-divider {
      height: 1px;
      border-radius: 999px;
      background: #e5e5ea;
      margin: 6px 0 8px;
    }

    .panel-rows {
      font-size: 0.78rem;
      color: var(--text-soft);
      display: grid;
      gap: 5px;
    }

    .panel-row {
      display: flex;
      justify-content: space-between;
      gap: 8px;
    }

    .tag-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 6px;
    }

    .small-tag {
      font-size: 0.7rem;
      padding: 2px 7px;
      border-radius: 999px;
      border: 1px solid var(--border-soft);
      background: #fafafa;
      color: var(--text-soft);
    }

    .panel-footer {
      margin-top: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.74rem;
      color: var(--text-soft);
    }

    .panel-footer span.hl {
      color: #111111;
      font-weight: 500;
    }

    main {
      flex: 1;
      padding: 30px 16px 46px;
    }

    .main-inner {
      max-width: var(--max-width);
      margin: 0 auto;
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.9fr);
      gap: 20px;
    }

    .card {
      background: var(--bg-elevated);
      border-radius: var(--radius-lg);
      border: 1px solid var(--border-subtle);
      padding: 18px 18px 14px;
    }

    .card h2 {
      font-size: 1.05rem;
      margin-bottom: 4px;
      font-weight: 500;
    }

    .card-subtitle {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .list {
      list-style: none;
      font-size: 0.86rem;
      color: var(--text-muted);
      display: grid;
      gap: 6px;
    }

    .list li::before {
      content: "·";
      color: var(--text-soft);
      display: inline-block;
      margin-right: 6px;
      font-size: 1.1rem;
      vertical-align: middle;
    }

    .pill-row {
      margin-top: 10px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .pill-soft {
      font-size: 0.75rem;
      padding: 4px 9px;
      border-radius: 999px;
      background: #f9f9fb;
      border: 1px solid var(--border-soft);
      color: var(--text-soft);
    }

    .pill-soft.accent {
      border-color: #c7dfff;
      background: #f0f5ff;
      color: #111111;
    }

    .pill-soft.warn {
      border-color: #ffd8d2;
      background: #fff4f2;
      color: #b3261e;
    }

    .kv {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.83rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .kv-label {
      color: var(--text-soft);
    }

    .kv-value {
      color: #111111;
      font-weight: 500;
      text-align: right;
    }

    .contact-card {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: var(--radius-md);
      background: #fafafa;
      border: 1px solid var(--border-soft);
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .contact-card a {
      color: var(--accent);
      text-decoration: none;
    }

    .contact-card a:hover {
      text-decoration: underline;
    }

    footer {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 12px 16px 24px;
      font-size: 0.74rem;
      color: var(--text-soft);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      border-top: 1px solid var(--border-subtle);
    }

    footer a {
      color: var(--accent);
      text-decoration: none;
    }

    footer a:hover {
      text-decoration: underline;
    }

    @media (max-width: 880px) {
      .hero {
        grid-template-columns: minmax(0, 1fr);
      }
      .hero-right {
        order: -1;
      }
      .main-inner {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    @media (max-width: 640px) {
      .nav-right {
        display: none;
      }
      .hero h1 {
        font-size: 1.8rem;
      }
      .card,
      .panel {
        padding: 16px 14px 12px;
      }
      .hero {
        padding-top: 18px;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <header>
      <div class="nav">
        <div class="logo">
          <div class="logo-mark"></div>
          <div>
            <div class="logo-text-main">Temple Digital Group</div>
            <div class="logo-text-sub">Canton • Google Cloud</div>
          </div>
        </div>
        <div class="nav-right">
          <div class="pill">
            <span class="pill-dot"></span>
            <span>Institutional Digital Asset Platform</span>
          </div>
          <a class="primary-btn" href="mailto:evan@templedigitalgroup.cc">
            <span class="icon">✉️</span>
            <span>Contact Sales</span>
          </a>
        </div>
      </div>

      <section class="hero">
        <div>
          <div class="hero-title-pill">
            <span class="hero-title-pill-badge">Compliant & Private</span>
            <span>Trading · Liquidity · Asset Issuance</span>
          </div>
          <h1>
            A <span class="em">Canton Network</span> digital asset platform<br />
            architected on <span class="em">Google Cloud</span>.
          </h1>
          <p class="hero-subtitle">
            Temple Digital Group delivers a compliant, privacy-focused infrastructure for trading, liquidity management
            and tokenized asset issuance — combining
            <span class="hero-sub-highlight">Canton’s interoperable smart contracts</span> with
            <span class="hero-sub-highlight">Google Cloud’s secure, scalable foundation</span>.
          </p>
          <div class="hero-meta">
            <span>Central limit orderbook for Canton Coin, Bitcoin, stablecoins & permissioned assets</span>
            <span class="dot"></span>
            <span>Designed for institutional confidentiality and regulatory alignment</span>
          </div>
          <div class="hero-actions">
            <a class="primary-btn" href="https://templedigitalgroup.cc" target="_blank" rel="noopener noreferrer">
              <span class="icon">▶</span>
              <span>View Solution Overview</span>
            </a>
            <a class="secondary-link" href="mailto:evan@templedigitalgroup.cc">
              <span class="icon">↗</span>
              <span>Request technical briefing</span>
            </a>
          </div>
          <div class="hero-footnote">
            <span class="tag">Powered by Google Cloud</span>
            <span class="tag">Built on Canton Network</span>
            Purpose-built for regulated institutions operating in tokenized capital markets.
          </div>
        </div>

        <div class="hero-right">
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">Temple Architecture Snapshot</div>
              <div class="panel-badge">Google Cloud</div>
            </div>
            <div class="panel-grid">
              <div class="chip">
                <span class="chip-label">Compute Fabric</span>
                <span class="chip-value">GKE + Compute Engine</span>
              </div>
              <div class="chip">
                <span class="chip-label">Data Layer</span>
                <span class="chip-value">Cloud SQL + BigQuery</span>
              </div>
              <div class="chip">
                <span class="chip-label">Secrets & Keys</span>
                <span class="chip-value badge">Secret Manager</span>
              </div>
              <div class="chip">
                <span class="chip-label">Observability</span>
                <span class="chip-value">Cloud Logging & Monitoring</span>
              </div>
            </div>

            <div class="panel-divider"></div>

            <div class="panel-rows">
              <div class="panel-row">
                <span>Trading & Liquidity Engine</span>
                <span>Central limit orderbook deployed on GKE</span>
              </div>
              <div class="panel-row">
                <span>Canton Network Bridge</span>
                <span>Privacy-preserving smart contracts & settlement</span>
              </div>
              <div class="panel-row">
                <span>Compliance & Controls</span>
                <span>Policy-driven workflows, audit-ready logging</span>
              </div>
            </div>

            <div class="tag-row">
              <span class="small-tag">Tokenized Assets</span>
              <span class="small-tag">Institutional Trading</span>
              <span class="small-tag">Regulated Environments</span>
              <span class="small-tag">Confidential By Design</span>
            </div>

            <div class="panel-footer">
              <span>Regions: <span class="hl">Google Cloud global regions (US focus)</span></span>
              <span>Latency-conscious, HA-ready architecture</span>
            </div>
          </div>
        </div>
      </section>
    </header>

    <main>
      <div class="main-inner">
        <section class="card">
          <h2>Platform Overview</h2>
          <p class="card-subtitle">
            Temple Digital Group brings together Canton’s privacy-first smart contract network with Google Cloud’s
            secure infrastructure to enable compliant digital asset markets.
          </p>
          <ul class="list">
            <li>
              <strong>Trading & Liquidity:</strong> Central limit orderbook for Canton-native assets, Bitcoin,
              stablecoins, and permissioned tokenized instruments.
            </li>
            <li>
              <strong>Asset Issuance & Lifecycle:</strong> End-to-end issuance, management, settlement, and redemption
              of tokenized assets with deterministic privacy.
            </li>
            <li>
              <strong>Confidentiality by design:</strong> Canton Network’s architecture ensures that only entitled
              parties see transaction data, supporting institutional confidentiality requirements.
            </li>
            <li>
              <strong>Cloud-native resilience:</strong> Architected on Google Cloud using containerized workloads,
              managed databases, and integrated observability.
            </li>
          </ul>
          <div class="pill-row">
            <span class="pill-soft accent">For banks, broker-dealers, and digital asset platforms</span>
            <span class="pill-soft">Primary use cases: tokenized markets, settlement, and liquidity hubs</span>
          </div>
        </section>

        <section class="card">
          <h2>Google Cloud Integration</h2>
          <p class="card-subtitle">
            The Temple platform is engineered to take advantage of managed Google Cloud services for security, scale,
            and operational excellence.
          </p>
          <div class="kv">
            <span class="kv-label">Compute & Orchestration</span>
            <span class="kv-value">Google Kubernetes Engine (GKE), Compute Engine</span>
          </div>
          <div class="kv">
            <span class="kv-label">Data & Analytics</span>
            <span class="kv-value">Cloud SQL, BigQuery, Cloud Storage</span>
          </div>
          <div class="kv">
            <span class="kv-label">Security & Secrets</span>
            <span class="kv-value">Secret Manager, IAM, VPC</span>
          </div>
          <div class="kv">
            <span class="kv-label">Operations</span>
            <span class="kv-value">Cloud Logging, Cloud Monitoring</span>
          </div>

          <div class="pill-row">
            <span class="pill-soft">Segregated environments for dev / test / prod</span>
            <span class="pill-soft">Auditable change management and deployment pipelines</span>
            <span class="pill-soft warn">Designed to align with US regulatory & data-protection expectations</span>
          </div>

          <div class="contact-card">
            <div style="margin-bottom:4px; font-weight:500; color:#111111;">
              Contact Temple Digital Group
            </div>
            <div>For architecture deep-dives, integration discussions, or co-innovation on Canton-based markets:</div>
            <div style="margin-top:6px;">
              Email:
              <a href="mailto:evan@templedigitalgroup.cc">evan@templedigitalgroup.cc</a>
              &nbsp;|&nbsp;
              Website:
              <a href="https://templedigitalgroup.cc" target="_blank" rel="noopener noreferrer">
                templedigitalgroup.cc
              </a>
            </div>
          </div>
        </section>
      </div>
    </main>

    <footer>
      <div>© 2025 Temple Digital Group. All rights reserved.</div>
      <div>
        Built on Canton Network · Powered by
        <a href="https://cloud.google.com" target="_blank" rel="noopener noreferrer">Google Cloud</a>
      </div>
    </footer>
  </div>
</body>
</html>
