<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fake Live Chat Completo</title>
<style>
:root{
  --bg: #0b0b0c;
  --panel: #0f0f10;
  --muted: #9aa0a6;
  --text: #e6e6e6;
  --yt-accent: #ff0000;
  --tw-accent: #9146ff;
  --confirm-danger: #e74c3c;
  --confirm-cancel: #34495e;
}
body{
  margin:0;
  font-family: 'Inter', system-ui, Roboto, Arial, sans-serif;
  background: var(--bg);
  color: var(--text);
  display: flex;
  justify-content: center;
  padding: 20px;
  min-height: 100vh;
}
.wrap{
  width: 420px;
  max-width: 100%;
}
.card{
  background: var(--panel);
  border-radius: 12px;
  padding: 16px;
  box-shadow: 0 8px 30px rgba(0,0,0,0.6);
  border: 1px solid rgba(255,255,255,0.03);
}
.header{
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(255,255,255,0.05);
}
.title{
  font-weight: 800;
  font-size: 1.1rem;
}
.status{
  font-size: 13px;
  color: var(--muted);
  font-weight: 500;
}
.controls{
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
  align-items: center;
}
button, input, select, textarea{
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.1);
  color: var(--text);
  padding: 8px 12px;
  border-radius: 8px;
  outline: none;
  transition: all 0.2s;
  font-size: 0.9rem;
}
button{
  cursor: pointer;
}
button:hover{
  background: rgba(255,255,255,0.1);
}
.chatArea{
  height: 520px;
  max-height: 70vh; /* Responsive height */
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding-right: 8px;
  margin-bottom: 12px;
}
/* Scrollbar styling for a cleaner look */
.chatArea::-webkit-scrollbar { width: 8px; }
.chatArea::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.15); border-radius: 10px; }
.chatArea::-webkit-scrollbar-thumb:hover { background: rgba(255,255,255,0.25); }
.chatArea::-webkit-scrollbar-track { background: transparent; }

.msg{
  display: flex;
  gap: 8px;
  align-items: flex-start;
}
.avatar{
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: #222;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--muted);
  font-weight: 700;
  font-size: 0.9rem;
  flex-shrink: 0;
}
.bubble{
  background: rgba(255,255,255,0.08);
  padding: 8px 10px;
  border-radius: 10px;
  max-width: 80%;
  word-wrap: break-word;
}
.meta{
  font-size: 12px;
  color: var(--muted);
  margin-bottom: 2px;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
}
.name{
  font-weight: 700;
  color: var(--text);
}
.amount{
  font-weight: 800;
  color: #000;
  background: linear-gradient(90deg, #ffd57a, #ffb347);
  padding: 2px 6px;
  border-radius: 6px;
  font-size: 11px;
}
.superBubble{
  background: linear-gradient(135deg, #42a5f5 0%, #1976d2 100%);
  color: #fff;
  border-left: 4px solid #1976d2;
  box-shadow: 0 2px 8px rgba(0,0,0,0.4);
}
.superBubble .name, .superBubble .small{
    color: #fff;
}
.memberTag{
  background-color: #388e3c;
  color: white;
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 10px;
  font-weight: bold;
}
.inputRow{
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
}
.inputRow input:nth-child(2) { flex-grow: 1; }
.inputRow input:nth-child(4) { flex-grow: 1; }

textarea{
  width: 100%;
  min-height: 80px;
  resize: vertical;
  background: rgba(255,255,255,0.03);
  margin-top: 12px;
}
.small{
  font-size: 12px;
  color: var(--muted);
}
.yt .bubble{ border-left: 4px solid var(--yt-accent); background: rgba(255,255,255,0.05); }
.tw .bubble{ border-left: 4px solid var(--tw-accent); background: rgba(255,255,255,0.05); }

/* Custom Modal Styles */
.confirmModalOverlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.8);
    z-index: 1000;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: opacity 0.3s;
}
.confirmModalContent {
    background: var(--panel);
    padding: 25px;
    border-radius: 12px;
    width: 90%;
    max-width: 350px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7);
    border: 1px solid rgba(255, 255, 255, 0.1);
}
.confirmModalContent div:first-child {
    font-weight: bold;
    margin-bottom: 20px;
    font-size: 1.1rem;
}
.confirmModalContent button {
    padding: 10px 20px;
    font-weight: bold;
    border: none;
}
#modalConfirmBtn {
    background-color: var(--confirm-danger);
    color: white;
}
#modalCancelBtn {
    background-color: var(--confirm-cancel);
    color: white;
}

/* Responsive Adjustments */
@media (max-width: 600px){
    body { padding: 10px; }
    .wrap { width: 100%; }
    .card { padding: 10px; }
    .chatArea { height: 400px; max-height: 60vh; }
    .controls, .inputRow {
        flex-direction: row;
        flex-wrap: wrap;
    }
    .inputRow > * {
        flex: 1 1 45%; /* Allows elements to wrap more gracefully */
        min-width: 100px;
    }
    .inputRow input:nth-child(2), .inputRow input:nth-child(4) {
        flex: 1 1 100%; /* Make text inputs take full width on small screens */
        order: 1;
    }
    #textInput { order: 1; }
    #superAmount { order: 4; }
    #sendBtn { order: 2; flex: 1 1 45%; }
    #superBtn { order: 5; flex: 1 1 45%; }
    #memberBtn { order: 6; flex: 1 1 100%; }
    #nameInput { order: 0; flex: 1 1 45%; }
}

</style>
</head>
<body>
<div class="wrap">
<div class="card">
  <div class="header">
    <div>
      <div class="title">Chat ao vivo — Simulador</div>
      <div class="small">Todos os comentários, Superchat e Clube dos Canais</div>
    </div>
    <div class="status" id="status">Auto: ON • Estilo: YouTube</div>
  </div>

  <div class="controls">
    <button id="btnYT">YouTube</button>
    <button id="btnTW">Twitch</button>
    <label class="small">Vel. auto:</label>
    <select id="speed" style="flex-grow: 1;"><option value="1800">Rápido</option><option value="4200" selected>Médio</option><option value="9000">Lento</option></select>
    <button id="toggleAuto">Parar auto</button>
  </div>

  <!-- Área de Mensagens -->
  <div class="chatArea yt" id="messages"></div>

  <!-- Controles de Envio -->
  <div class="inputRow">
    <input id="nameInput" placeholder="Nome" value="Você"/>
    <input id="textInput" placeholder="Mensagem..."/>
    <button id="sendBtn">Enviar</button>
    <input id="superAmount" placeholder="Valor Superchat (ex: R$10,00)"/>
    <button id="superBtn">Superchat</button>
    <button id="memberBtn">Clube dos Canais</button>
  </div>

  <textarea id="bulkComments" placeholder="Cole comentários aqui, 1 por linha. Formato: Nome:Mensagem"></textarea>
  <div class="inputRow" style="margin-top: 8px;">
    <button id="importBtn" style="flex-grow: 1;">Importar comentários</button>
    <button id="clearBtn" style="flex-grow: 1;">Limpar chat</button>
  </div>

</div>

<!-- Custom Confirmation Modal (Substitui alert/confirm) -->
<div id="confirmModal" class="confirmModalOverlay" style="display:none;">
  <div class="confirmModalContent">
    <div>Tem certeza que deseja limpar o chat?</div>
    <div style="display:flex; justify-content:space-around; gap: 10px;">
      <button id="modalConfirmBtn">Limpar</button>
      <button id="modalCancelBtn">Cancelar</button>
    </div>
  </div>
</div>

</div>

<script>
// --- Variáveis Globais e Configurações ---
const DEFAULT_NAMES = ["Ana", "Bruno", "Camila", "Diego", "Elisa", "Fábio", "Gabriela", "Hugo", "Isabela", "João", "Larissa", "Matheus", "Nina", "Otávio", "Paula", "Rafael", "Sara", "Tiago"];
const DEFAULT_MSGS = ["Que live top!", "Manda o link", "🔥🔥🔥", "Onde encontro isso?", "Salvou demais", "Quem mais tá vendo?", "Me marca aí", "Show de bola", "Amei ❤", "Que som é esse?", "Voltei! O que perdi?"];
const DEFAULT_SUPER_AMOUNTS = ["R$5,00", "R$10,00", "R$25,00", "R$50,00", "R$100,00"];

// --- Elementos do DOM ---
const messagesEl = document.getElementById('messages');
const nameInput = document.getElementById('nameInput');
const textInput = document.getElementById('textInput');
const sendBtn = document.getElementById('sendBtn');
const superBtn = document.getElementById('superBtn');
const superAmountInput = document.getElementById('superAmount');
const memberBtn = document.getElementById('memberBtn');
const importBtn = document.getElementById('importBtn');
const bulkComments = document.getElementById('bulkComments');
const clearBtn = document.getElementById('clearBtn');
const btnYT = document.getElementById('btnYT');
const btnTW = document.getElementById('btnTW');
const toggleAuto = document.getElementById('toggleAuto');
const speedSel = document.getElementById('speed');
const statusEl = document.getElementById('status');

// Elementos do Modal de Confirmação
const confirmModal = document.getElementById('confirmModal');
const modalConfirmBtn = document.getElementById('modalConfirmBtn');
const modalCancelBtn = document.getElementById('modalCancelBtn');

// --- Estado do Aplicativo ---
let auto = true;
let style = 'yt';
let autoTimer = null;
let isMember = false;

// --- Funções de Utilidade ---
function rnd(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
function timeNow() { const d = new Date(); return `${d.getHours().toString().padStart(2, '0')}:${d.getMinutes().toString().padStart(2, '0')}`; }
function updateStatus() { statusEl.textContent = `Auto: ${auto ? 'ON' : 'OFF'} • Estilo: ${style === 'yt' ? 'YouTube' : 'Twitch'}`; }

// --- Função Principal de Criação de Mensagem ---
function createMessage({ name = 'Anônimo', text = '', isSuper = false, amountText = '', isMember = false }) {
    if (!text && !isSuper) return;

    const wrap = document.createElement('div');
    wrap.className = 'msg';

    const avatar = document.createElement('div');
    avatar.className = 'avatar';
    avatar.textContent = name.charAt(0).toUpperCase();

    const bubble = document.createElement('div');
    bubble.className = 'bubble';

    // Aplica o estilo do chat
    bubble.classList.add(style);
    
    // Configurações para Superchat
    if (isSuper) {
        bubble.classList.add('superBubble');
        // Muda a cor do avatar para combinar com o Superchat
        avatar.style.backgroundColor = '#1976d2'; 
        avatar.style.color = '#fff';
    } else if (isMember) {
        // Estilo de membro
        avatar.style.backgroundColor = '#388e3c'; 
        avatar.style.color = '#fff';
    } else {
        // Restaura o estilo padrão
        avatar.style.backgroundColor = '#222';
        avatar.style.color = 'var(--muted)';
    }

    const meta = document.createElement('div');
    meta.className = 'meta';

    const nm = document.createElement('span');
    nm.className = 'name';
    nm.textContent = name;
    meta.appendChild(nm);

    // Adiciona tag de Membro
    if (isMember) {
        const memberTag = document.createElement('span');
        memberTag.textContent = 'Membro';
        memberTag.className = 'memberTag';
        meta.appendChild(memberTag);
    }

    // Adiciona valor do Superchat
    if (isSuper && amountText) {
        const amt = document.createElement('span');
        amt.className = 'amount';
        amt.textContent = amountText;
        meta.appendChild(amt);
    } else {
        // Adiciona hora para mensagens normais
        const t = document.createElement('span');
        t.className = 'small';
        t.textContent = '• ' + timeNow();
        meta.appendChild(t);
    }

    const txt = document.createElement('div');
    txt.textContent = text;

    bubble.appendChild(meta);
    bubble.appendChild(txt);
    wrap.appendChild(avatar);
    wrap.appendChild(bubble);

    messagesEl.appendChild(wrap);
    // Rola para o final da área de mensagens
    messagesEl.scrollTop = messagesEl.scrollHeight;
}

// --- Funções de Automação ---
function scheduleAuto() {
    if (!auto) return;
    const delay = parseInt(speedSel.value) + Math.floor(Math.random() * 2000);
    
    autoTimer = setTimeout(() => {
        const name = rnd(DEFAULT_NAMES) + (Math.random() < 0.12 ? ' 🔥' : '');
        const text = Math.random() < 0.2 ? rnd(DEFAULT_MSGS) + (Math.random() < 0.5 ? ' 👏' : ' 😂') : rnd(DEFAULT_MSGS);
        const isSuper = Math.random() < 0.05;
        const isMemberAuto = Math.random() < 0.15;
        const amountText = isSuper ? rnd(DEFAULT_SUPER_AMOUNTS) : '';

        createMessage({
            name,
            text,
            isSuper,
            isMember: isMemberAuto,
            amountText
        });
        scheduleAuto();
    }, delay);
}

// --- Event Listeners: Envio Manual ---
sendBtn.addEventListener('click', () => {
    createMessage({
        name: nameInput.value || 'Você',
        text: textInput.value,
        isMember: isMember
    });
    textInput.value = '';
    isMember = false;
    memberBtn.style.backgroundColor = 'rgba(255,255,255,0.05)';
});

textInput.addEventListener('keydown', e => {
    if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault(); // Impede quebra de linha em inputs de texto
        sendBtn.click();
    }
});

superBtn.addEventListener('click', () => {
    createMessage({
        name: nameInput.value || 'Você',
        text: textInput.value || 'Superchat de agradecimento!',
        isSuper: true,
        amountText: superAmountInput.value || rnd(DEFAULT_SUPER_AMOUNTS),
        isMember: isMember
    });
    textInput.value = '';
    isMember = false;
    memberBtn.style.backgroundColor = 'rgba(255,255,255,0.05)';
});

memberBtn.addEventListener('click', () => {
    isMember = !isMember;
    memberBtn.style.backgroundColor = isMember ? '#388e3c' : 'rgba(255,255,255,0.05)';
    memberBtn.style.color = isMember ? 'white' : 'var(--text)';
});

// --- Event Listeners: Importação e Limpeza ---
importBtn.addEventListener('click', () => {
    const lines = bulkComments.value.split(/\r?\n/).filter(Boolean);
    if (lines.length === 0) return;
    
    lines.forEach(line => {
        let name = 'Usuário Importado', msg = line, isMemberImport = false;
        
        // Verifica se há separador de nome
        if (line.includes(':')) {
            const parts = line.split(':');
            name = parts.shift().trim() || 'Usuário';
            msg = parts.join(':').trim();
        }

        // Verifica se a mensagem ou nome indica ser membro (ex: [MEMBRO] Nome:Msg)
        if (name.toUpperCase().includes('[MEMBRO]')) {
            isMemberImport = true;
            name = name.replace(/\[MEMBRO\]/i, '').trim();
        }

        createMessage({ name, text: msg, isMember: isMemberImport });
    });
    bulkComments.value = '';
});

// --- Modal de Confirmação para Limpar Chat ---
clearBtn.addEventListener('click', () => {
    confirmModal.style.display = 'flex'; // Mostrar modal
});

modalConfirmBtn.addEventListener('click', () => {
    messagesEl.innerHTML = ''; // Ação: Limpar
    confirmModal.style.display = 'none'; // Esconder modal
});

modalCancelBtn.addEventListener('click', () => {
    confirmModal.style.display = 'none'; // Esconder modal
});

// --- Event Listeners: Estilo e Auto-geração ---
btnYT.addEventListener('click', () => {
    messagesEl.classList.remove('tw');
    messagesEl.classList.add('yt');
    style = 'yt';
    updateStatus();
});

btnTW.addEventListener('click', () => {
    messagesEl.classList.remove('yt');
    messagesEl.classList.add('tw');
    style = 'tw';
    updateStatus();
});

toggleAuto.addEventListener('click', () => {
    auto = !auto;
    updateStatus();
    if (auto) {
        toggleAuto.textContent = 'Parar auto';
        scheduleAuto();
    } else {
        toggleAuto.textContent = 'Iniciar auto';
        clearTimeout(autoTimer);
    }
});

speedSel.addEventListener('change', () => {
    if (auto) {
        clearTimeout(autoTimer);
        scheduleAuto();
    }
});

// --- Inicialização ---
document.addEventListener('DOMContentLoaded', () => {
    scheduleAuto();
    updateStatus();
});
</script>

