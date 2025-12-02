<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Temple Digital Group</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, Helvetica, sans-serif;
            background: #0d1117;
            color: #eef2f5;
        }
        header {
            padding: 40px 20px;
            text-align: center;
            background: linear-gradient(135deg, #0d1117, #1b2330);
        }
        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        h2 {
            font-weight: 300;
            opacity: 0.8;
        }
        .section {
            max-width: 900px;
            margin: 50px auto;
            padding: 20px;
            background: #161b22;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0,0,0,0.3);
        }
        .section h3 {
            margin-bottom: 10px;
            color: #58a6ff;
        }
        .gcp-services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        .card {
            background: #0d1117;
            padding: 20px;
            border-radius: 8px;
            border: 1px solid #30363d;
            text-align: center;
        }
        footer {
            text-align: center;
            padding: 40px 10px;
            font-size: 0.9rem;
            opacity: 0.7;
        }
        a {
            color: #58a6ff;
            text-decoration: none;
        }
        a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <header>
        <h1>Temple Digital Group</h1>
        <h2>Compliant & Privacy‑Focused Trading, Liquidity, and Asset Issuance Platform</h2>
        <p>Powered by the Canton Network • Supported by Google Cloud</p>
    </header>

    <div class="section">
        <h3>About Our Platform</h3>
        <p>
            Temple is a compliant and privacy‑preserving digital asset platform enabling institutional‑grade
            trading, liquidity management, and tokenized asset issuance. Built on the Canton Network, we
            support secure markets for Canton Coin, Bitcoin, stablecoins, and permissioned digital assets.
        </p>
        <p>
            Our infrastructure leverages Google Cloud for scalable, reliable, and secure operations across
            all components of the trading lifecycle.
        </p>
    </div>

    <div class="section">
        <h3>Google Cloud Services We Use</h3>
        <div class="gcp-services">
            <div class="card">Google Kubernetes Engine (GKE)</div>
            <div class="card">Compute Engine</div>
            <div class="card">Cloud SQL</div>
            <div class="card">BigQuery</div>
            <div class="card">Secret Manager</div>
            <div class="card">Cloud Storage</div>
        </div>
        <p style="margin-top:20px;">
            These services power Temple's secure execution environment, analytics pipeline, infrastructure automation,
            and confidential data handling.
        </p>
    </div>

    <div class="section">
        <h3>Canton Network Integration</h3>
        <p>
            Temple utilizes Canton’s privacy‑enabled smart contracts and interoperable architecture to ensure
            deterministic confidentiality, regulated asset issuance, and cross‑network compliance.
        </p>
    </div>

    <div class="section">
        <h3>Contact</h3>
        <p>Email: <a href="mailto:evan@templedigitalgroup.cc">evan@templedigitalgroup.cc</a></p>
        <p>Website: <a href="https://templedigitalgroup.cc" target="_blank">templedigitalgroup.cc</a></p>
    </div>

    <footer>
        © 2025 Temple Digital Group — All Rights Reserved.
    </footer>
</body>
</html>
