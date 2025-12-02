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
      --bg: #050814;
      --bg-elevated: #0d111f;
      --bg-soft: #101729;
      --accent: #3cb6ff;
      --accent-soft: rgba(60, 182, 255, 0.1);
      --accent-secondary: #6b8bff;
      --border-subtle: #1f2937;
      --text-main: #e5ecf5;
      --text-muted: #9caecb;
      --danger: #ff5c7a;
      --success: #38d996;
      --warning: #ffc857;
      --radius-lg: 18px;
      --radius-md: 12px;
      --shadow-soft: 0 18px 40px rgba(0, 0, 0, 0.55);
      --shadow-subtle: 0 12px 26px rgba(0, 0, 0, 0.45);
      --max-width: 1080px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #111827 0, #050814 55%, #02040a 100%);
      color: var(--text-main);
      -webkit-font-smoothing: antialiased;
      line-height: 1.6;
    }

    .page {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      border-bottom: 1px solid rgba(148, 163, 184, 0.25);
      background: radial-gradient(circle at 0 0, rgba(148, 163, 255, 0.12), transparent 60%),
                  radial-gradient(circle at 100% 0, rgba(34, 211, 238, 0.12), transparent 55%),
                  linear-gradient(to bottom, rgba(15, 23, 42, 0.9), rgba(15, 23, 42, 0.85));
      position: relative;
      overflow: hidden;
    }

    .nav {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 18px 20px 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      position: relative;
      z-index: 2;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo-mark {
      width: 32px;
      height: 32px;
      border-radius: 12px;
      background: radial-gradient(circle at 30% 20%, #ffffff, #e0f2fe 30%, #0ea5e9 60%, #0369a1 100%);
      box-shadow: 0 0 25px rgba(56, 189, 248, 0.8);
      position: relative;
      overflow: hidden;
    }

    .logo-mark::before,
    .logo-mark::after {
      content: "";
      position: absolute;
      inset: 7px;
      border-radius: 8px;
      border: 2px solid rgba(15, 23, 42, 0.8);
      transform: rotate(12deg);
    }

    .logo-mark::after {
      inset: 10px;
      border-radius: 999px;
      border: 1px solid rgba(15, 23, 42, 0.9);
      transform: rotate(-18deg);
    }

    .logo-text-main {
      font-size: 1.1rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }

    .logo-text-sub {
      font-size: 0.75rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.2em;
    }

    .nav-right {
      display: flex;
      align-items: center;
      gap: 20px;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .pill {
      border-radius: 999px;
      padding: 4px 10px;
      border: 1px solid rgba(148, 163, 184, 0.35);
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(15, 23, 42, 0.75);
    }

    .pill-dot {
      width: 7px;
      height: 7px;
      border-radius: 999px;
      background: var(--success);
      box-shadow: 0 0 0 6px rgba(56, 217, 150, 0.25);
    }

    .primary-btn {
      border-radius: 999px;
      padding: 8px 16px;
      border: none;
      font-size: 0.85rem;
      font-weight: 500;
      cursor: pointer;
      color: #0b1220;
      background: linear-gradient(135deg, #38bdf8, #6366f1);
      box-shadow: 0 14px 30px rgba(59, 130, 246, 0.45);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      text-decoration: none;
    }

    .primary-btn span.icon {
      font-size: 1rem;
    }

    .primary-btn:hover {
      filter: brightness(1.04);
      transform: translateY(-1px);
      transition: all 0.12s ease-out;
    }

    .hero {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 26px 20px 46px;
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr);
      gap: 34px;
      align-items: center;
      position: relative;
      z-index: 2;
    }

    .hero-title-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border-radius: 999px;
      padding: 4px 10px 4px 4px;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.35);
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .hero-title-pill-badge {
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.13em;
      background: rgba(59, 130, 246, 0.15);
      color: #bfdbfe;
    }

    .hero h1 {
      font-size: 2.25rem;
      line-height: 1.2;
      margin-bottom: 12px;
    }

    .hero h1 span.gradient {
      background: linear-gradient(135deg, #38bdf8, #a855f7, #f97316);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .hero-subtitle {
      color: var(--text-muted);
      font-size: 0.98rem;
      max-width: 520px;
      margin-bottom: 18px;
    }

    .hero-sub-highlight {
      color: #e5e7eb;
      font-weight: 500;
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      align-items: center;
      margin-bottom: 22px;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .hero-meta span.dot {
      width: 4px;
      height: 4px;
      border-radius: 999px;
      background: rgba(148, 163, 184, 0.8);
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      margin-bottom: 14px;
    }

    .secondary-link {
      font-size: 0.86rem;
      color: var(--accent);
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .secondary-link span.icon {
      font-size: 0.9rem;
    }

    .hero-footnote {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .hero-footnote span.tag {
      padding: 2px 8px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.4);
      background: rgba(15, 23, 42, 0.9);
      margin-right: 6px;
      font-size: 0.75rem;
    }

    .hero-right {
      position: relative;
    }

    .panel {
      background: radial-gradient(circle at top, rgba(56, 189, 248, 0.14), transparent 50%),
                  radial-gradient(circle at bottom, rgba(79, 70, 229, 0.22), transparent 60%),
                  var(--bg-elevated);
      border-radius: var(--radius-lg);
      border: 1px solid rgba(148, 163, 184, 0.35);
      box-shadow: var(--shadow-soft);
      padding: 18px 18px 16px;
      position: relative;
      overflow: hidden;
    }

    .panel-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
    }

    .panel-title {
      font-size: 0.92rem;
      color: #e5ecf5;
    }

    .panel-badge {
      font-size: 0.7rem;
      padding: 3px 8px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(148, 163, 184, 0.5);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--text-muted);
    }

    .panel-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
      margin-bottom: 10px;
    }

    .chip {
      border-radius: var(--radius-md);
      background: rgba(15, 23, 42, 0.88);
      border: 1px solid rgba(148, 163, 184, 0.45);
      padding: 8px 10px;
      font-size: 0.78rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .chip-label {
      color: var(--text-muted);
    }

    .chip-value {
      font-weight: 500;
      font-size: 0.8rem;
    }

    .chip-value.badge {
      padding: 3px 7px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.12);
      color: #bae6fd;
      border: 1px solid rgba(56, 189, 248, 0.5);
      font-size: 0.75rem;
    }

    .panel-divider {
      height: 1px;
      border-radius: 999px;
      background: linear-gradient(to right, transparent, rgba(148, 163, 184, 0.6), transparent);
      margin: 6px 0 8px;
    }

    .panel-rows {
      font-size: 0.78rem;
      color: var(--text-muted);
      display: grid;
      gap: 6px;
    }

    .panel-row {
      display: flex;
      justify-content: space-between;
      gap: 10px;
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
      border: 1px solid rgba(148, 163, 184, 0.45);
      background: rgba(15, 23, 42, 0.9);
      color: var(--text-muted);
    }

    .panel-footer {
      margin-top: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.75rem;
      color: var(--text-muted);
    }

    .panel-footer span.hl {
      color: #bfdbfe;
    }

    main {
      flex: 1;
      padding: 30px 16px 50px;
    }

    .main-inner {
      max-width: var(--max-width);
      margin: 0 auto;
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.9fr);
      gap: 24px;
    }

    .card {
      background: var(--bg-elevated);
      border-radius: var(--radius-lg);
      border: 1px solid var(--border-subtle);
      box-shadow: var(--shadow-subtle);
      padding: 18px 18px 16px;
    }

    .card h2 {
      font-size: 1.05rem;
      margin-bottom: 6px;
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
      content: "•";
      color: var(--accent);
      display: inline-block;
      margin-right: 7px;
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
      color: #9ca3af;
    }

    .kv-value {
      color: #e5e7eb;
      font-weight: 500;
    }

    .pill-row {
      margin-top: 8px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .pill-soft {
      font-size: 0.75rem;
      padding: 4px 9px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.45);
      color: var(--text-muted);
    }

    .pill-soft.accent {
      border-color: rgba(56, 189, 248, 0.8);
      background: rgba(15, 23, 42, 0.95);
      color: #e0f2fe;
    }

    .pill-soft.warn {
      border-color: rgba(248, 250, 252, 0.7);
      color: #fee2e2;
    }

    .contact-card {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: var(--radius-md);
      background: rgba(15, 23, 42, 0.9);
      border: 1px dashed rgba(148, 163, 184, 0.6);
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
      padding: 14px 16px 26px;
      font-size: 0.75rem;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      border-top: 1px solid rgba(15, 23, 42, 0.9);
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
        font-size: 1.7rem;
      }
      .card,
      .panel {
        padding: 16px 14px 14px;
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
            <span>Trading • Liquidity • Asset Issuance</span>
          </div>
          <h1>
            A <span class="gradient">Canton Network</span> digital asset platform<br />
            architected on <span class="gradient">Google Cloud</span>.
          </h1>
          <p class="hero-subtitle">
            Temple Digital Group delivers a compliant, privacy-focused infrastructure for trading, liquidity management,
            and tokenized asset issuance — leveraging
            <span class="hero-sub-highlight">Canton’s interoperable smart contracts</span> and
            <span class="hero-sub-highlight">Google Cloud’s secure, scalable foundation</span>.
          </p>
          <div class="hero-meta">
            <span>Central limit orderbook for Canton Coin, Bitcoin, stablecoins & permissioned assets</span>
            <span class="dot"></span>
            <span>Institutional-grade confidentiality & regulatory alignment</span>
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
                <span>Central Limit Orderbook deployed on GKE</span>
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
              <span class="small-tag">Zero-data-leakage design</span>
            </div>

            <div class="panel-footer">
              <span>Regions: <span class="hl">Google Cloud global regions (US focus)</span></span>
              <span>Latency-optimized, HA-ready architecture</span>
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
              parties see transaction data, with institutional confidentiality guarantees.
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
            <span class="pill-soft warn">Designed to align with US regulatory & data-protection requirements</span>
          </div>

          <div class="contact-card">
            <div style="margin-bottom:4px; font-weight:500; color:#e5ecf5;">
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
