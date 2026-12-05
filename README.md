# ⚡ BEBO — Whitepaper Oficial del Ecosistema ZAARD INNOVATION

> **Arquitectura Simbiótica en BNB Smart Chain:** *Uno levanta a todos (`PANGA`, `ZARED`, `ZARD`, `ZYM`) y el que se cae, todos lo levantan.*  
> **Ecosistema:** `ZAARD INNOVATION` · **Sello Técnico:** `XENOCRYPT`

---

## 1. Visión y Tesis Central

**BEBO** nace con un suministro de **1,000,000 tokens** en **BNB Smart Chain** bajo la visión de **ZAARD INNOVATION**: construir un bloque simbiótico donde el impulso de un activo eleve a toda la red y donde, si cualquiera de los tokens sufre una caída o presión bajista, el conjunto de los demás tokens y complementos del ecosistema actúe como palanca para levantarlo.

En los esquemas aislados, cada token compite por separado y una caída puntual suele arrastrar la confianza sin un contrapeso estructural. En **ZAARD INNOVATION**, **BEBO**, **PANGA**, **ZARED**, **ZARD** y **ZYM** operan bajo dos leyes fundamentales:

1. **Ley "Uno Levanta a Todos":** el impulso generado por **BEBO** transmite empuje ascendente y resonancia hacia **PANGA**, **ZARED**, **ZARD** y **ZYM**.
2. **Ley "El Que Se Cae, Todos Lo Levantan":** cuando un token del bloque pierde fuerza o cae por debajo de la referencia colectiva, los demás tokens aportan empuje compensatorio para elevarlo de nuevo.

---

## 2. Arquitectura del Ecosistema (`BEBO` + `PANGA` + `ZARED` + `ZARD` + `ZYM`)

| Token / Nodo | Rol en el Ecosistema | Aporte Simbiótico |
| :--- | :--- | :--- |
| **BEBO** | Catalizador Simbiótico (`1,000,000` supply) | Impulsa al bloque y activa sinergia cruzada |
| **PANGA** | Rescate, impulso y comunidad | Participa en el levantamiento mutuo y tracción |
| **ZARED** | Profundidad de liquidez y soporte | Refuerza estabilidad y continuidad del flujo |
| **ZARD** | Núcleo fénix y ancla del ecosistema | Sostiene identidad, resonancia y equilibrio |
| **ZYM** | Lógica computacional y precisión | Acompaña la eficiencia técnica y operativa |


                    +---------------------------------------+
                    |         BEBO (1,000,000 Supply)       |
                    |   Catalizador Simbiótico · BSC        |
                    +-------------------+-------------------+
                                        |
              +-------------------------+-------------------------+
              |                         |                         |
              v                         v                         v
       +-------------+           +-------------+           +-------------+
       |    PANGA    |           |    ZARED    |           |    ZARD     |
       +------+------+           +------+------+           +------+------+
              |                         |                         |
              +-------------------------+-------------------------+
                                        |
                                        v
                                 +-------------+
                                 |     ZYM     |
                                 +-------------+
   Regla: Uno levanta a todos | El que se cae, todos lo levantan

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BEBO Whitepaper | ZAARD INNOVATION</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <script>
        window.MathJax = {
            tex: {
                inlineMath: [['$', '$'], ['\\(', '\\)']],
                displayMath: [['$$', '$$'], ['\\[', '\\]']]
            }
        };
    </script>
    <script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
    <style>
        :root {
            --bg-dark: #070312;
            --purple-glow: #c084fc;
            --blue-bright: #38bdf8;
            --green-mint: #34d399;
            --text-light: #f8fafc;
            --text-soft: #cbd5e1;
            --panel-bg: rgba(18, 9, 42, 0.88);
            --border-line: rgba(125, 211, 252, 0.42);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background:
                radial-gradient(circle at 12% 10%, rgba(168, 85, 247, 0.35), transparent 45%),
                radial-gradient(circle at 88% 15%, rgba(52, 211, 153, 0.25), transparent 45%),
                radial-gradient(circle at 50% 85%, rgba(56, 189, 248, 0.25), transparent 50%),
                var(--bg-dark);
            color: var(--text-light);
            line-height: 1.7;
            padding: 20px 14px 50px;
        }

        .container {
            max-width: 1040px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 22px;
        }

        .hero-card {
            background: linear-gradient(120deg, rgba(76, 29, 149, 0.85), rgba(29, 78, 216, 0.72), rgba(5, 150, 105, 0.72));
            border: 2px solid var(--blue-bright);
            border-radius: 22px;
            padding: 28px 22px;
            text-align: center;
            box-shadow: 0 0 40px rgba(56, 189, 248, 0.28), 0 0 60px rgba(192, 132, 252, 0.22);
        }

        .hero-tag {
            display: inline-block;
            font-family: 'Orbitron', sans-serif;
            font-size: 0.76rem;
            font-weight: 800;
            letter-spacing: 1px;
            color: var(--green-mint);
            background: rgba(7, 3, 18, 0.7);
            border: 1px solid var(--green-mint);
            padding: 5px 14px;
            border-radius: 999px;
            margin-bottom: 12px;
        }

        .hero-title {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(1.65rem, 4vw, 2.55rem);
            font-weight: 900;
            color: var(--purple-glow);
            text-shadow: 0 0 22px rgba(168, 85, 247, 0.85), 0 0 40px rgba(56, 189, 248, 0.45);
            margin-bottom: 8px;
        }

        .hero-subtitle {
            font-size: 1.02rem;
            color: #e2e8f0;
            max-width: 780px;
            margin: 0 auto 14px;
        }

        .token-pills {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            margin-top: 10px;
        }

        .pill {
            font-family: 'Orbitron', sans-serif;
            font-size: 0.82rem;
            font-weight: 800;
            padding: 6px 14px;
            border-radius: 10px;
            background: rgba(7, 3, 18, 0.75);
            border: 1px solid rgba(255, 255, 255, 0.22);
        }

        .section-card {
            background: var(--panel-bg);
            border: 1.5px solid var(--border-line);
            border-radius: 20px;
            padding: 22px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
        }

        h2 {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.2rem;
            color: var(--blue-bright);
            margin-bottom: 12px;
        }

        h3 {
            font-family: 'Orbitron', sans-serif;
            font-size: 0.98rem;
            color: var(--green-mint);
            margin: 14px 0 6px;
        }

        p {
            color: var(--text-soft);
            margin-bottom: 10px;
            font-size: 0.95rem;
        }

        .eq-box {
            background: rgba(7, 3, 18, 0.85);
            border-left: 4px solid var(--purple-glow);
            border-radius: 12px;
            padding: 14px 16px;
            margin: 10px 0 14px;
            overflow-x: auto;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 14px;
            margin-top: 10px;
        }

        .mini-card {
            background: rgba(11, 5, 28, 0.9);
            border: 1px solid rgba(192, 132, 252, 0.35);
            border-radius: 14px;
            padding: 14px;
        }

        .mini-card strong {
            color: #fff;
            font-family: 'Orbitron', sans-serif;
            font-size: 0.88rem;
        }

        .sim-controls {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 14px;
            margin: 14px 0 18px;
        }

        .control-box {
            background: rgba(11, 5, 28, 0.9);
            border: 1px solid rgba(52, 211, 153, 0.35);
            border-radius: 12px;
            padding: 12px;
        }

        .control-box label {
            display: block;
            font-size: 0.82rem;
            font-weight: 600;
            color: var(--green-mint);
            margin-bottom: 6px;
        }

        .control-box input[type="range"],
        .control-box select {
            width: 100%;
            accent-color: var(--green-mint);
            background: #140830;
            color: #fff;
            border: 1px solid var(--border-line);
            border-radius: 8px;
            padding: 6px;
        }

        .bars-grid {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 12px;
        }

        .bar-row {
            display: grid;
            grid-template-columns: 95px 1fr 68px;
            align-items: center;
            gap: 10px;
            font-family: 'Orbitron', sans-serif;
            font-size: 0.82rem;
        }

        .bar-track {
            width: 100%;
            height: 18px;
            background: rgba(255, 255, 255, 0.08);
            border-radius: 999px;
            overflow: hidden;
            border: 1px solid rgba(255, 255, 255, 0.14);
        }

        .bar-fill {
            height: 100%;
            width: 60%;
            border-radius: 999px;
            transition: width 0.35s ease, background 0.35s ease;
        }

        .metrics-summary {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
            gap: 12px;
            margin-top: 16px;
        }

        .metric-box {
            background: rgba(7, 3, 18, 0.85);
            border: 1px solid rgba(56, 189, 248, 0.4);
            border-radius: 12px;
            padding: 12px;
            text-align: center;
        }

        .metric-box .val {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.15rem;
            font-weight: 900;
            color: var(--green-mint);
        }

        .metric-box .lbl {
            font-size: 0.76rem;
            color: var(--text-soft);
        }

        .disclaimer {
            font-size: 0.82rem;
            color: #94a3b8;
            border-top: 1px solid rgba(255, 255, 255, 0.12);
            padding-top: 14px;
        }
    </style>
</head>
<body>
    <div class="container">
        <section class="hero-card">
            <div class="hero-tag">ZAARD INNOVATION · XENOCRYPT · BNB SMART CHAIN</div>
            <h1 class="hero-title">BEBO WHITEPAPER</h1>
            <p class="hero-subtitle">
                <strong>Uno levanta a todos</strong> y <strong>el que se cae, todos lo levantan</strong>:
                arquitectura simbiótica con suministro de <strong>1,000,000 BEBO</strong> integrada con
                <strong>PANGA</strong>, <strong>ZARED</strong>, <strong>ZARD</strong> y <strong>ZYM</strong>.
            </p>
            <div class="token-pills">
                <span class="pill" style="color:#34d399;">BEBO (1,000,000)</span>
                <span class="pill" style="color:#facc15;">PANGA</span>
                <span class="pill" style="color:#f472b6;">ZARED</span>
                <span class="pill" style="color:#38bdf8;">ZARD</span>
                <span class="pill" style="color:#c084fc;">ZYM</span>
            </div>
        </section>

        <section class="section-card">
            <h2>1. Tesis Central del Ecosistema</h2>
            <p>
                <strong>BEBO</strong> representa el motor simbiótico de <strong>ZAARD INNOVATION</strong>. Su diseño parte de una premisa clara:
                cuando un token del ecosistema gana tracción, empuja a los demás; y cuando cualquiera de los tokens sufre una caída o presión negativa,
                la fuerza combinada de los demás activos y módulos del ecosistema lo levanta para restaurar el equilibrio.
            </p>
            <div class="grid-2">
                <div class="mini-card">
                    <strong>⚡ Uno Levanta a Todos</strong>
                    <p style="margin-top:6px;">
                        El impulso positivo de <strong>BEBO</strong> irradia energía hacia <strong>PANGA</strong>, <strong>ZARED</strong>, <strong>ZARD</strong> y <strong>ZYM</strong>,
                        amplificando la sincronía del ecosistema.
                    </p>
                </div>
                <div class="mini-card">
                    <strong>🛡️ El Que Se Cae, Todos Lo Levantan</strong>
                    <p style="margin-top:6px;">
                        Si un token cae por debajo del promedio colectivo, el resto del bloque aporta fuerza compensatoria para levantar su índice de fuerza.
                    </p>
                </div>
            </div>
        </section>

        <section class="section-card">
            <h2>2. Ecuaciones del Modelo Simbiótico</h2>

            <h3>A. Índice de Fuerza de Cada Token ($S_i$)</h3>
            <p>Para cada token $i \in \{\text{BEBO}, \text{PANGA}, \text{ZARED}, \text{ZARD}, \text{ZYM}\}$ en el tiempo $t$:</p>
            <div class="eq-box">
                $$S_i(t) = w_p \tilde{P}_i(t) + w_l \tilde{L}_i(t) + w_v \tilde{V}_i(t) + w_c \tilde{C}_i(t)$$
            </div>

            <h3>B. Impulso "Uno Levanta a Todos" ($\Delta I_{\text{BEBO} \to j}$)</h3>
            <p>Impulso ascendente que <strong>BEBO</strong> transmite hacia cada token $j$ del ecosistema:</p>
            <div class="eq-box">
                $$\Delta I_{\text{BEBO} \to j}(t) = \alpha_{\text{BEBO}} \cdot \max\Big(0,\, r_{\text{BEBO}}(t)\Big) \cdot \beta_j \cdot \left(1 + \gamma \cdot \frac{L_j(t)}{\sum_{k \in \mathcal{E}} L_k(t)}\right)$$
            </div>

            <h3>C. Rescate "El Que Se Cae, Todos Lo Levantan" ($F_{\text{rescate}, m}$)</h3>
            <p>Déficit de caída $\delta_m(t)$ del token $m$ respecto al promedio $\bar{S}_{-m}(t)$ y fuerza de levantamiento de los demás tokens:</p>
            <div class="eq-box">
                $$\delta_m(t) = \max\Big(0,\, \bar{S}_{-m}(t) - S_m(t)\Big), \qquad F_{\text{rescate}, m}(t) = \kappa_{\text{lift}} \cdot \delta_m(t) \cdot \sum_{\substack{i \in \mathcal{E} \\ i \neq m}} \sigma_i \cdot \max\Big(0,\, S_i(t) - S_{\min}\Big)$$
            </div>

            <h3>D. Ecuación Dinámica de Evolución</h3>
            <div class="eq-box">
                $$S_i(t+1) = S_i(t) + \eta_i(t) + \Delta I_{\text{BEBO} \to i}(t) + F_{\text{rescate}, i}(t) - \lambda_{\text{decay}} S_i(t)$$
            </div>
        </section>

        <section class="section-card">
            <h2>3. Simulador Interactivo de Resonancia y Rescate</h2>
            <p>
                Mueve el impulso de <strong>BEBO</strong> para ver cómo levanta a los demás, o selecciona un token en caída para ver cómo los demás lo levantan.
            </p>

            <div class="sim-controls">
                <div class="control-box">
                    <label for="beboBoost">Impulso de BEBO ($r_{\text{BEBO}}$): <span id="beboBoostVal">65%</span></label>
                    <input type="range" id="beboBoost" min="0" max="100" value="65" oninput="updateSim()">
                </div>
                <div class="control-box">
                    <label for="dropToken">Token en caída simulada ($m$):</label>
                    <select id="dropToken" onchange="updateSim()">
                        <option value="PANGA">PANGA</option>
                        <option value="ZARED">ZARED</option>
                        <option value="ZARD">ZARD</option>
                        <option value="ZYM">ZYM</option>
                        <option value="BEBO">BEBO</option>
                        <option value="NONE">Ninguno (Todos en expansión)</option>
                    </select>
                </div>
                <div class="control-box">
                    <label for="dropSeverity">Magnitud de caída inicial: <span id="dropSeverityVal">35%</span></label>
                    <input type="range" id="dropSeverity" min="5" max="75" value="35" oninput="updateSim()">
                </div>
            </div>

            <div class="bars-grid" id="simBars"></div>

            <div class="metrics-summary">
                <div class="metric-box">
                    <div class="val" id="eriMetric">0.00</div>
                    <div class="lbl">ERI · Resonancia del Bloque</div>
                </div>
                <div class="metric-box">
                    <div class="val" id="lriMetric">0.00</div>
                    <div class="lbl">LRI · Fuerza de Rescate</div>
                </div>
                <div class="metric-box">
                    <div class="val" id="sbrMetric">1,000,000</div>
                    <div class="lbl">SBR · Suministro Base BEBO</div>
                </div>
            </div>
        </section>

        <section class="section-card">
            <h2>4. Métricas y Complementos del Ecosistema</h2>
            <div class="grid-2">
                <div class="mini-card">
                    <strong>📊 Métricas Clave</strong>
                    <p style="margin-top:6px;">
                        <strong>ERI:</strong> sincronía entre BEBO, PANGA, ZARED, ZARD y ZYM.<br>
                        <strong>LRI:</strong> intensidad con que los demás levantan al token en caída.<br>
                        <strong>SBR:</strong> equilibrio entre suministro (1,000,000 BEBO), liquidez y actividad.
                    </p>
                </div>
                <div class="mini-card">
                    <strong>🧩 Complementos Operativos</strong>
                    <p style="margin-top:6px;">
                        <strong>ZARD Finance:</strong> creación de tokens y liquidez multi-activo.<br>
                        <strong>TRAKER-ZARD:</strong> monitoreo de métricas en tiempo real.<br>
                        <strong>ZARD Wallet & XENOCRYPT:</strong> gestión y auditoría lógica en BSC.
                    </p>
                </div>
            </div>

            <p class="disclaimer">
                Aviso de riesgo: Los criptoactivos y tokens en redes blockchain presentan volatilidad y riesgo. Este documento describe la arquitectura técnica y conceptual de BEBO dentro de ZAARD INNOVATION y no constituye asesoría financiera.
            </p>
        </section>
    </div>

    <script>
        const TOKENS = [
            { key: 'BEBO',  color: '#34d399', base: 72 },
            { key: 'PANGA', color: '#facc15', base: 64 },
            { key: 'ZARED', color: '#f472b6', base: 62 },
            { key: 'ZARD',  color: '#38bdf8', base: 68 },
            { key: 'ZYM',   color: '#c084fc', base: 60 }
        ];

        function updateSim() {
            const boost = Number(document.getElementById('beboBoost').value);
            const dropKey = document.getElementById('dropToken').value;
            const dropAmt = Number(document.getElementById('dropSeverity').value);

            document.getElementById('beboBoostVal').textContent = boost + '%';
            document.getElementById('dropSeverityVal').textContent = dropAmt + '%';

            const beboLift = boost * 0.24;
            let rawScores = TOKENS.map(t => {
                let val = t.base + (t.key === 'BEBO' ? boost * 0.28 : beboLift);
                if (t.key === dropKey) {
                    val -= dropAmt * 0.85;
                }
                return { ...t, raw: Math.max(12, Math.min(96, val)) };
            });

            let rescueForce = 0;
            if (dropKey !== 'NONE') {
                const target = rawScores.find(x => x.key === dropKey);
                const others = rawScores.filter(x => x.key !== dropKey);
                const avgOthers = others.reduce((acc, x) => acc + x.raw, 0) / others.length;
                const deficit = Math.max(0, avgOthers - target.raw);
                rescueForce = deficit * 0.62;
                target.raw = Math.min(95, target.raw + rescueForce);
            }

            const barsWrap = document.getElementById('simBars');
            barsWrap.innerHTML = '';
            rawScores.forEach(item => {
                const pct = Math.round(item.raw);
                const row = document.createElement('div');
                row.className = 'bar-row';
                row.innerHTML = `
                    <span style="color:${item.color}; font-weight:800;">${item.key}</span>
                    <div class="bar-track">
                        <div class="bar-fill" style="width:${pct}%; background:${item.color}; box-shadow:0 0 12px ${item.color};"></div>
                    </div>
                    <span style="text-align:right; color:#fff;">${pct}%</span>
                `;
                barsWrap.appendChild(row);
            });

            const avgAll = rawScores.reduce((acc, x) => acc + x.raw, 0) / rawScores.length;
            const eri = (avgAll / 100).toFixed(2);
            const lri = (rescueForce / 25).toFixed(2);

            document.getElementById('eriMetric').textContent = eri;
            document.getElementById('lriMetric').textContent = lri;
        }

        updateSim();
    </script>
</body>
</html>
