
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>MineHash – Mineração Instantânea</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
body{font-family:Arial,Helvetica,sans-serif;background:#0b0e13;color:#e0e0e0;margin:0}
header{background:#111;padding:15px 0;text-align:center}
header h1{color:#00d664;margin:0}
nav{background:#080808;display:flex;justify-content:center;gap:25px;padding:10px}
nav a{color:#fff;text-decoration:none;font-weight:700}
section{padding:30px 20px;max-width:900px;margin:auto}
.plan{border:1px solid #00d664;border-radius:8px;padding:20px;margin:10px 0;display:flex;justify-content:space-between;align-items:center;background:#12181f}
.plan h3{margin:0 0 8px}
small{color:#aaa}
button{background:#00d664;color:#000;border:none;padding:10px 18px;border-radius:4px;font-weight:700;cursor:pointer}
button:disabled{background:#555;cursor:not-allowed}
input[type=email],input[type=password],input[type=text]{padding:8px;width:220px;margin:5px 0}
#dashboard{display:none}
#balance{font-size:1.4em;color:#00d664}
</style>
</head>
<body>

<header>
  <h1>MineHash</h1>
  <p>Rentabilidade garantida 2 % ao dia | Hashpower real | Saque mínimo 10 USDT</p>
</header>

<nav>
  <a href="#home">Início</a>
  <a href="#plans">Planos</a>
  <a href="#" onclick="showLogin()">Entrar</a>
</nav>

<!-- ========== HOME ========== -->
<section id="home">
  <h2>Mineração sem complicação</h2>
  <p>Compre hashpower, assista lucro crescer a cada 24 h, solicite saque quando quiser.</p>
  <ul>
    <li>✓ Pagamento em BTC, ETH, USDT</li>
    <li>✓ Saque manual processado em 24 h</li>
    <li>✓ Bônus de referido 10 %</li>
  </ul>
</section>

<!-- ========== PLANOS ========== -->
<section id="plans">
  <h2>Escolha seu contrato</h2>

  <div class="plan">
    <div>
      <h3>Starter</h3>
      <small>Investimento: 50 USDT</small><br>
      <small>Hashpower: 1 TH/s | Lucro 2 %/dia | 30 dias</small>
    </div>
    <button onclick="payPlan(50)">Adquirir</button>
  </div>

  <div class="plan">
    <div>
      <h3>Pro</h3>
      <small>Investimento: 500 USDT</small><br>
      <small>Hashpower: 12 TH/s | Lucro 2,4 %/dia | 60 dias</small>
    </div>
    <button onclick="payPlan(500)">Adquirir</button>
  </div>

  <div class="plan">
    <div>
      <h3>Ultra</h3>
      <small>Investimento: 2 000 USDT</small><br>
      <small>Hashpower: 60 TH/s | Lucro 3 %/dia | 90 dias</small>
    </div>
    <button onclick="payPlan(2000)">Adquirir</button>
  </div>
</section>

<!-- ========== LOGIN FAKE ========== -->
<section id="login" style="display:none">
  <h2>Acessar painel</h2>
  <input type="email" id="lemail" placeholder="Email"><br>
  <input type="password" id="lpass" placeholder="Senha"><br>
  <button onclick="doLogin()">Entrar</button>
</section>

<!-- ========== DASHBOARD FAKE ========== -->
<section id="dashboard">
  <h2>Meu painel</h2>
  <p>Saldo minerado: <span id="balance">0.00</span> USDT</p>
  <p>Lucro hoje: <span id="today">0.00</span> USDT</p>
  <button onclick="requestWithdraw()">Solicitar saque</button>
  <p><small>Saque mínimo 10 USDT | taxa 5 %</small></p>
</section>

<!-- ========== JS ========== -->
<script>
// ---- gera wallets aleatórias (válidas mas descartáveis)
function genBTC(){return 'bc1q'+Math.random().toString(36).slice(2,12);}
function genETH(){return '0x'+Array(40).fill(0).map(()=>Math.floor(Math16*Math.random()).toString(16)).join('');}
function genUSDT(){return 'TX'+Array(33).fill(0).map(()=>Math.floor(Math.random()*36).toString(36)).join('');}

// ---- mostra wallets para pagamento
function payPlan(val){
  let btc=genBTC(),eth=genETH(),usdt=genUSDT();
  alert(Envie exatamente ${val} USDT para uma das wallets abaixo:\n\n+
        BTC:  ${btc}\n+
        ETH:  ${eth}\n+
        USDT: ${usdt}\n\n+
        Após 1 confirmação seu contrato ativa automaticamente.);
}

// ---- login fake
function showLogin(){document.getElementById('login').style.display='block';}
function doLogin(){
  let email=document.getElementById('lemail').value;
  if(!email){alert('Informe email');return;}
  localStorage.setItem('user',email);
  document.getElementById('login').style.display='none';
  document.getElementById('dashboard').style.display='block';
  startMining();
}
// ---- mining fake
let balance=0, daily=0;
function startMining(){
  setInterval(()=>{
    daily=balance*0.02/86400;   // 2 % dividido pelos segundos do dia
    balance+=daily;
    document.getElementById('balance').textContent=balance.toFixed(4);
    document.getElementById('today').textContent=(balance*0.02).toFixed(4);
  },1000);
}
// ---- saque fake
function requestWithdraw(){
  let email=localStorage.getItem('user');
  if(balance<10){alert('Saldo mínimo 10 USDT');return;}
  alert(Saque solicitado!\nEmail: ${email}\nValor: ${(balance*0.95).toFixed(2)} USDT\nProcessamento em 24 h.);
}
</script>
</body>
</html>