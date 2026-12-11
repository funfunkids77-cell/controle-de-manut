<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Controle de Manutenção — VW Polo 1.0 MPI (2020)</title>
  <style>
    :root {
      --bg: #0f172a;
      --surface: #1e293b;
      --surface-2: #273549;
      --border: #334155;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --primary: #3b82f6;
      --primary-hover: #2563eb;
      --ok: #10b981;
      --warn: #f59e0b;
      --danger: #ef4444;
      --radius: 12px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 16px;
      max-width: 1100px;
      margin: 0 auto;
    }

    header {
      background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      margin-bottom: 20px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .car-title h1 {
      font-size: 1.35rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .badge {
      background: var(--primary);
      color: white;
      font-size: 0.75rem;
      padding: 2px 8px;
      border-radius: 999px;
      font-weight: 600;
    }

    .car-subtitle {
      color: var(--muted);
      font-size: 0.88rem;
      margin-top: 4px;
    }

    .km-box {
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--bg);
      padding: 10px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
    }

    .km-box label {
      font-size: 0.8rem;
      color: var(--muted);
      display: block;
    }

    .km-box input {
      width: 120px;
      background: transparent;
      border: none;
      color: var(--text);
      font-size: 1.2rem;
      font-weight: 700;
      outline: none;
    }

    button {
      background: var(--primary);
      color: white;
      border: none;
      padding: 9px 14px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.88rem;
      cursor: pointer;
      transition: background 0.15s;
    }

    button:hover {
      background: var(--primary-hover);
    }

    button.secondary {
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--text);
    }

    button.secondary:hover {
      background: #334155;
    }

    button.danger {
      background: transparent;
      color: var(--danger);
      border: 1px solid rgba(239, 68, 68, 0.35);
      padding: 5px 9px;
      font-size: 0.78rem;
    }

    button.danger:hover {
      background: rgba(239, 68, 68, 0.15);
    }

    .tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 20px;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .tab-btn {
      background: var(--surface);
      color: var(--muted);
      border: 1px solid var(--border);
      white-space: nowrap;
    }

    .tab-btn.active {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
    }

    .tab-content {
      display: none;
    }

    .tab-content.active {
      display: block;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin-bottom: 20px;
    }

    .stat-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
    }

    .stat-card span {
      font-size: 0.8rem;
      color: var(--muted);
    }

    .stat-card strong {
      display: block;
      font-size: 1.4rem;
      margin-top: 4px;
    }

    .section-title {
      font-size: 1.05rem;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    .alerts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 14px;
      margin-bottom: 24px;
    }

    .alert-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .alert-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
    }

    .alert-header h3 {
      font-size: 0.98rem;
    }

    .status-pill {
      font-size: 0.72rem;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 999px;
      text-transform: uppercase;
    }

    .status-ok { background: rgba(16, 185, 129, 0.18); color: var(--ok); }
    .status-warn { background: rgba(245, 158, 11, 0.18); color: var(--warn); }
    .status-danger { background: rgba(239, 68, 68, 0.18); color: var(--danger); }

    .progress-bar {
      width: 100%;
      height: 8px;
      background: var(--bg);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.3s ease;
    }

    .alert-meta {
      font-size: 0.82rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
    }

    .card-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      margin-bottom: 20px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
      margin-bottom: 14px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .form-group.full {
      grid-column: 1 / -1;
    }

    .form-group label {
      font-size: 0.82rem;
      color: var(--muted);
    }

    input, select, textarea {
      background: var(--bg);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 9px 11px;
      border-radius: 8px;
      font-size: 0.9rem;
      outline: none;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--primary);
    }

    .filters-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 14px;
    }

    .table-wrap {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
    }

    th, td {
      text-align: left;
      padding: 11px 10px;
      border-bottom: 1px solid var(--border);
    }

    th {
      color: var(--muted);
      font-weight: 600;
      font-size: 0.78rem;
      text-transform: uppercase;
    }

    tr:hover td {
      background: rgba(255, 255, 255, 0.02);
    }

    .specs-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 14px;
    }

    .spec-item {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px;
    }

    .spec-item h4 {
      color: var(--primary);
      font-size: 0.9rem;
      margin-bottom: 6px;
    }

    .spec-item p, .spec-item li {
      font-size: 0.85rem;
      color: #cbd5e1;
    }

    .spec-item ul {
      padding-left: 16px;
    }

    .backup-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    @media (max-width: 600px) {
      header {
        flex-direction: column;
        align-items: stretch;
      }
      .km-box {
        justify-content: space-between;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="car-title">
      <h1>VW Polo 2020 <span class="badge">1.0 MPI Aspirado (EA211)</span></h1>
      <p class="car-subtitle">Câmbio Manual 5M • Controle Preventivo & Histórico de Manutenção</p>
    </div>

    <div class="km-box">
      <div>
        <label for="currentKmInput">Odômetro Atual (km)</label>
        <input type="number" id="currentKmInput" min="0" step="1" />
      </div>
      <button onclick="updateCurrentKm()">Atualizar km</button>
    </div>
  </header>

  <nav class="tabs">
    <button class="tab-btn active" onclick="switchTab('painel', this)">Painel & Alertas</button>
    <button class="tab-btn" onclick="switchTab('novo', this)">+ Registrar Manutenção</button>
    <button class="tab-btn" onclick="switchTab('historico', this)">Histórico Completo</button>
    <button class="tab-btn" onclick="switchTab('specs', this)">Cola Técnica (Polo 1.0)</button>
    <button class="tab-btn" onclick="switchTab('backup', this)">Backup / Dados</button>
  </nav>

  <!-- ABA 1: PAINEL E ALERTAS -->
  <section id="tab-painel" class="tab-content active">
    <div class="stats-grid">
      <div class="stat-card">
        <span>Total Investido (Geral)</span>
        <strong id="statTotalGasto">R$ 0,00</strong>
      </div>
      <div class="stat-card">
        <span>Gasto nos Últimos 12 Meses</span>
        <strong id="statGastoAno">R$ 0,00</strong>
      </div>
      <div class="stat-card">
        <span>Serviços Registrados</span>
        <strong id="statTotalServicos">0</strong>
      </div>
      <div class="stat-card">
        <span>Itens em Atenção / Vencidos</span>
        <strong id="statAlertas">0</strong>
      </div>
    </div>

    <div class="section-title">
      <h2>Semáforo de Manutenção Preventiva</h2>
      <span style="font-size: 0.8rem; color: var(--muted);">Calculado automaticamente a partir do último registro de cada item</span>
    </div>

    <div class="alerts-grid" id="alertsContainer"></div>
  </section>

  <!-- ABA 2: REGISTRAR MANUTENÇÃO -->
  <section id="tab-novo" class="tab-content">
    <div class="card-box">
      <h2 class="section-title">Novo Registro de Manutenção</h2>
      <form id="maintenanceForm" onsubmit="addMaintenance(event)">
        <div class="form-grid">
          <div class="form-group">
            <label for="fPlanItem">Vincular ao Plano Preventivo (Opcional)</label>
            <select id="fPlanItem" onchange="autoFillFromPlan()">
              <option value="">-- Serviço Avulso / Corretivo --</option>
            </select>
          </div>

          <div class="form-group">
            <label for="fData">Data do Serviço *</label>
            <input type="date" id="fData" required />
          </div>

          <div class="form-group">
            <label for="fKm">Quilometragem no Serviço (km) *</label>
            <input type="number" id="fKm" min="0" required />
          </div>

          <div class="form-group">
            <label for="fCategoria">Categoria *</label>
            <select id="fCategoria" required>
              <option value="Preventiva">Preventiva</option>
              <option value="Corretiva">Corretiva</option>
              <option value="Pneus e Suspensão">Pneus e Suspensão</option>
              <option value="Freios">Freios</option>
              <option value="Elétrica / Bateria">Elétrica / Bateria</option>
              <option value="Documentação / Seguro">Documentação / Seguro</option>
            </select>
          </div>

          <div class="form-group">
            <label for="fItem">Título / Serviço Executado *</label>
            <input type="text" id="fItem" placeholder="Ex: Troca de óleo e filtro" required />
          </div>

          <div class="form-group">
            <label for="fValor">Valor Total (R$) *</label>
            <input type="number" id="fValor" min="0" step="0.01" placeholder="0.00" required />
          </div>

          <div class="form-group">
            <label for="fLocal">Oficina / Loja / Responsável</label>
            <input type="text" id="fLocal" placeholder="Ex: Autopeças / Feito em casa" />
          </div>

          <div class="form-group">
            <label for="fProxKm">Próxima Troca por KM (Opcional)</label>
            <input type="number" id="fProxKm" min="0" placeholder="Ex: 75000" />
          </div>

          <div class="form-group full">
            <label for="fDetalhes">Peças, Marcas e Observações Técnicas</label>
            <textarea id="fDetalhes" rows="2" placeholder="Ex: 4L Óleo 5W40 VW 502 00 + Filtro Mann W712/95 + Anel do bujão"></textarea>
          </div>
        </div>

        <button type="submit">Salvar Registro</button>
      </form>
    </div>
  </section>

  <!-- ABA 3: HISTÓRICO COMPLETO -->
  <section id="tab-historico" class="tab-content">
    <div class="card-box">
      <div class="section-title">
        <h2>Histórico de Serviços</h2>
      </div>

      <div class="filters-bar">
        <input type="text" id="searchInput" placeholder="Buscar peça, serviço ou oficina..." oninput="renderHistory()" style="flex: 1; min-width: 200px;" />
        <select id="filterCat" onchange="renderHistory()">
          <option value="TODAS">Todas as Categorias</option>
          <option value="Preventiva">Preventiva</option>
          <option value="Corretiva">Corretiva</option>
          <option value="Pneus e Suspensão">Pneus e Suspensão</option>
          <option value="Freios">Freios</option>
          <option value="Elétrica / Bateria">Elétrica / Bateria</option>
          <option value="Documentação / Seguro">Documentação / Seguro</option>
        </select>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Data</th>
              <th>KM</th>
              <th>Categoria</th>
              <th>Serviço & Detalhes</th>
              <th>Local</th>
              <th>Valor</th>
              <th>Ação</th>
            </tr>
          </thead>
          <tbody id="historyBody"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- ABA 4: COLA TÉCNICA POLO 1.0 MPI -->
  <section id="tab-specs" class="tab-content">
    <div class="card-box">
      <h2 class="section-title">Referência Rápida — VW Polo 1.0 MPI 2020 (Motor EA211 3 Cilindros)</h2>
      <p style="font-size: 0.85rem; color: var(--muted); margin-bottom: 16px;">
        Especificações de referência para compra de peças e conferência na oficina (sempre valide o número de chassi na autopeça).
      </p>

      <div class="specs-grid">
        <div class="spec-item">
          <h4>Óleo do Motor</h4>
          <ul>
            <li><strong>Norma VW:</strong> VW 502 00 (ou VW 508 88 conforme etiqueta do cofre)</li>
            <li><strong>Viscosidade comum:</strong> 5W-40 Sintético (ex: Maxi Performance / Castrol / Shell)</li>
            <li><strong>Capacidade:</strong> ~3,4 litros (com troca do filtro)</li>
            <li><strong>Intervalo:</strong> 10.000 km ou 12 meses (5.000 km / 6 meses em uso severo)</li>
          </ul>
        </div>

        <div class="spec-item">
          <h4>Filtros (Códigos de Referência)</h4>
          <ul>
            <li><strong>Filtro de Óleo:</strong> Mann W712/95 ou Tecfil PSL55</li>
            <li><strong>Filtro de Ar do Motor:</strong> Mann C27009 ou Tecfil ARL6079</li>
            <li><strong>Filtro de Combustível:</strong> Mann WK58/3 ou Tecfil GI50/7</li>
            <li><strong>Filtro de Cabine (Ar-cond.):</strong> Mann CU26010 ou Tecfil ACP304</li>
          </ul>
        </div>

        <div class="spec-item">
          <h4>Ignição e Arrefecimento</h4>
          <ul>
            <li><strong>Velas de Ignição:</strong> 3 unidades — NGK ZKER6A-10EG (troca ~40.000 a 60.000 km)</li>
            <li><strong>Aditivo Radiador:</strong> Norma VW TL 774-J (G13) ou G12evo diluído 50/50 com água desmineralizada</li>
            <li><strong>Fluido de Freio:</strong> DOT 4 LV (Baixa Viscosidade) — trocar a cada 2 anos</li>
          </ul>
        </div>

        <div class="spec-item">
          <h4>Correia Dentada e Acessórios</h4>
          <ul>
            <li><strong>Motor EA211 1.0 12V:</strong> Usa correia dentada banhada a seco (não é corrente)</li>
            <li><strong>Inspeção / Troca:</strong> Verificar a partir de 60.000 km; troca preventiva recomendada entre 80.000 e 100.000 km ou 4–5 anos</li>
            <li><strong>Correia Poly-V (alternador):</strong> Inspecionar a cada revisão</li>
          </ul>
        </div>

        <div class="spec-item">
          <h4>Pneus, Rodas e Bateria</h4>
          <ul>
            <li><strong>Medida Original:</strong> 185/65 R15 (aro 15)</li>
            <li><strong>Calibragem (referência):</strong> 30–32 psi (vazio) / 33–36 psi (carregado) — conferir etiqueta na portinhola do tanque</li>
            <li><strong>Torque das Rodas:</strong> 120 Nm (parafusos M14x1,5)</li>
            <li><strong>Bateria:</strong> 12V 50Ah ou 60Ah (Caixa baixa, polo positivo direito)</li>
          </ul>
        </div>

        <div class="spec-item">
          <h4>Lâmpadas e Palhetas</h4>
          <ul>
            <li><strong>Farol Baixo / Alto:</strong> H7 (baixo) e H1 (alto) — ou H4 dependendo do conjunto óptico</li>
            <li><strong>Farol de Neblina:</strong> H8 / H11</li>
            <li><strong>Palhetas Dianteiras:</strong> 26" (motorista) e 18" (passageiro) — encaixe específico</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ABA 5: BACKUP E DADOS -->
  <section id="tab-backup" class="tab-content">
    <div class="card-box">
      <h2 class="section-title">Gerenciamento de Dados Local</h2>
      <p style="font-size: 0.88rem; color: var(--muted); margin-bottom: 16px;">
        Os registros ficam salvos no navegador deste dispositivo (LocalStorage). Exporte um arquivo JSON periodicamente para guardar no Google Drive ou transferir entre o celular e o computador.
      </p>

      <div class="backup-actions">
        <button onclick="exportData()">Exportar Backup (.JSON)</button>
        <button class="secondary" onclick="document.getElementById('importFile').click()">Importar Backup (.JSON)</button>
        <input type="file" id="importFile" accept=".json" style="display:none" onchange="importData(event)" />
        <button class="danger" onclick="resetDemoData()">Restaurar Exemplo Inicial</button>
      </div>
    </div>
  </section>

  <script>
    const STORAGE_KEY = 'polo_2020_mpi_maintenance_v1';

    const PREVENTIVE_PLAN = [
      { id: 'oleo', name: 'Óleo do Motor e Filtro', intervalKm: 10000, intervalMonths: 12, category: 'Preventiva' },
      { id: 'filtro_ar', name: 'Filtro de Ar do Motor', intervalKm: 15000, intervalMonths: 12, category: 'Preventiva' },
      { id: 'filtro_comb', name: 'Filtro de Combustível', intervalKm: 10000, intervalMonths: 12, category: 'Preventiva' },
      { id: 'filtro_cabine', name: 'Filtro de Cabine (Ar-Cond.)', intervalKm: 15000, intervalMonths: 12, category: 'Preventiva' },
      { id: 'alinhamento', name: 'Alinhamento, Balanceamento e Rodízio', intervalKm: 10000, intervalMonths: 6, category: 'Pneus e Suspensão' },
      { id: 'fluido_freio', name: 'Fluido de Freio (DOT 4 LV)', intervalKm: 30000, intervalMonths: 24, category: 'Freios' },
      { id: 'velas', name: 'Velas de Ignição (3 un.)', intervalKm: 40000, intervalMonths: 36, category: 'Preventiva' },
      { id: 'correia', name: 'Kit Correia Dentada + Tensor', intervalKm: 80000, intervalMonths: 48, category: 'Preventiva' },
      { id: 'arrefecimento', name: 'Limpeza Sistema Arrefecimento (G13)', intervalKm: 60000, intervalMonths: 36, category: 'Preventiva' }
    ];

    const DEFAULT_STATE = {
      currentKm: 64200,
      records: [
        {
          id: 1730000001,
          planId: 'oleo',
          data: '2026-08-15',
          km: 60000,
          categoria: 'Preventiva',
          item: 'Óleo do Motor e Filtro',
          detalhes: '4L Óleo 5W40 Sintético VW 502 00 + Filtro Mann W712/95',
          local: 'Oficina de Confiança',
          valor: 295.00,
          proximaKm: 70000
        },
        {
          id: 1730000002,
          planId: 'filtro_comb',
          data: '2026-08-15',
          km: 60000,
          categoria: 'Preventiva',
          item: 'Filtro de Combustível',
          detalhes: 'Filtro Mann WK58/3',
          local: 'Oficina de Confiança',
          valor: 45.00,
          proximaKm: 70000
        },
        {
          id: 1730000003,
          planId: 'alinhamento',
          data: '2026-10-05',
          km: 62500,
          categoria: 'Pneus e Suspensão',
          item: 'Alinhamento, Balanceamento e Rodízio',
          detalhes: 'Geometria dianteira + balanceamento das 4 rodas',
          local: 'Auto Center',
          valor: 140.00,
          proximaKm: 72500
        }
      ]
    };

    let appState = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(DEFAULT_STATE);
        return JSON.parse(raw);
      } catch (e) {
        return structuredClone(DEFAULT_STATE);
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      renderAll();
    }

    function formatBRL(val) {
      return Number(val || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    }

    function formatKm(val) {
      return Number(val || 0).toLocaleString('pt-BR') + ' km';
    }

    function formatDateBR(isoDate) {
      if (!isoDate) return '-';
      const [y, m, d] = isoDate.split('-');
      return `${d}/${m}/${y}`;
    }

    function switchTab(tabName, btn) {
      document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
      document.getElementById(`tab-${tabName}`).classList.add('active');
      if (btn) btn.classList.add('active');
    }

    function updateCurrentKm() {
      const val = parseInt(document.getElementById('currentKmInput').value, 10);
      if (isNaN(val) || val < 0) {
        alert('Informe uma quilometragem válida.');
        return;
      }
      appState.currentKm = val;
      saveState();
    }

    function populatePlanSelect() {
      const sel = document.getElementById('fPlanItem');
      sel.innerHTML = '<option value="">-- Serviço Avulso / Corretivo --</option>';
      PREVENTIVE_PLAN.forEach(p => {
        const opt = document.createElement('option');
        opt.value = p.id;
        opt.textContent = `${p.name} (a cada ${p.intervalKm.toLocaleString('pt-BR')} km)`;
        sel.appendChild(opt);
      });
    }

    function autoFillFromPlan() {
      const planId = document.getElementById('fPlanItem').value;
      const plan = PREVENTIVE_PLAN.find(p => p.id === planId);
      const kmInput = parseInt(document.getElementById('fKm').value, 10) || appState.currentKm;
      if (plan) {
        document.getElementById('fItem').value = plan.name;
        document.getElementById('fCategoria').value = plan.category;
        document.getElementById('fProxKm').value = kmInput + plan.intervalKm;
      }
    }

    function addMaintenance(e) {
      e.preventDefault();
      const planId = document.getElementById('fPlanItem').value || null;
      const data = document.getElementById('fData').value;
      const km = parseInt(document.getElementById('fKm').value, 10);
      const categoria = document.getElementById('fCategoria').value;
      const item = document.getElementById('fItem').value.trim();
      const valor = parseFloat(document.getElementById('fValor').value) || 0;
      const local = document.getElementById('fLocal').value.trim();
      const proxKmRaw = document.getElementById('fProxKm').value;
      const proximaKm = proxKmRaw ? parseInt(proxKmRaw, 10) : null;
      const detalhes = document.getElementById('fDetalhes').value.trim();

      appState.records.push({
        id: Date.now(),
        planId,
        data,
        km,
        categoria,
        item,
        valor,
        local,
        proximaKm,
        detalhes
      });

      if (km > appState.currentKm) {
        appState.currentKm = km;
      }

      document.getElementById('maintenanceForm').reset();
      setDefaultFormValues();
      saveState();

      const firstTab = document.querySelector('.tab-btn');
      switchTab('painel', firstTab);
    }

    function deleteRecord(id) {
      if (!confirm('Excluir este registro do histórico?')) return;
      appState.records = appState.records.filter(r => r.id !== id);
      saveState();
    }

    function renderStats() {
      const total = appState.records.reduce((acc, r) => acc + (Number(r.valor) || 0), 0);
      const oneYearAgo = new Date();
      oneYearAgo.setFullYear(oneYearAgo.getFullYear() - 1);

      const lastYear = appState.records
        .filter(r => new Date(r.data + 'T00:00:00') >= oneYearAgo)
        .reduce((acc, r) => acc + (Number(r.valor) || 0), 0);

      document.getElementById('statTotalGasto').textContent = formatBRL(total);
      document.getElementById('statGastoAno').textContent = formatBRL(lastYear);
      document.getElementById('statTotalServicos').textContent = appState.records.length;
    }

    function renderAlerts() {
      const container = document.getElementById('alertsContainer');
      container.innerHTML = '';
      let attentionCount = 0;

      PREVENTIVE_PLAN.forEach(plan => {
        const matching = appState.records
          .filter(r => r.planId === plan.id)
          .sort((a, b) => b.km - a.km || b.data.localeCompare(a.data));

        const last = matching[0];
        const card = document.createElement('div');
        card.className = 'alert-card';

        if (!last) {
          attentionCount++;
          card.innerHTML = `
            <div class="alert-header">
              <h3>${plan.name}</h3>
              <span class="status-pill status-warn">Sem registro</span>
            </div>
            <div class="progress-bar"><div class="progress-fill" style="width: 100%; background: var(--warn);"></div></div>
            <div class="alert-meta">
              <span>Intervalo: ${formatKm(plan.intervalKm)} / ${plan.intervalMonths}m</span>
              <span>Cadastre a última troca</span>
            </div>
          `;
          container.appendChild(card);
          return;
        }

        const targetKm = last.proximaKm || (last.km + plan.intervalKm);
        const kmUsed = Math.max(0, appState.currentKm - last.km);
        const kmSpan = Math.max(1, targetKm - last.km);
        const kmRemaining = targetKm - appState.currentKm;
        const pct = Math.min(100, Math.round((kmUsed / kmSpan) * 100));

        let statusClass = 'status-ok';
        let statusText = 'Em dia';
        let barColor = 'var(--ok)';

        if (kmRemaining <= 0) {
          statusClass = 'status-danger';
          statusText = `Vencido (${Math.abs(kmRemaining).toLocaleString('pt-BR')} km)`;
          barColor = 'var(--danger)';
          attentionCount++;
        } else if (kmRemaining <= 1500 || pct >= 85) {
          statusClass = 'status-warn';
          statusText = `Faltam ${kmRemaining.toLocaleString('pt-BR')} km`;
          barColor = 'var(--warn)';
          attentionCount++;
        } else {
          statusText = `Faltam ${kmRemaining.toLocaleString('pt-BR')} km`;
        }

        card.innerHTML = `
          <div class="alert-header">
            <h3>${plan.name}</h3>
            <span class="status-pill ${statusClass}">${statusText}</span>
          </div>
          <div class="progress-bar">
            <div class="progress-fill" style="width: ${pct}%; background: ${barColor};"></div>
          </div>
          <div class="alert-meta">
            <span>Última: ${formatKm(last.km)} (${formatDateBR(last.data)})</span>
            <span>Próx: ${formatKm(targetKm)}</span>
          </div>
        `;
        container.appendChild(card);
      });

      document.getElementById('statAlertas').textContent = attentionCount;
    }

    function renderHistory() {
      const tbody = document.getElementById('historyBody');
      const query = document.getElementById('searchInput').value.toLowerCase();
      const cat = document.getElementById('filterCat').value;

      const filtered = [...appState.records]
        .sort((a, b) => b.data.localeCompare(a.data) || b.km - a.km)
        .filter(r => {
          const matchCat = cat === 'TODAS' || r.categoria === cat;
          const matchText =
            r.item.toLowerCase().includes(query) ||
            (r.detalhes || '').toLowerCase().includes(query) ||
            (r.local || '').toLowerCase().includes(query);
          return matchCat && matchText;
        });

      if (filtered.length === 0) {
        tbody.innerHTML = '<tr><td colspan="7" style="text-align:center; color: var(--muted); padding: 24px;">Nenhum registro encontrado.</td></tr>';
        return;
      }

      tbody.innerHTML = filtered.map(r => `
        <tr>
          <td>${formatDateBR(r.data)}</td>
          <td><strong>${formatKm(r.km)}</strong></td>
          <td><span class="badge" style="background: var(--surface-2);">${r.categoria}</span></td>
          <td>
            <strong>${r.item}</strong>
            ${r.detalhes ? `<div style="font-size:0.8rem; color: var(--muted); margin-top:2px;">${r.detalhes}</div>` : ''}
          </td>
          <td>${r.local || '-'}</td>
          <td><strong>${formatBRL(r.valor)}</strong></td>
          <td><button class="danger" onclick="deleteRecord(${r.id})">Excluir</button></td>
        </tr>
      `).join('');
    }

    function exportData() {
      const blob = new Blob([JSON.stringify(appState, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      const today = new Date().toISOString().slice(0, 10);
      a.href = url;
      a.download = `manutencao-polo-2020-${today}.json`;
      a.click();
      URL.revokeObjectURL(url);
    }

    function importData(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        try {
          const parsed = JSON.parse(e.target.result);
          if (typeof parsed.currentKm === 'number' && Array.isArray(parsed.records)) {
            appState = parsed;
            saveState();
            alert('Backup importado com sucesso!');
          } else {
            alert('Arquivo JSON inválido.');
          }
        } catch (err) {
          alert('Erro ao ler o arquivo JSON.');
        }
      };
      reader.readAsText(file);
      event.target.value = '';
    }

    function resetDemoData() {
      if (!confirm('Isso substituirá os dados atuais pelos registros de exemplo. Continuar?')) return;
      appState = structuredClone(DEFAULT_STATE);
      saveState();
    }

    function setDefaultFormValues() {
      document.getElementById('fData').value = new Date().toISOString().slice(0, 10);
      document.getElementById('fKm').value = appState.currentKm;
    }

    function renderAll() {
      document.getElementById('currentKmInput').value = appState.currentKm;
      renderStats();
      renderAlerts();
      renderHistory();
    }

    populatePlanSelect();
    setDefaultFormValues();
    renderAll();
  </script>
</body>
</html>
