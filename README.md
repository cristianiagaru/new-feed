# new-feed
<div class="app-container">
    <header>
        <h1>🌾 Calculator Furaje v5.2 (Tabel Bază de Date Complet)</h1>
        <p>Toate valorile nutriționale sunt acum vizibile direct în tabelul de jos</p>
    </header>

    <div class="main-layout">
        <div>
            <div class="card">
                <div class="card-title">🥣 Modul Calculator Rețetă</div>
                
                <div class="form-group">
                    <label>Selectează și adaugă ingredient în rețetă:</label>
                    <div style="display: flex; gap: 10px;">
                        <select id="recipe-ing-select">
                            </select>
                        <button type="button" onclick="adaugaInConfiguratieReteta()" style="margin:0; width: auto;">+ Adaugă</button>
                    </div>
                </div>

                <div id="active-ingredients-list" style="margin-top: 20px; min-height: 50px;">
                    </div>

                <button onclick="calculeazaReteta()" style="background: var(--accent); font-size: 1.1rem; margin-top: 20px;">⚡ Calculează Rețetă</button>

                <div class="price-box">
                    <div style="font-size: 1rem; color: #e65100; font-weight: bold;">💰 Cost Estimativ Furaj:</div>
                    <div style="font-size: 1.8rem; font-weight: bold; color: #e65100;" id="total-pret-final">0.000 lei / kg</div>
                </div>

                <div class="results-box">
                    <div style="font-weight: bold; color: var(--primary-dark);">📊 Analiză Nutrițională Rezultată (per amestec):</div>
                    <div class="results-grid" id="results-output">
                        </div>
                </div>
            </div>

            <div class="card">
                <div class="card-title">💾 Salvare Rețetă Rezultat</div>
                <div class="form-group">
                    <label>Nume Rețetă Nouă:</label>
                    <input type="text" id="new-recipe-name" placeholder="Ex: Rație Pui - 100kg">
                </div>
                <button class="secondary" onclick="salveazaRetetaCurenta()">Salvează Rețeta în Memorie</button>

                <h4 style="margin-top: 20px; margin-bottom: 10px; color: var(--primary-dark);">Rețete Salvate:</h4>
                <div id="saved-recipes-container">
                    </div>
            </div>
        </div>

        <div>
            <div class="card">
                <div class="card-title">➕ Adaugă / Editează în Baza de Date</div>
                <form id="ing-form" onsubmit="salveazaIngredient(event)">
                    <div class="form-group">
                        <label>Nume Ingredient:</label>
                        <input type="text" id="db-nume" required>
                    </div>
                    
                    <div class="form-group">
                        <label>Preț per KG (lei):</label>
                        <input type="number" step="0.001" id="db-pret" value="0" required>
                    </div>

                    <div class="section-subtitle">Valori Generale</div>
                    <div class="grid-inputs">
                        <div class="form-group"><label>Proteină (%)</label><input type="number" step="0.001" id="db-proteina" value="0"></div>
                        <div class="form-group"><label>Grăsimi (%)</label><input type="number" step="0.001" id="db-grasimi" value="0"></div>
                        <div class="form-group"><label>Fibre (%)</label><input type="number" step="0.001" id="db-fibre" value="0"></div>
                    </div>
                    <div class="grid-inputs">
                        <div class="form-group"><label>Calciu (%)</label><input type="number" step="0.001" id="db-calciu" value="0"></div>
                        <div class="form-group"><label>ME (kcal/kg)</label><input type="number" step="1" id="db-me" value="0"></div>
                        <div></div>
                    </div>

                    <div class="section-subtitle">Aminoacizi</div>
                    <div class="grid-inputs">
                        <div class="form-group"><label>Lizină (%)</label><input type="number" step="0.001" id="db-lizina" value="0"></div>
                        <div class="form-group"><label>Metionină (%)</label><input type="number" step="0.001" id="db-metionina" value="0"></div>
                        <div class="form-group"><label>Cistină (%)</label><input type="number" step="0.001" id="db-cisteina" value="0"></div>
                    </div>

                    <div class="section-subtitle">Minerale & DEB (Electroliți)</div>
                    <div class="grid-inputs">
                        <div class="form-group"><label>K (Potasiu %)</label><input type="number" step="0.001" id="db-k" value="0"></div>
                        <div class="form-group"><label>Na (Sodiu %)</label><input type="number" step="0.001" id="db-na" value="0"></div>
                        <div class="form-group"><label>Cl (Clor %)</label><input type="number" step="0.001" id="db-cl" value="0"></div>
                    </div>

                    <button type="submit">Salvează / Actualizează Ingredient</button>
                    <button type="button" class="secondary" onclick="reseteazaLaBazaDeDateInitiala()" style="background: #95a5a6; margin-top: 5px;">🔄 Resetează la lista curată din cod</button>
                </form>
            </div>

            <div class="card">
                <div class="card-title">📂 Lista Elementelor din Baza de Date</div>
                <div style="overflow-x: auto; background: white; border-radius: 8px;">
                    <table class="list-table">
                        <thead>
                            <tr>
                                <th>Ingredient</th>
                                <th>Preț/kg</th>
                                <th>Prot%</th>
                                <th>Grăs%</th>
                                <th>Fibre%</th>
                                <th>Ca%</th>
                                <th>ME(kcal)</th>
                                <th>Liz%</th>
                                <th>Met%</th>
                                <th>Cist%</th>
                                <th>Na%</th>
                                <th>K%</th>
                                <th>Cl%</th>
                                <th style="text-align: center;">X</th>
                            </tr>
                        </thead>
                        <tbody id="ingredients-table-body">
                            </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>
</div>

<style>
    :root {
        --primary: #2e7d32;
        --primary-dark: #1b5e20;
        --accent: #f57c00;
        --bg: #f4f6f7;
        --card-bg: #ffffff;
        --text: #2c3e50;
        --border: #dcdde1;
    }

    body {
        font-family: 'Segoe UI', system-ui, sans-serif;
        background-color: var(--bg);
        color: var(--text);
        margin: 0;
        padding: 20px;
    }

    .app-container {
        max-width: 1450px;
        margin: 0 auto;
    }

    header {
        text-align: center;
        margin-bottom: 30px;
    }

    header h1 {
        color: var(--primary-dark);
        margin-bottom: 5px;
    }

    .main-layout {
        display: grid;
        grid-template-columns: 1fr 1.2fr;
        gap: 25px;
    }

    @media (max-width: 1100px) {
        .main-layout { grid-template-columns: 1fr; }
    }

    .card {
        background: var(--card-bg);
        padding: 20px;
        border-radius: 12px;
        box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        border: 1px solid var(--border);
        margin-bottom: 25px;
    }

    .card-title {
        font-size: 1.25rem;
        font-weight: bold;
        color: var(--primary-dark);
        margin-top: 0;
        margin-bottom: 15px;
        border-bottom: 2px solid var(--bg);
        padding-bottom: 10px;
    }

    .form-group {
        margin-bottom: 12px;
    }

    .form-group label {
        display: block;
        font-weight: 600;
        margin-bottom: 5px;
        font-size: 13px;
        color: #555;
    }

    input, select, button {
        width: 100%;
        padding: 10px;
        border: 1px solid var(--border);
        border-radius: 6px;
        box-sizing: border-box;
        font-size: 15px;
    }

    input:focus, select:focus {
        outline: none;
        border-color: var(--primary);
    }

    .section-subtitle {
        font-size: 12px;
        font-weight: bold;
        color: var(--accent);
        text-transform: uppercase;
        margin-top: 10px;
        margin-bottom: 5px;
        grid-column: span 3;
        border-bottom: 1px dashed var(--border);
    }

    .grid-inputs {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 10px;
        margin-bottom: 5px;
    }

    button {
        background: var(--primary);
        color: white;
        border: none;
        font-weight: bold;
        cursor: pointer;
        transition: background 0.2s;
        margin-top: 10px;
    }

    button:hover { background: var(--primary-dark); }
    button.secondary { background: #7f8c8d; }
    button.secondary:hover { background: #2c3e50; }
    button.danger { background: #e74c3c; width: auto; padding: 4px 8px; font-size: 11px; margin: 0;}
    button.danger:hover { background: #c0392b; }

    .recipe-item {
        display: grid;
        grid-template-columns: 2fr 1.2fr auto;
        gap: 10px;
        align-items: center;
        background: var(--bg);
        padding: 8px 12px;
        border-radius: 6px;
        margin-bottom: 8px;
    }

    .results-box {
        background: #e8f5e9;
        border: 1px solid #c8e6c9;
        border-radius: 8px;
        padding: 15px;
        margin-top: 20px;
    }

    .price-box {
        background: #fff3e0;
        border: 1px solid #ffe0b2;
        border-radius: 8px;
        padding: 15px;
        margin-top: 15px;
        text-align: center;
    }

    .results-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
        gap: 10px;
        margin-top: 10px;
    }

    .result-card {
        background: white;
        padding: 10px;
        border-radius: 6px;
        text-align: center;
        border: 1px solid #c8e6c9;
    }

    .result-val {
        font-weight: bold;
        font-size: 1.15rem;
        color: var(--primary-dark);
        margin-top: 3px;
    }

    .list-table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 5px;
        font-size: 11px;
    }

    .list-table th, .list-table td {
        border-bottom: 1px solid var(--border);
        padding: 10px 6px;
        text-align: left;
        white-space: nowrap;
    }

    .list-table th { color: var(--primary-dark); background: #f1f2f6; font-weight: bold; }
    .list-table tbody tr:hover { background-color: #f8f9fa; }

    .saved-recipe-card {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 10px;
        background: var(--bg);
        border-radius: 6px;
        margin-bottom: 8px;
    }
</style>

<script>
    const dateTaleCuratate = [
        { nume: "Porumb", pret: 1.40, proteina: 8.5, grasimi: 3.5, fibre: 2.5, calciu: 0, me: 3350, lizina: 0.25, metionina: 0.175, cisteina: 0.20, k: 0.33, na: 0, cl: 0 },
        { nume: "Grâu", pret: 1.25, proteina: 12.0, grasimi: 2.5, fibre: 3.0, calciu: 0, me: 3100, lizina: 0.35, metionina: 0.175, cisteina: 0.25, k: 0.40, na: 0, cl: 0 },
        { nume: "Șrot soia", pret: 3.50, proteina: 47.0, grasimi: 1.5, fibre: 6.0, calciu: 0, me: 2500, lizina: 2.70, metionina: 0.60, cisteina: 0.60, k: 1.90, na: 0, cl: 0 },
        { nume: "Șrot floare", pret: 1.60, proteina: 28.0, grasimi: 1.5, fibre: 28.0, calciu: 0, me: 1900, lizina: 1.30, metionina: 0.25, cisteina: 0.50, k: 1.10, na: 0, cl: 0 },
        { nume: "Mazăre", pret: 2.50, proteina: 23.0, grasimi: 1.5, fibre: 6.0, calciu: 0, me: 0, lizina: 7.00, metionina: 0.90, cisteina: 0, k: 1.00, na: 0, cl: 0 },
        { nume: "Drojdie de bere", pret: 9.00, proteina: 40.0, grasimi: 3.2, fibre: 8.0, calciu: 0, me: 0, lizina: 2.20, metionina: 0.35, cisteina: 0.40, k: 1.80, na: 0, cl: 0 },
        { nume: "Sare", pret: 4.00, proteina: 0, grasimi: 0, fibre: 0, calciu: 0, me: 0, lizina: 0, metionina: 0, cisteina: 0, k: 0, na: 39.30, cl: 60.70 },
        { nume: "Bicarbonat", pret: 6.50, proteina: 0, grasimi: 0, fibre: 0, calciu: 0, me: 0, lizina: 0, metionina: 0, cisteina: 0, k: 0, na: 27.40, cl: 0 },
        { nume: "Premix uniteh", pret: 10.00, proteina: 0, grasimi: 0, fibre: 0, calciu: 0, me: 0, lizina: 0, metionina: 0, cisteina: 0, k: 0, na: 0, cl: 0 },
        { nume: "Lizina sintetică", pret: 22.00, proteina: 0, grasimi: 0, fibre: 0, calciu: 0, me: 0, lizina: 100.0, metionina: 0, cisteina: 0, k: 0, na: 0, cl: 0 },
        { nume: "Metionină sintetică", pret: 24.00, proteina: 0, grasimi: 0, fibre: 0, calciu: 0, me: 0, lizina: 0, metionina: 100.0, cisteina: 0, k: 0, na: 0, cl: 0 },
        { nume: "Ulei", pret: 8.00, proteina: 0, grasimi: 100.0, fibre: 0, calciu: 0, me: 9000, lizina: 0, metionina: 0, cisteina: 0, k: 0, na: 0, cl: 0 },
        { nume: "Calciu", pret: 3.00, proteina: 0, grasimi: 0, fibre: 0, calciu: 46.0, me: 0, lizina: 0, metionina: 0, cisteina: 0, k: 0, na: 0, cl: 0 }
    ];

    let dbIngrediente = JSON.parse(localStorage.getItem('furaje_v5_ing')) || dateTaleCuratate;
    let dbRetete = JSON.parse(localStorage.getItem('furaje_v5_retete')) || {};
    let ingredienteSelectateInReteta = [];

    function init() {
        actualizeazaTabelIngrediente();
        actualizeazaSelectReteta();
        afiseazaReteteSalvate();
        reseteazaAfisaj();
    }

    function reseteazaLaBazaDeDateInitiala() {
        if(confirm("Dorești să revii la baza de date curată din cod (toate coloanele vor fi resetate)?")) {
            dbIngrediente = [...dateTaleCuratate];
            localStorage.setItem('furaje_v5_ing', JSON.stringify(dbIngrediente));
            init();
        }
    }

    function salveazaIngredient(e) {
        e.preventDefault();
        const nume = document.getElementById('db-nume').value.trim();
        const nouIng = {
            nume: nume,
            pret: parseFloat(document.getElementById('db-pret').value) || 0,
            proteina: parseFloat(document.getElementById('db-proteina').value) || 0,
            grasimi: parseFloat(document.getElementById('db-grasimi').value) || 0,
            fibre: parseFloat(document.getElementById('db-fibre').value) || 0,
            calciu: parseFloat(document.getElementById('db-calciu').value) || 0,
            me: parseFloat(document.getElementById('db-me').value) || 0,
            lizina: parseFloat(document.getElementById('db-lizina').value) || 0,
            metionina: parseFloat(document.getElementById('db-metionina').value) || 0,
            cisteina: parseFloat(document.getElementById('db-cisteina').value) || 0,
            k: parseFloat(document.getElementById('db-k').value) || 0,
            na: parseFloat(document.getElementById('db-na').value) || 0,
            cl: parseFloat(document.getElementById('db-cl').value) || 0
        };

        const indexExistent = dbIngrediente.findIndex(i => i.nume.toLowerCase() === nume.toLowerCase());
        if(indexExistent > -1) dbIngrediente[indexExistent] = nouIng;
        else dbIngrediente.push(nouIng);

        localStorage.setItem('furaje_v5_ing', JSON.stringify(dbIngrediente));
        document.getElementById('ing-form').reset();
        actualizeazaTabelIngrediente();
        actualizeazaSelectReteta();
    }

    function stergeIngredient(nume) {
        dbIngrediente = dbIngrediente.filter(i => i.nume !== nume);
        localStorage.setItem('furaje_v5_ing', JSON.stringify(dbIngrediente));
        actualizeazaTabelIngrediente();
        actualizeazaSelectReteta();
    }

    function actualizeazaTabelIngrediente() {
        const tbody = document.getElementById('ingredients-table-body');
        tbody.innerHTML = '';
        dbIngrediente.forEach(ing => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><strong>${ing.nume}</strong></td>
                <td>${ing.pret.toFixed(2)}</td>
                <td>${ing.proteina}%</td>
                <td>${ing.grasimi}%</td>
                <td>${ing.fibre}%</td>
                <td>${ing.calciu}%</td>
                <td>${ing.me}</td>
                <td>${ing.lizina}%</td>
                <td>${ing.metionina}%</td>
                <td>${ing.cisteina}%</td>
                <td>${ing.na}%</td>
                <td>${ing.k}%</td>
                <td>${ing.cl}%</td>
                <td style="text-align:center;"><button class="danger" onclick="stergeIngredient('${ing.nume}')">X</button></td>
            `;
            tbody.appendChild(tr);
        });
    }

    function actualizeazaSelectReteta() {
        const select = document.getElementById('recipe-ing-select');
        select.innerHTML = '';
        dbIngrediente.forEach(ing => {
            const opt = document.createElement('option');
            opt.value = ing.nume;
            opt.innerText = `${ing.nume} (${ing.pret.toFixed(2)} lei/kg)`;
            select.appendChild(opt);
        });
    }

    function adaugaInConfiguratieReteta(numePresetat = null, cantitatePresetata = '') {
        const numeSelectat = numePresetat || document.getElementById('recipe-ing-select').value;
        if (!numeSelectat) return;
        if (ingredienteSelectateInReteta.includes(numeSelectat) && !numePresetat) return;
        
        if (!ingredienteSelectateInReteta.includes(numeSelectat)) ingredienteSelectateInReteta.push(numeSelectat);

        const container = document.getElementById('active-ingredients-list');
        const div = document.createElement('div');
        div.className = 'recipe-item';
        div.id = `row-rec-${numeSelectat.replace(/\s+/g, '')}`;
        div.innerHTML = `
            <div><strong>${numeSelectat}</strong></div>
            <div><input type="number" step="0.001" class="recipe-kg-input" data-nume="${numeSelectat}" value="${cantitatePresetata}" placeholder="Masa (kg)"></div>
            <div><button class="danger" onclick="eliminaDinConfiguratie('${numeSelectat}')">X</button></div>
        `;
        container.appendChild(div);
    }

    function eliminaDinConfiguratie(nume) {
        ingredienteSelectateInReteta = ingredienteSelectateInReteta.filter(n => n !== nume);
        const element = document.getElementById(`row-rec-${nume.replace(/\s+/g, '')}`);
        if(element) element.remove();
    }

    function calculeazaReteta() {
        const inputs = document.querySelectorAll('.recipe-kg-input');
        let totalKilograme = 0;
        let costTotalBani = 0;
        
        let t = { proteina: 0, grasimi: 0, fibre: 0, calciu: 0, me: 0, lizina: 0, metionina: 0, cisteina: 0, k: 0, na: 0, cl: 0 };

        inputs.forEach(input => {
            totalKilograme += parseFloat(input.value) || 0;
        });

        if(totalKilograme <= 0) {
            alert("Te rog adaugă ingrediente și specifică kilogramele utilizate!");
            return;
        }

        inputs.forEach(input => {
            const kg = parseFloat(input.value) || 0;
            if (kg <= 0) return;
            
            const nume = input.getAttribute('data-nume');
            const d = dbIngrediente.find(i => i.nume === nume);
            
            if(d) {
                const pondere = (kg / totalKilograme) * 100;
                costTotalBani += kg * d.pret;

                t.proteina += (pondere * d.proteina) / 100;
                t.grasimi += (pondere * d.grasimi) / 100;
                t.fibre += (pondere * d.fibre) / 100;
                t.calciu += (pondere * d.calciu) / 100;
                t.me += (pondere * d.me) / 100;
                t.lizina += (pondere * d.lizina) / 100;
                t.metionina += (pondere * d.metionina) / 100;
                t.cisteina += (pondere * d.cisteina) / 100;
                t.k += (pondere * d.k) / 100;
                t.na += (pondere * d.na) / 100;
                t.cl += (pondere * d.cl) / 100;
            }
        });

        const pretPerKgFurat = costTotalBani / totalKilograme;

        // CALCUL DEB (Balanța Electrolitică Dietetică) mEq/kg furaj
        let debNa = (t.na * 10) / 0.023;
        let debK = (t.k * 10) / 0.0391;
        let debCl = (t.cl * 10) / 0.0355;
        let DEB = debNa + debK - debCl;

        document.getElementById('total-pret-final').innerText = pretPerKgFurat.toFixed(3) + " lei / kg";

        const outContainer = document.getElementById('results-output');
        outContainer.innerHTML = `
            <div class="result-card" style="background:#fff7ed; border-color:#ffedd5;"><div>Masa Totală</div><div class="result-val" style="color:#c2410c;">${totalKilograme.toFixed(2)} kg</div></div>
            <div class="result-card" style="background:#e0f2f1; border-color:#b2dfdb; grid-column: span 2;"><div>DEB (Balanță Electrolitică)</div><div class="result-val" style="color:#004d40; font-size:1.35rem;">${Math.round(DEB)} mEq / kg</div></div>
            <div class="result-card"><div>Proteină</div><div class="result-val">${t.proteina.toFixed(2)}%</div></div>
            <div class="result-card"><div>ME Energie</div><div class="result-val">${Math.round(t.me)} kcal</div></div>
            <div class="result-card"><div>Calciu (Ca)</div><div class="result-val">${t.calciu.toFixed(3)}%</div></div>
            <div class="result-card"><div>Grăsimi</div><div class="result-val">${t.grasimi.toFixed(2)}%</div></div>
            <div class="result-card"><div>Fibre</div><div class="result-val">${t.fibre.toFixed(2)}%</div></div>
            <div class="result-card"><div>Lizină</div><div class="result-val">${t.lizina.toFixed(3)}%</div></div>
            <div class="result-card"><div>Metionină</div><div class="result-val">${t.metionina.toFixed(3)}%</div></div>
            <div class="result-card"><div>Cistină</div><div class="result-val">${t.cisteina.toFixed(3)}%</div></div>
            <div class="result-card" style="background:#f0f4f8;"><div>Sodiu (Na)</div><div class="result-val">${t.na.toFixed(3)}%</div></div>
            <div class="result-card" style="background:#f0f4f8;"><div>Potasiu (K)</div><div class="result-val">${t.k.toFixed(3)}%</div></div>
            <div class="result-card" style="background:#f0f4f8;"><div>Clor (Cl)</div><div class="result-val">${t.cl.toFixed(3)}%</div></div>
        `;
    }

    function reseteazaAfisaj() {
        document.getElementById('results-output').innerHTML = '<div style="color:#666; padding: 10px;">Adaugă cantitățile dorite în kilograme pentru rețetă și pornește calculul.</div>';
    }

    function salveazaRetetaCurenta() {
        const numeReteta = document.getElementById('new-recipe-name').value.trim();
        if(!numeReteta) { alert('Introdu un nume pentru rețetă!'); return; }
        const inputs = document.querySelectorAll('.recipe-kg-input');
        let structuraReteta = {};
        inputs.forEach(input => {
            const val = parseFloat(input.value) || 0;
            if(val > 0) structuraReteta[input.getAttribute('data-nume')] = val;
        });
        if(Object.keys(structuraReteta).length === 0) { alert('Rețeta este goală!'); return; }
        dbRetete[numeReteta] = structuraReteta;
        localStorage.setItem('furaje_v5_retete', JSON.stringify(dbRetete));
        document.getElementById('new-recipe-name').value = '';
        afiseazaReteteSalvate();
    }

    function incarcaReteta(nume) {
        document.getElementById('active-ingredients-list').innerHTML = '';
        ingredienteSelectateInReteta = [];
        const structura = dbRetete[nume];
        for(let ingNume in structura) {
            adaugaInConfiguratieReteta(ingNume, structura[ingNume]);
        }
        calculeazaReteta();
    }

    function stergeReteta(nume) {
        delete dbRetete[nume];
        localStorage.setItem('furaje_v5_retete', JSON.stringify(dbRetete));
        afiseazaReteteSalvate();
    }

    function afiseazaReteteSalvate() {
        const container = document.getElementById('saved-recipes-container');
        container.innerHTML = '';
        for(let numeReteta in dbRetete) {
            const div = document.createElement('div');
            div.className = 'saved-recipe-card';
            div.innerHTML = `
                <span style="font-weight:600; cursor:pointer; color:var(--primary-dark);" onclick="incarcaReteta('${numeReteta}')">📂 ${numeReteta}</span>
                <button class="danger" onclick="stergeReteta('${numeReteta}')">Șterge</button>
            `;
            container.appendChild(div);
        }
    }

    window.onload = init;
</script>
