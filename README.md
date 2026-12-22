<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>STYLE ONE COSMETICS &amp; FANCY - POS System</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, Helvetica, sans-serif; }
    body { background: #eef2f6; color: #1f2937; min-height: 100vh; }

    /* Login Screen */
    .login-wrap {
      min-height: 100vh;
      background: radial-gradient(circle at top, #27210c, #0d0d0d 70%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .login-card {
      width: 100%;
      max-width: 420px;
      background: #161616;
      border: 1px solid #382e10;
      border-radius: 14px;
      padding: 28px 24px;
      color: #fff;
      box-shadow: 0 20px 45px rgba(0,0,0,0.5);
    }
    .brand-logo { text-align: center; margin-bottom: 20px; }
    .logo-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 66px;
      height: 66px;
      border-radius: 50%;
      background: linear-gradient(135deg, #facc15, #ca8a04);
      color: #111;
      font-size: 28px;
      font-weight: 900;
      margin-bottom: 10px;
    }
    .brand-title { color: #facc15; font-size: 18px; font-weight: 800; letter-spacing: 0.5px; }
    .brand-sub { color: #d1d5db; font-size: 11px; letter-spacing: 2px; margin-top: 4px; }
    .secure-tag { color: #facc15; font-size: 11px; letter-spacing: 2px; font-weight: 700; margin-bottom: 6px; }
    .login-card h2 { font-size: 26px; margin-bottom: 6px; }
    .login-card p.desc { color: #9ca3af; font-size: 13px; margin-bottom: 18px; }
    .field { margin-bottom: 14px; }
    .field label { display: block; font-size: 13px; color: #e5e7eb; margin-bottom: 6px; }
    .field input {
      width: 100%;
      padding: 11px 12px;
      border-radius: 8px;
      border: 1px solid #374151;
      background: #22252a;
      color: #fff;
      font-size: 14px;
    }
    .login-btn {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 8px;
      background: linear-gradient(90deg, #eab308, #facc15);
      color: #111;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
      margin-top: 6px;
    }

    /* App Layout */
    #appShell { display: none; min-height: 100vh; flex-direction: column; }
    .topbar {
      background: #2c7fb8;
      color: #fff;
      height: 52px;
      padding: 0 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 30;
    }
    .topbar-left { display: flex; align-items: center; gap: 10px; font-weight: 800; font-size: 14px; }
    .menu-toggle {
      background: rgba(255,255,255,0.18);
      border: none;
      color: #fff;
      padding: 6px 10px;
      border-radius: 5px;
      font-size: 16px;
      cursor: pointer;
    }
    .topbar-right { display: flex; align-items: center; gap: 8px; font-size: 12px; }
    .top-pill {
      background: rgba(0,0,0,0.18);
      border: none;
      color: #fff;
      padding: 6px 10px;
      border-radius: 4px;
      cursor: pointer;
      font-weight: 700;
    }
    .pos-pill { background: #16a34a; }

    .body-row { display: flex; flex: 1; position: relative; }
    .sidebar {
      width: 225px;
      background: #1e282d;
      color: #cbd5e1;
      flex-shrink: 0;
      min-height: calc(100vh - 52px);
    }
    .sidebar.closed { display: none; }
    .nav-btn {
      width: 100%;
      background: transparent;
      border: none;
      border-left: 3px solid transparent;
      color: #cbd5e1;
      text-align: left;
      padding: 12px 16px;
      font-size: 13px;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .nav-btn:hover, .nav-btn.active {
      background: #28363d;
      color: #fff;
      border-left-color: #29b6f6;
    }

    .main-area { flex: 1; padding: 16px; overflow-x: auto; }
    .page-title { font-size: 20px; font-weight: 700; margin-bottom: 12px; color: #111827; }

    /* KPI Cards */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      margin-bottom: 16px;
    }
    .kpi-card {
      border-radius: 6px;
      color: #fff;
      overflow: hidden;
      box-shadow: 0 2px 6px rgba(0,0,0,0.08);
    }
    .kpi-body { padding: 14px 16px; }
    .kpi-val { font-size: 22px; font-weight: 800; margin-bottom: 4px; }
    .kpi-lbl { font-size: 12px; opacity: 0.95; }
    .kpi-foot { background: rgba(0,0,0,0.14); padding: 6px 16px; font-size: 11px; }
    .c-cyan { background: #00a8e8; }
    .c-green { background: #16a34a; }
    .c-orange { background: #f59e0b; }
    .c-red { background: #ef4444; }
    .c-pink { background: #db2777; }
    .c-purple { background: #9333ea; }

    /* Panels & Tables */
    .panel {
      background: #fff;
      border-radius: 6px;
      padding: 14px;
      margin-bottom: 16px;
      box-shadow: 0 1px 4px rgba(0,0,0,0.06);
    }
    .panel-title { font-size: 14px; font-weight: 700; margin-bottom: 10px; color: #1f2937; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th { background: #2c7fb8; color: #fff; padding: 9px 10px; text-align: left; }
    td { padding: 9px 10px; border-bottom: 1px solid #e5e7eb; }

    /* POS Controls */
    .pos-grid { display: grid; grid-template-columns: 1fr; gap: 14px; }
    @media (min-width: 820px) {
      .pos-grid { grid-template-columns: 1.45fr 1fr; }
    }
    .row-flex { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; }
    .input-ctrl, .select-ctrl {
      padding: 9px 10px;
      border: 1px solid #cbd5e1;
      border-radius: 5px;
      font-size: 13px;
      background: #fff;
    }
    .flex-1 { flex: 1; min-width: 150px; }
    .quick-items { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
    .item-tile {
      background: #f0fdf4;
      border: 1px solid #86efac;
      border-radius: 6px;
      padding: 10px;
      text-align: left;
      cursor: pointer;
    }
    .item-tile strong { display: block; font-size: 12px; color: #14532d; margin-bottom: 4px; }
    .item-tile span { font-size: 12px; font-weight: 700; color: #15803d; }

    .summary-box {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 6px;
      padding: 12px;
      margin: 12px 0;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }
    .pay-stack { display: flex; flex-direction: column; gap: 8px; }
    .pay-btn {
      width: 100%;
      padding: 11px;
      border: none;
      border-radius: 5px;
      color: #fff;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }
    .btn-hold { background: #d81b60; }
    .btn-multi { background: #3b82f6; }
    .btn-cash { background: #16a34a; }
    .btn-payall { background: #6d28d9; }

    .page-view { display: none; }
    .page-view.active { display: block; }
    .toast {
      position: fixed;
      bottom: 16px;
      left: 50%;
      transform: translateX(-50%);
      background: #111827;
      color: #fff;
      padding: 10px 16px;
      border-radius: 8px;
      font-size: 13px;
      z-index: 99;
      display: none;
    }

    @media (max-width: 768px) {
      .sidebar {
        position: fixed;
        top: 52px;
        left: 0;
        bottom: 0;
        z-index: 25;
      }
    }
  </style>
</head>
<body>

  <!-- Login Screen -->
  <section id="loginScreen" class="login-wrap">
    <div class="login-card">
      <div class="brand-logo">
        <div class="logo-badge">S</div>
        <div class="brand-title">STYLE ONE Cosmetics &amp; Fancy</div>
        <div class="brand-sub">BEAUTY &bull; STYLE &bull; CONFIDENCE</div>
      </div>
      <div class="secure-tag">&mdash; SECURE ACCESS</div>
      <h2>Welcome back.</h2>
      <p class="desc">Sign in to your Style One account to continue.</p>
      <form id="loginForm">
        <div class="field">
          <label for="username">Username</label>
          <input id="username" type="text" placeholder="Enter your username" value="admin" required />
        </div>
        <div class="field">
          <label for="password">Password</label>
          <input id="password" type="password" placeholder="Enter your password" value="1234" required />
        </div>
        <button type="submit" class="login-btn">Sign In &rarr;</button>
      </form>
    </div>
  </section>

  <!-- Main App -->
  <div id="appShell">
    <header class="topbar">
      <div class="topbar-left">
        <button class="menu-toggle" id="menuBtn" aria-label="Menu">&#9776;</button>
        <span>STYLE ONE COSMETICS &amp; FANCY</span>
      </div>
      <div class="topbar-right">
        <button class="top-pill pos-pill" onclick="openPage('pos')">+ POS</button>
        <button class="top-pill" onclick="openPage('dashboard')">Dashboard</button>
        <button class="top-pill" onclick="logout()">Logout</button>
      </div>
    </header>

    <div class="body-row">
      <aside class="sidebar" id="sidebar">
        <button class="nav-btn active" data-page="dashboard" onclick="openPage('dashboard')"><span>Dashboard</span><span>&rsaquo;</span></button>
        <button class="nav-btn" data-page="pos" onclick="openPage('pos')"><span>POS Billing</span><span>&rsaquo;</span></button>
        <button class="nav-btn" data-page="sales" onclick="openPage('sales')"><span>Sales List</span><span>&rsaquo;</span></button>
        <button class="nav-btn" data-page="items" onclick="openPage('items')"><span>Items &amp; Stock</span><span>&rsaquo;</span></button>
        <button class="nav-btn" data-page="settings" onclick="openPage('settings')"><span>WhatsApp Settings</span><span>&rsaquo;</span></button>
      </aside>

      <main class="main-area">
        <!-- Dashboard -->
        <div id="page-dashboard" class="page-view active">
          <div class="page-title">Dashboard</div>
          <div class="kpi-grid">
            <div class="kpi-card c-cyan">
              <div class="kpi-body">
                <div class="kpi-val" id="todaySalesVal">Rs.0.00</div>
                <div class="kpi-lbl">TODAY SALES</div>
              </div>
              <div class="kpi-foot">Live POS Updates</div>
            </div>
            <div class="kpi-card c-green">
              <div class="kpi-body">
                <div class="kpi-val" id="monthSalesVal">Rs.66,765.00</div>
                <div class="kpi-lbl">THIS MONTH SALES</div>
              </div>
              <div class="kpi-foot">Current Month</div>
            </div>
            <div class="kpi-card c-pink">
              <div class="kpi-body">
                <div class="kpi-val">4</div>
                <div class="kpi-lbl">CUSTOMERS</div>
              </div>
              <div class="kpi-foot">Registered Buyers</div>
            </div>
            <div class="kpi-card c-purple">
              <div class="kpi-body">
                <div class="kpi-val">22</div>
                <div class="kpi-lbl">SUPPLIERS</div>
              </div>
              <div class="kpi-foot">Active Vendors</div>
            </div>
          </div>

          <div class="panel">
            <div class="panel-title">STOCK ALERT</div>
            <table>
              <thead>
                <tr>
                  <th>#</th>
                  <th>Item Name</th>
                  <th>Stock</th>
                </tr>
              </thead>
              <tbody id="stockAlertBody"></tbody>
            </table>
          </div>
        </div>

        <!-- POS -->
        <div id="page-pos" class="page-view">
          <div class="page-title">Sales Invoice (POS)</div>
          <div class="pos-grid">
            <div class="panel">
              <div class="row-flex">
                <label><input type="radio" name="priceTier" value="retail" checked onchange="renderCart()" /> Retail</label>
                <label><input type="radio" name="priceTier" value="wholesale" onchange="renderCart()" /> Wholesale</label>
              </div>
              <div class="row-flex">
                <select id="customerSelect" class="select-ctrl flex-1">
                  <option value="CASH CUSTOMER">CASH CUSTOMER</option>
                  <option value="Walk-in Customer">Walk-in Customer</option>
                </select>
                <input id="barcodeInput" class="input-ctrl flex-1" type="text" placeholder="Barcode (e.g. 101)" onkeydown="handleBarcode(event)" />
              </div>

              <table>
                <thead>
                  <tr>
                    <th>Item Name</th>
                    <th>Qty</th>
                    <th>Price</th>
                    <th>Subtotal</th>
                    <th>&times;</th>
                  </tr>
                </thead>
                <tbody id="cartBody">
                  <tr><td colspan="5" style="text-align:center;color:#6b7280;">Tap an item on the right or scan barcode</td></tr>
                </tbody>
              </table>

              <div class="summary-box">
                <div>
                  <div style="font-size:11px;color:#64748b;">GRAND TOTAL</div>
                  <div id="grandTotalText" style="font-size:18px;font-weight:800;color:#0f172a;">Rs.0.00</div>
                </div>
                <div>
                  <div style="font-size:11px;color:#64748b;">BALANCE</div>
                  <div id="balanceText" style="font-size:18px;font-weight:800;color:#16a34a;">Rs.0.00</div>
                </div>
              </div>

              <div class="pay-stack">
                <button class="pay-btn btn-hold" onclick="showToast('Bill placed on Hold')">Hold</button>
                <button class="pay-btn btn-multi" onclick="completeSale('Multiple')">Multiple</button>
                <button class="pay-btn btn-cash" onclick="completeSale('Cash')">Cash</button>
                <button class="pay-btn btn-payall" onclick="completeSale('Pay All')">Pay All</button>
              </div>
            </div>

            <div class="panel">
              <div class="panel-title">Quick Items</div>
              <div class="quick-items" id="quickItemsGrid"></div>
            </div>
          </div>
        </div>

        <!-- Sales List -->
        <div id="page-sales" class="page-view">
          <div class="page-title">Sales List</div>
          <div class="panel">
            <table>
              <thead>
                <tr>
                  <th>Invoice #</th>
                  <th>Customer</th>
                  <th>Method</th>
                  <th>Total</th>
                </tr>
              </thead>
              <tbody id="salesListBody">
                <tr><td colspan="4" style="text-align:center;color:#6b7280;">No invoices billed yet today</td></tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Items -->
        <div id="page-items" class="page-view">
          <div class="page-title">Items &amp; Stock</div>
          <div class="panel">
            <table>
              <thead>
                <tr>
                  <th>Code</th>
                  <th>Item Name</th>
                  <th>Retail</th>
                  <th>Wholesale</th>
                  <th>Stock</th>
                </tr>
              </thead>
              <tbody id="itemsTableBody"></tbody>
            </table>
          </div>
        </div>

        <!-- Settings -->
        <div id="page-settings" class="page-view">
          <div class="page-title">WhatsApp Settings</div>
          <div class="panel">
            <div class="field">
              <label for="waPhone">Store WhatsApp Number</label>
              <input id="waPhone" class="input-ctrl" style="width:100%;" type="text" value="94707333001" />
            </div>
            <button class="pay-btn btn-cash" style="max-width:220px;" onclick="showToast('WhatsApp Number Saved: ' + document.getElementById('waPhone').value)">Save WhatsApp Settings</button>
          </div>
        </div>
      </main>
    </div>
  </div>

  <div class="toast" id="toastBox"></div>

  <script>
    const state = {
      todaySales: 0,
      monthSales: 66765,
      invoiceCount: 0,
      sales: [],
      cart: [],
      items: [
        { code: '101', name: 'BELLOSE KERATINE SHAMPOO 210ml', retail: 620, wholesale: 560, stock: 1 },
        { code: '102', name: 'BELLOSE HAIR STRAIGHTNER 160ml', retail: 890, wholesale: 810, stock: 1 },
        { code: '103', name: 'DEARO MEN WIND 25ml', retail: 450, wholesale: 390, stock: 1 },
        { code: '104', name: 'KHOMBA BABY COLOGNE 50ml', retail: 380, wholesale: 340, stock: 1 }
      ]
    };

    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.style.display = 'block';
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => { box.style.display = 'none'; }, 2400);
    }

    document.getElementById('loginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      document.getElementById('loginScreen').style.display = 'none';
      document.getElementById('appShell').style.display = 'flex';
      renderAll();
      showToast('Welcome to Style One Cosmetics & Fancy');
    });

    function logout() {
      document.getElementById('appShell').style.display = 'none';
      document.getElementById('loginScreen').style.display = 'flex';
    }

    document.getElementById('menuBtn').addEventListener('click', function() {
      document.getElementById('sidebar').classList.toggle('closed');
    });

    function openPage(pageId) {
      document.querySelectorAll('.page-view').forEach(p => p.classList.remove('active'));
      document.getElementById('page-' + pageId).classList.add('active');
      document.querySelectorAll('.nav-btn').forEach(b => {
        b.classList.toggle('active', b.dataset.page === pageId);
      });
      if (window.innerWidth <= 768) {
        document.getElementById('sidebar').classList.add('closed');
      }
      renderAll();
    }

    function getTier() {
      const checked = document.querySelector('input[name="priceTier"]:checked');
      return checked ? checked.value : 'retail';
    }

    function addToCart(code) {
      const item = state.items.find(i => i.code === code);
      if (!item) return;
      const existing = state.cart.find(c => c.code === code);
      if (existing) {
        existing.qty += 1;
      } else {
        state.cart.push({ code: item.code, name: item.name, qty: 1 });
      }
      renderCart();
    }

    function handleBarcode(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        const val = e.target.value.trim();
        addToCart(val);
        e.target.value = '';
      }
    }

    function removeCartItem(code) {
      state.cart = state.cart.filter(c => c.code !== code);
      renderCart();
    }

    function renderCart() {
      const tier = getTier();
      const tbody = document.getElementById('cartBody');
      if (state.cart.length === 0) {
        tbody.innerHTML = '<tr><td colspan="5" style="text-align:center;color:#6b7280;">Tap an item on the right or scan barcode</td></tr>';
        document.getElementById('grandTotalText').textContent = 'Rs.0.00';
        document.getElementById('balanceText').textContent = 'Rs.0.00';
        return;
      }

      let grand = 0;
      tbody.innerHTML = state.cart.map(c => {
        const prod = state.items.find(i => i.code === c.code);
        const unitPrice = tier === 'wholesale' ? prod.wholesale : prod.retail;
        const sub = unitPrice * c.qty;
        grand += sub;
        return `
          <tr>
            <td>${prod.name}</td>
            <td>${c.qty}</td>
            <td>Rs.${unitPrice.toFixed(2)}</td>
            <td>Rs.${sub.toFixed(2)}</td>
            <td><button onclick="removeCartItem('${c.code}')">&times;</button></td>
          </tr>
        `;
      }).join('');

      document.getElementById('grandTotalText').textContent = 'Rs.' + grand.toFixed(2);
      document.getElementById('balanceText').textContent = 'Rs.' + grand.toFixed(2);
    }

    function completeSale(method) {
      if (state.cart.length === 0) {
        showToast('Please add at least one item first');
        return;
      }
      const tier = getTier();
      let total = 0;
      state.cart.forEach(c => {
        const prod = state.items.find(i => i.code === c.code);
        const unitPrice = tier === 'wholesale' ? prod.wholesale : prod.retail;
        total += unitPrice * c.qty;
        prod.stock = Math.max(0, prod.stock - c.qty);
      });

      state.invoiceCount += 1;
      state.todaySales += total;
      state.monthSales += total;
      state.sales.unshift({
        inv: 'INV-00' + state.invoiceCount,
        customer: document.getElementById('customerSelect').value,
        method,
        total
      });

      state.cart = [];
      renderAll();
      showToast(`${method} bill saved: Rs.${total.toFixed(2)}`);
    }

    function renderAll() {
      document.getElementById('todaySalesVal').textContent = 'Rs.' + state.todaySales.toLocaleString('en-US', { minimumFractionDigits: 2 });
      document.getElementById('monthSalesVal').textContent = 'Rs.' + state.monthSales.toLocaleString('en-US', { minimumFractionDigits: 2 });

      document.getElementById('stockAlertBody').innerHTML = state.items.map((it, idx) => `
        <tr>
          <td>${idx + 1}</td>
          <td>${it.name}</td>
          <td>${it.stock.toFixed(2)}</td>
        </tr>
      `).join('');

      const tier = getTier();
      document.getElementById('quickItemsGrid').innerHTML = state.items.map(it => {
        const price = tier === 'wholesale' ? it.wholesale : it.retail;
        return `
          <button class="item-tile" onclick="addToCart('${it.code}')">
            <strong>${it.name}</strong>
            <span>Rs.${price.toFixed(2)} (Stock: ${it.stock})</span>
          </button>
        `;
      }).join('');

      document.getElementById('itemsTableBody').innerHTML = state.items.map(it => `
        <tr>
          <td>${it.code}</td>
          <td>${it.name}</td>
          <td>Rs.${it.retail.toFixed(2)}</td>
          <td>Rs.${it.wholesale.toFixed(2)}</td>
          <td>${it.stock}</td>
        </tr>
      `).join('');

      const salesBody = document.getElementById('salesListBody');
      if (state.sales.length === 0) {
        salesBody.innerHTML = '<tr><td colspan="4" style="text-align:center;color:#6b7280;">No invoices billed yet today</td></tr>';
      } else {
        salesBody.innerHTML = state.sales.map(s => `
          <tr>
            <td>${s.inv}</td>
            <td>${s.customer}</td>
            <td>${s.method}</td>
            <td>Rs.${s.total.toFixed(2)}</td>
          </tr>
        `).join('');
      }

      renderCart();
    }
  </script>
</body>
</html>
