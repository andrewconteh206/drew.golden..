[index.html.html](https://github.com/user-attachments/files/22048521/index.html.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Drew Golden Finds | Shop</title>
  <meta name="description" content="Drew Golden Finds — Simple shop for polos. Pay with AfriMoney or Orange Money in Sierra Leone." />
  <style>
    :root{
      --bg:#0f172a;
      --card:#111827;
      --muted:#94a3b8;
      --text:#e5e7eb;
      --brand:#f59e0b;
      --accent:#22c55e;
      --danger:#ef4444;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;background:linear-gradient(180deg,#0b1225,#0f172a 20%,#0f172a 100%);color:var(--text)}
    a{color:var(--brand);text-decoration:none}
    header{position:sticky;top:0;background:rgba(17,24,39,.85);backdrop-filter:blur(8px);border-bottom:1px solid rgba(255,255,255,.06);z-index:10}
    .wrap{max-width:1040px;margin:0 auto;padding:16px}
    .row{display:flex;gap:16px;align-items:center;justify-content:space-between}
    .logo{display:flex;align-items:center;gap:10px}
    .brand{font-weight:800;letter-spacing:.3px}
    .badge{padding:4px 8px;border:1px solid rgba(255,255,255,.1);border-radius:999px;font-size:12px;color:var(--muted)}

    .hero{padding:48px 16px 24px}
    .hero-card{display:grid;grid-template-columns:1.2fr .8fr;gap:20px;background:linear-gradient(180deg,rgba(255,255,255,.03),rgba(255,255,255,.01));border:1px solid rgba(255,255,255,.06);border-radius:20px;padding:24px}
    .hero h1{font-size:28px;margin:0 0 6px}
    .hero p{margin:0;color:var(--muted)}
    .hero .highlight{color:var(--brand);font-weight:700}
    .hero img{width:100%;height:100%;object-fit:cover;border-radius:16px;border:1px solid rgba(255,255,255,.06)}

    .grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
    .card{background:var(--card);border:1px solid rgba(255,255,255,.08);border-radius:18px;padding:16px}
    .card h3{margin:0 0 6px;font-size:18px}
    .muted{color:var(--muted)}
    .price{font-weight:800}
    .btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:10px 14px;border-radius:12px;border:1px solid rgba(255,255,255,.1);background:rgba(255,255,255,.02);color:var(--text);cursor:pointer}
    .btn.primary{background:var(--brand);color:#111827;border-color:transparent;font-weight:800}
    .btn.full{width:100%}
    .btn.small{padding:8px 10px;font-size:14px;border-radius:10px}
    .btn:hover{filter:brightness(1.05)}

    .form{display:grid;gap:10px}
    label{font-size:12px;color:var(--muted)}
    input,select,textarea{width:100%;padding:12px;border-radius:12px;border:1px solid rgba(255,255,255,.12);background:#0b1220;color:var(--text)}
    input::placeholder,textarea::placeholder{color:#6b7280}

    .divider{height:1px;background:linear-gradient(90deg,rgba(255,255,255,0),rgba(255,255,255,.12),rgba(255,255,255,0));margin:16px 0}

    footer{padding:24px 16px;color:var(--muted);text-align:center}

    @media (max-width: 800px){
      .hero-card{grid-template-columns:1fr}
      .grid{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap row">
      <div class="logo">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <path d="M5 12c0-3.866 3.134-7 7-7a7 7 0 1 1-7 7Z" stroke="currentColor" stroke-width="2"/>
          <path d="M12 5c2 4 4 6 8 7" stroke="currentColor" stroke-width="2"/>
        </svg>
        <div class="brand">Drew Golden Finds</div>
        <span class="badge">Sierra Leone • SLE</span>
      </div>
      <div class="row" style="gap:10px">
        <button class="btn small" id="viewOrder">View Order</button>
        <a href="#order" class="btn small primary">Checkout</a>
      </div>
    </div>
  </header>

  <section class="hero">
    <div class="wrap">
      <div class="hero-card">
        <div>
          <h1>Clean fits. <span class="highlight">Fair prices.</span></h1>
          <p>Shop polos. Pay easily with <strong>AfriMoney</strong> or <strong>Orange Money</strong>. Fast delivery in Freetown and across Sierra Leone.</p>
          <div class="divider"></div>
          <div class="grid" id="products">
            <!-- 10 POLO PRODUCTS -->
            <script>
              for(let i=1;i<=10;i++){
                document.write(`
                  <div class="card">
                    <h3>Polo</h3>
                    <div class="muted">Cotton pique</div>
                    <div style="display:flex;gap:10px;align-items:center;justify-content:space-between;margin-top:8px">
                      <div>
                        <div class="muted" style="font-size:12px">Price</div>
                        <div class="price" data-price="40">SLE 40</div>
                      </div>
                      <button class="btn small" onclick="addToCart('Polo', 40)">Add to order</button>
                    </div>
                  </div>
                `);
              }
            </script>
          </div>
          <p class="muted" style="margin-top:8px;font-size:12px">Prices shown in <strong>SLE</strong>.</p>
        </div>
        <img src="https://images.unsplash.com/photo-1548883354-7622d3aacad0?q=80&w=1640&auto=format&fit=crop" alt="Polos"/>
      </div>
    </div>
  </section>

  <section class="wrap" id="order" style="padding:8px 16px 24px">
    <div class="grid">
      <div class="card">
        <h3>Checkout details</h3>
        <p class="muted" style="margin-top:4px">Enter your info and we’ll generate your order summary and payment steps.</p>
        <div class="divider"></div>

        <form class="form" id="checkoutForm">
          <div>
            <label for="fullName">Full name</label>
            <input id="fullName" name="fullName" placeholder="Your name" required />
          </div>
          <div>
            <label for="phone">Phone (WhatsApp)</label>
            <input id="phone" name="phone" placeholder="e.g. 07xxxxxxx or +2327xxxxxxx" required />
          </div>
          <div>
            <label for="address">Delivery address</label>
            <textarea id="address" name="address" placeholder="Street, area, city" rows="3" required></textarea>
          </div>
          <div>
            <label for="payment">Payment method</label>
            <select id="payment" name="payment" required>
              <option value="AfriMoney">AfriMoney</option>
              <option value="Orange Money">Orange Money</option>
            </select>
          </div>

          <button type="submit" class="btn primary full">Create Order & Payment Steps</button>
        </form>
      </div>

      <div class="card" id="summaryCard">
        <h3>Your order</h3>
        <div class="divider"></div>
        <div id="cartEmpty" class="muted">Your cart is empty. Add items above.</div>
        <div id="cartList" style="display:none"></div>
        <div class="divider"></div>
        <div class="row" style="justify-content:space-between"><div>Total</div><strong id="cartTotal">SLE 0</strong></div>
        <div id="orderResult" style="margin-top:12px;display:none"></div>
      </div>
    </div>
  </section>

  <footer>
    © <span id="year"></span> Drew Golden Finds · Pay with AfriMoney (077433848) or Orange Money (078259227)
  </footer>

  <script>
    const OWNER = {
      brand: "Drew Golden Finds",
      afriMoney: "077433848",
      orangeMoney: "078259227",
      whatsappNumber: ""
    };

    const cart = [];

    function addToCart(name, price){
      const found = cart.find(i => i.name === name);
      if(found){ found.qty += 1; }
      else{ cart.push({name, price, qty:1}); }
      renderCart();
      scrollToSummary();
    }

    function renderCart(){
      const list = document.getElementById('cartList');
      const empty = document.getElementById('cartEmpty');
      const totalEl = document.getElementById('cartTotal');
      const orderResult = document.getElementById('orderResult');
      orderResult.style.display = 'none';

      if(cart.length === 0){
        list.style.display = 'none';
        empty.style.display = 'block';
        totalEl.textContent = 'SLE 0';
        return;
      }
      empty.style.display = 'none';
      list.style.display = 'block';

      list.innerHTML = cart.map((item, idx) => `
        <div class="row" style="justify-content:space-between;align-items:center;margin:8px 0">
          <div>
            <strong>${item.name}</strong>
            <div class="muted" style="font-size:12px">SLE ${item.price} × ${item.qty}</div>
          </div>
          <div class="row" style="gap:6px">
            <button class="btn small" onclick="changeQty(${idx}, -1)">−</button>
            <button class="btn small" onclick="changeQty(${idx}, 1)">+</button>
            <button class="btn small" onclick="removeItem(${idx})">Remove</button>
          </div>
        </div>
      `).join('');

      const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
      totalEl.textContent = `SLE ${total}`;
    }

    function changeQty(i, delta){
      cart[i].qty += delta;
      if(cart[i].qty <= 0) cart.splice(i,1);
      renderCart();
    }

    function removeItem(i){ cart.splice(i,1); renderCart(); }
    function scrollToSummary(){document.getElementById('order').scrollIntoView({behavior:'smooth'});}

    function normalizeSLNumber(n){
      let digits = (n+"").replace(/[^0-9]/g,"");
      if(digits.startsWith("232")) return digits;
      if(digits.startsWith("0")) digits = digits.slice(1);
      if(!digits.startsWith("232")) digits = "232" + digits;
      return digits;
    }

    function orderId(){
      const t = new Date();
      return 'DGF-' + t.getFullYear().toString().slice(-2) + (t.getMonth()+1).toString().padStart(2,'0') + t.getDate().toString().padStart(2,'0') + '-' + Math.floor(1000 + Math.random()*9000);
    }

    function buildWhatsAppLink(text, targetNumber){
      const num = normalizeSLNumber(targetNumber);
      return `https://wa.me/${num}?text=${encodeURIComponent(text)}`;
    }

    document.getElementById('checkoutForm').addEventListener('submit', function(e){
      e.preventDefault();
      if(cart.length === 0){
        alert('Add at least one item to your order.');
        return;
      }

      const data = Object.fromEntries(new FormData(e.target).entries());
      const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
      const id = orderId();
      const lines = cart.map(i => `• ${i.name} × ${i.qty} — SLE ${i.price * i.qty}`).join('\n');

      const payChoice = data.payment;
      const payNumber = payChoice === 'AfriMoney' ? OWNER.afriMoney : OWNER.orangeMoney;
      const merchantWA = OWNER.whatsappNumber || payNumber;
      const message = `ORDER ${id}\nName: ${data.fullName}\nPhone: ${data.phone}\nAddress: ${data.address}\nItems:\n${lines}\nTOTAL: SLE ${total}\nPayment: ${payChoice} (${payNumber})`;
      const waLink = buildWhatsAppLink(message, merchantWA);

      const html = `
        <div class="card" style="background:#0b1220;margin-top:10px">
          <div class="row" style="justify-content:space-between;align-items:center">
            <div>
              <div class="muted" style="font-size:12px">Order ID</div>
              <div style="font-weight:800">${id}</div>
            </div>
            <div>
              <div class="muted" style="font-size:12px">Total</div>
              <div style="font-weight:800">SLE ${total}</div>
            </div>
          </div>
          <div class="divider"></div>
          <div class="muted">Send <strong>SLE ${total}</strong> via <strong>${payChoice}</strong> to <strong>${payNumber}</strong>. In the payment reference, write: <strong>${id}</strong>.</div>
          <div class="divider"></div>
          <div class="grid">
            <a class="btn full" href="${waLink}" target="_blank" rel="noopener">Send order via WhatsApp</a>
            <button class="btn full" onclick="copyText(\`${message.replace(/`/g,'\\`')}\`)" aria-label="Copy order details">Copy order details</button>
          </div>
          <p class="muted" style="font-size:12px;margin-top:8px">After sending payment, tap “Send order via WhatsApp” and include your payment reference. We’ll confirm quickly.</p>
        </div>`;

      const out = document.getElementById('orderResult');
      out.innerHTML = html;
      out.style.display = 'block';
      window.scrollTo({top: out.getBoundingClientRect().top + window.scrollY - 80, behavior:'smooth'});
    });

    function copyText(t){
      navigator.clipboard.writeText(t).then(()=>{toast('Order details copied');}).catch(()=>{alert('Copied order details');});
    }

    function toast(msg){
      const el=document.createElement('div');
      el.textContent=msg;
      el.style.position='fixed';
      el.style.bottom='20px';
      el.style.left='50%';
      el.style.transform='translateX(-50%)';
      el.style.background='rgba(0,0,0,.8)';
      el.style.border='1px solid rgba(255,255,255,.2)';
      el.style.padding='10px 14px';
      el.style.borderRadius='12px';
      el.style.color='white';
      el.style.zIndex=1000;
      document.body.appendChild(el);
      setTimeout(()=>el.remove(),1600);
    }

    document.getElementById('viewOrder').addEventListener('click',()=>{document.getElementById('order').scrollIntoView({behavior:'smooth'});});
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
