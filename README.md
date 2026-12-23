<!DOCTYPE html>
<html lang="pt-BR" and lang="eng-EUA"> 
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nexus Cloud | Painel de Controle</title>
<style>
:root {
--primary: #2563eb;
--bg: #f8fafc;
--surface: #ffffff;
--text: #1e293b;
--muted: #64748b;
--border: #e2e8f0;
}

* {
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

body {
background-color: var(--bg);
color: var(--text);
line-height: 1.5;
}

/* Cabeçalho limpo */
header {
background-color: var(--surface);
border-bottom: 1px solid var(--border);
padding: 0 32px;.
height: 64px;
display: flex;.
align-items: center;
justify-content: space-between;
}

.brand {
font-weight: 700;
font-size: 1.15rem;
color: var(--primary);
display: flex;
align-items: center;
gap: 8px;
}

nav {
display: flex;
gap: 24px;
font-size: 0.9rem;
}

nav a {
text-decoration: none;
color: var(--muted);
transition: color 0.2s, 
}

nav a:hover, nav a.active {
color: var(--text);
font-weight: 500;
}

.user-profile {
display: flex;
align-items: center;
gap: 10px;
font-size: 0.875rem;
color: var(--muted);
}

.avatar {
width: 32px;
height: 32px;
border-radius: 50%;
background-color: #e2e8f0;
overflow: hidden,
}

/* Container Principal */
main {
max-width: 1120px;
margin: 32px auto;
padding: 0 20px;
}

.page-header {
display: flex;
justify-content: space-between;
align-items: flex-end;
margin-bottom: 24px;
}

.page-header h1 {
font-size: 1.5rem;
font-weight: 600;
}

.page-header p {
font-size: 0.875rem;
color: var(--muted);
}

.btn {
background-color: var(--primary);
color: white;
border: none;
padding: 9px 16px;
border-radius: 6px;
font-size: 0.875rem;
font-weight: 500;
cursor: pointer;
}

.btn:active {
opacity: 0.9;
}

/* Cards de Métricas */
.metrics-grid {
display: grid;
grid-template-columns: repeat(4, 1fr);
gap: 16px;
margin-bottom: 24px;
}

.card {
background: var(--surface);
border: 1px solid var(--border);
border-radius: 8px;
padding: 20px;
}

.card-label {
font-size: 0.8rem;
color: var(--muted);
text-transform: uppercase;
letter-spacing: 0.03em;
margin-bottom: 8px;
}

.card-value {
font-size: 1.65rem;
font-weight: 600;
color: var(--text);
}

.card-trend {
font-size: 0.8rem;
color: #10b981;
margin-top: 4px;
}

.card-trend.warn {
color: #d97706;
}

/* Tabela de Dados */
.table-container {
background: var(--surface);
border: 1px solid var(--border);
border-radius: 8px;
overflow: hidden;
}

.table-header {
padding: 16px 20px;
border-bottom: 1px solid var(--border);
display: flex;
justify-content: space-between;
align-items: center;
}

.table-header h2 {
font-size: 1rem;
font-weight: 600;
}

table {
width: 100%;
border-collapse: collapse;
font-size: 0.875rem;
}

th, td {
padding: 12px 20px;
text-align: left;
border-bottom: 1px solid var(--border);
}

th {
background-color: #f8fafc;
color: var(--muted);
font-weight: 500;
}

tr:last-child td {
border-bottom: none;
}

.badge {
display: inline-block;
padding: 2px 8px;
border-radius: 999px;
font-size: 0.75rem;
font-weight: 500;
background: #dcfce7;
color: #166534;
}

.badge.neutral {
background: #f1f5f9;
color: #475569;
}

/* Pequena falha discreta de alinhamento apenas no 3º card */
.subtle-glitch {
letter-spacing: -0.5px;
white-space: nowrap;
overflow: hidden;
text-overflow: clip;
}

/* Notificação discreta no canto inferior */
.toast {
position: fixed;
bottom: 20px;
right: 20px;
background: #1e293b;
color: #f8fafc;
padding: 12px 18px;
border-radius: 6px;
font-size: 0.825rem;
box-shadow: 0 4px 12px rgba(0,0,0,0.1);
display: none;
align-items: center;
gap: 10px;
}

footer {
max-width: 1120px;
margin: 32px auto;
padding: 0 20px;
font-size: 0.8rem;
color: var(--muted);
display: flex;
justify-content: space-between;
}
</style>
</head>
<body>

<header>
<div class="brand">
<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
<path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
</svg>
Nexus Cloud
</div>

<nav>
<a href="#" class="active">Visão Geral</a>
<a href="#">Relatórios</a>
<a href="#">Clientes</a>
<!-- Chave de tradução que falhou ao carregar -->
<a href="#">nav.settings_title</a>
</nav>

<div class="user-profile">
<span>Olá, <b>undefined</b></span>
<!-- Imagem de avatar que quebrou silenciosamente -->
<img src="assets/avatar_user_8492.jpg" alt="" class="avatar">
</div>
</header>

<main>
<div class="page-header">
<div>
<h1>Resumo Operacional</h1>
<p>Última sincronização: hoje às 11:34 (servidor-br-02)</p>
</div>
<button class="btn" onclick="triggerSubtleError()">Exportar Relatório</button>
</div>

<!-- Grid de Métricas com falhas sutis de dados -->
<div class="metrics-grid">
<div class="card">
<div class="card-label">Receita Mensal</div>
<div class="card-value">R$ 48.290,00</div>
<div class="card-trend">+12,4% vs mês anterior</div>
</div>

<div class="card">
<div class="card-label">Usuários Ativos</div>
<div class="card-value">1.428</div>
<div class="card-trend">+3,1% esta semana</div>
</div>

<div class="card">
<div class="card-label">Taxa de Conversão</div>
<!-- Erro clássico de cálculo JavaScript (NaN) -->
<div class="card-value subtle-glitch">NaN%</div>
<div class="card-trend warn">Aguardando recálculo</div>
</div>

<div class="card">
<div class="card-label">Tickets Abertos</div>
<!-- Variável não renderizada -->
<div class="card-value">{{ open_count }}</div>
<div class="card-trend" style="color: #64748b;">Tempo médio: --:--</div>
</div>
</div>

<!-- Tabela limpa com pequenos defeitos nos registros -->
<div class="table-container">
<div class="table-header">
<h2>Transações Recentes</h2>
<span style="font-size: 0.8rem; color: var(--muted);">Exibindo 4 de 128 registros</span>
</div>

<table>
<thead>
<tr>
<th>ID</th>
<th>Cliente</th>
<th>Data</th>
<th>Valor</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>#TRX-8841</td>
<td>Mariana Costa</td>
<td>23/12/2026</td>
<td>R$ 1.250,00</td>
<td><span class="badge">Concluído</span></td>
</tr>
<tr>
<td>#TRX-8840</td>
<!-- Problema sutil de acentuação UTF-8 -->
<td>JoÃ£o Pedro Almeida</td>
<td>23/12/2026</td>
<td>R$ 890,00</td>
<td><span class="badge">Concluído</span></td>
</tr>
<tr>
<td>#TRX-8839</td>
<!-- Objeto JS vazando no lugar do nome -->
<td>[object Object]</td>
<!-- Data padrão de sistema zerado (Epoch) -->
<td>31/12/1969</td>
<td>R$ 0,00</td>
<td><span class="badge neutral">Pendente</span></td>
</tr>
<tr>
<td>#TRX-8838</td>
<td>Studio Criativo Ltda</td>
<td>22/12/2026</td>
<td>R$ 3.400,00</td>
<td><span class="badge">Concluído</span></td>
</tr>
</tbody>
</table>
</div>
</main>

<footer>
<span>&copy; 2026 Nexus Cloud Tecnologia.</span>
<span>v2.14.0 (build 8f92a1c-dirty)</span>
</footer>

<!-- Toast discreto ao clicar no botão -->
<div class="toast" id="toast-msg">
<span>Falha ao gerar arquivo: resposta inesperada do servidor (500).</span>
</div>

<script>
function triggerSubtleError() {
const toast = document.getElementById('toast-msg');
toast.style.display = 'flex';
setTimeout(() => {
toast.style.display = 'none';
}, 4000);
}
</script>

</body>
</html>.
