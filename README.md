# mac-website
This is a business website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cargo & Goods Portal</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --success: #15803d;
    }

    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); }

    /* Login */
    .login-wrap {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 16px;
    }
    .login-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 28px;
      width: 100%;
      max-width: 380px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
    }
    .login-card h2 { margin: 0 0 8px; }
    .login-card p { margin: 0 0 20px; color: var(--muted); font-size: 14px; }

    label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 6px; }
    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      margin-bottom: 14px;
      font-size: 14px;
    }
    button {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 10px 16px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: var(--primary-hover); }
    button.secondary {
      background: #e2e8f0;
      color: var(--text);
    }
    button.secondary:hover { background: #cbd5e1; }

    /* App Layout */
    .app { display: none; min-height: 100vh; }
    header {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    .brand { font-weight: 700; font-size: 18px; }
    .user-bar { display: flex; align-items: center; gap: 12px; font-size: 14px; }

    .container { max-width: 1050px; margin: 24px auto; padding: 0 16px; }

    /* Windows Grid */
    .windows-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-bottom: 24px;
    }
    .window-tile {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      cursor: pointer;
      transition: transform 0.12s, border-color 0.12s;
    }
    .window-tile:hover { transform: translateY(-2px); border-color: var(--primary); }
    .window-tile.active { border-color: var(--primary); background: #eff6ff; }
    .window-tile h3 { margin: 0 0 6px; font-size: 17px; }
    .window-tile p { margin: 0; color: var(--muted); font-size: 13px; }

    /* Panel */
    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px;
    }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { text-align: left; padding: 12px; border-bottom: 1px solid var(--border); font-size: 14px; }
    th { color: var(--muted); font-weight: 600; }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      background: #dbeafe;
      color: #1e40af;
    }
    .notice {
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 8px;
      background: #f0fdf4;
      color: var(--success);
      border: 1px solid #bbf7d0;
      font-size: 14px;
      display: none;
    }
    .email-box {
      background: #f8fafc;
      border: 1px dashed #94a3b8;
      padding: 14px;
      border-radius: 8px;
      margin-bottom: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }
  </style>
</head>
<body>

  <!-- LOGIN VIEW -->
  <section class="login-wrap" id="loginView">
    <form class="login-card" id="loginForm">
      <h2>Sign In</h2>
      <p>Log in to access Buy, Prices, Support Service, and Transportation.</p>

      <label for="username">Email or Username</label>
      <input id="username" type="text" required placeholder="customer@example.com" />

      <label for="password">Password</label>
      <input id="password" type="password" required placeholder="••••••••" />

      <button type="submit" style="width:100%;">Login</button>
    </form>
  </section>

  <!-- HOME PAGE VIEW -->
  <div class="app" id="appView">
    <header>
      <div class="brand">GlobalGoods Home</div>
      <div class="user-bar">
        <span id="welcomeUser"></span>
        <button class="secondary" id="logoutBtn">Logout</button>
      </div>
    </header>

    <main class="container">
      <!-- 4 Main Windows -->
      <div class="windows-grid">
        <div class="window-tile" data-window="buy">
          <h3>Buy</h3>
          <p>Order goods, choose transport, and pay.</p>
        </div>
        <div class="window-tile active" data-window="prices">
          <h3>Prices</h3>
          <p>View available goods and current prices.</p>
        </div>
        <div class="window-tile" data-window="support">
          <h3>Support Service</h3>
          <p>See owner emails and request help.</p>
        </div>
        <div class="window-tile" data-window="transport">
          <h3>Mode of Transportation</h3>
          <p>Check whether shipping is by Air or Water.</p>
        </div>
      </div>

      <!-- Dynamic Window Content -->
      <section class="panel" id="windowPanel"></section>
    </main>
  </div>

  <script>
    // Sample catalog data
    const GOODS = [
      { id: 1, name: "Solar Inverter Kit", price: 450, mode: "Air", eta: "3–5 days" },
      { id: 2, name: "Industrial Rice Sack (50kg)", price: 85, mode: "Water", eta: "14–21 days" },
      { id: 3, name: "Medical Diagnostic Tablet", price: 620, mode: "Air", eta: "2–4 days" },
      { id: 4, name: "Steel Roofing Sheets (Bundle)", price: 950, mode: "Water", eta: "18–28 days" }
    ];

    const OWNER_EMAILS = [
      "owner@globalgoods.example",
      "support@globalgoods.example"
    ];

    let currentUser = "";
    let activeWindow = "prices";

    const loginView = document.getElementById("loginView");
    const appView = document.getElementById("appView");
    const windowPanel = document.getElementById("windowPanel");

    // Handle Login
    document.getElementById("loginForm").addEventListener("submit", (e) => {
      e.preventDefault();
      currentUser = document.getElementById("username").value.trim();
      document.getElementById("welcomeUser").textContent = `Logged in as ${currentUser}`;
      loginView.style.display = "none";
      appView.style.display = "block";
      renderWindow("prices");
    });

    // Handle Logout
    document.getElementById("logoutBtn").addEventListener("click", () => {
      currentUser = "";
      appView.style.display = "none";
      loginView.style.display = "grid";
    });

    // Switch Windows
    document.querySelectorAll(".window-tile").forEach((tile) => {
      tile.addEventListener("click", () => {
        document.querySelectorAll(".window-tile").forEach(t => t.classList.remove("active"));
        tile.classList.add("active");
        renderWindow(tile.dataset.window);
      });
    });

    function renderWindow(win) {
      activeWindow = win;

      if (win === "prices") {
        windowPanel.innerHTML = `
          <h2>Available Goods & Prices</h2>
          <table>
            <thead>
              <tr>
                <th>Item</th>
                <th>Price (USD)</th>
                <th>Default Transport</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody>
              ${GOODS.map(g => `
                <tr>
                  <td>${g.name}</td>
                  <td>$${g.price}</td>
                  <td><span class="badge">${g.mode}</span></td>
                  <td><button onclick="goToBuy(${g.id})">Buy This</button></td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        `;
      }

      if (win === "buy") {
        windowPanel.innerHTML = `
          <h2>Buy & Pay for Goods</h2>
          <form id="orderForm">
            <label for="goodSelect">Select Goods</label>
            <select id="goodSelect">
              ${GOODS.map(g => `<option value="${g.id}">${g.name} — $${g.price} (${g.mode})</option>`).join("")}
            </select>

            <label for="qtyInput">Quantity</label>
            <input id="qtyInput" type="number" min="1" value="1" required />

            <label for="modeSelect">Mode of Transportation</label>
            <select id="modeSelect">
              <option value="Air">Air Transport</option>
              <option value="Water">Water Transport (Sea/Cargo Ship)</option>
            </select>

            <label for="paymentMethod">Payment Method</label>
            <select id="paymentMethod">
              <option value="Card">Debit / Credit Card</option>
              <option value="Mobile Money">Mobile Money</option>
              <option value="Bank Transfer">Bank Transfer</option>
            </select>

            <p id="totalPreview"><strong>Total: $450</strong></p>
            <button type="submit">Order & Pay</button>
          </form>
          <div class="notice" id="orderNotice"></div>
        `;

        const goodSelect = document.getElementById("goodSelect");
        const qtyInput = document.getElementById("qtyInput");
        const modeSelect = document.getElementById("modeSelect");

        const syncPreview = () => {
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          const qty = Math.max(1, Number(qtyInput.value) || 1);
          const shippingFee = modeSelect.value === "Air" ? 60 : 25;
          document.getElementById("totalPreview").innerHTML =
            `<strong>Total: $${item.price * qty + shippingFee}</strong> (includes $${shippingFee} ${modeSelect.value} shipping)`;
        };

        goodSelect.addEventListener("change", () => {
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          modeSelect.value = item.mode;
          syncPreview();
        });
        qtyInput.addEventListener("input", syncPreview);
        modeSelect.addEventListener("change", syncPreview);
        syncPreview();

        document.getElementById("orderForm").addEventListener("submit", (e) => {
          e.preventDefault();
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          const qty = Number(qtyInput.value);
          const mode = modeSelect.value;
          const method = document.getElementById("paymentMethod").value;
          const notice = document.getElementById("orderNotice");
          notice.style.display = "block";
          notice.textContent = `Payment confirmed via ${method}! Order placed for ${qty} × ${item.name} via ${mode} transport.`;
        });
      }

      if (win === "support") {
        windowPanel.innerHTML = `
          <h2>Support Service</h2>
          <p>Contact the website owner directly for help:</p>
          ${OWNER_EMAILS.map(email => `
            <div class="email-box">
              <strong>${email}</strong>
              <div>
                <a href="mailto:${email}?subject=Help%20Request">
                  <button type="button">Email Owner</button>
                </a>
                <button type="button" class="secondary" onclick="copyEmail('${email}')">Copy</button>
              </div>
            </div>
          `).join("")}

          <form id="supportForm">
            <label for="helpMsg">Write your help message</label>
            <textarea id="helpMsg" rows="4" required placeholder="Describe your issue..."></textarea>
            <button type="submit">Send Help Request</button>
          </form>
          <div class="notice" id="supportNotice"></div>
        `;

        document.getElementById("supportForm").addEventListener("submit", (e) => {
          e.preventDefault();
          const msg = document.getElementById("helpMsg").value.trim();
          const notice = document.getElementById("supportNotice");
          notice.style.display = "block";
          notice.textContent = `Support request prepared for ${OWNER_EMAILS[0]}: "${msg}"`;
        });
      }

      if (win === "transport") {
        windowPanel.innerHTML = `
          <h2>Mode of Transportation</h2>
          <p>Check how your goods will be transported — by <strong>Air</strong> or <strong>Water</strong>:</p>
          <table>
            <thead>
              <tr>
                <th>Goods</th>
                <th>Transport Mode</th>
                <th>Estimated Transit</th>
              </tr>
            </thead>
            <tbody>
              ${GOODS.map(g => `
                <tr>
                  <td>${g.name}</td>
                  <td><span class="badge">${g.mode}</span></td>
                  <td>${g.eta}</td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        `;
      }
    }

    function goToBuy(goodId) {
      document.querySelectorAll(".window-tile").forEach(t => {
        t.classList.toggle("active", t.dataset.window === "buy");
      });
      renderWindow("buy");
      document.getElementById("goodSelect").value = String(goodId);
      document.getElementById("goodSelect").dispatchEvent(new Event("change"));
    }

    function copyEmail(email) {
      navigator.clipboard?.writeText(email);
      alert(`Copied ${email}`);
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cargo & Goods Portal</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --success: #15803d;
    }

    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); }

    /* Login */
    .login-wrap {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 16px;
    }
    .login-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 28px;
      width: 100%;
      max-width: 380px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
    }
    .login-card h2 { margin: 0 0 8px; }
    .login-card p { margin: 0 0 20px; color: var(--muted); font-size: 14px; }

    label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 6px; }
    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      margin-bottom: 14px;
      font-size: 14px;
    }
    button {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 10px 16px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: var(--primary-hover); }
    button.secondary {
      background: #e2e8f0;
      color: var(--text);
    }
    button.secondary:hover { background: #cbd5e1; }

    /* App Layout */
    .app { display: none; min-height: 100vh; }
    header {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    .brand { font-weight: 700; font-size: 18px; }
    .user-bar { display: flex; align-items: center; gap: 12px; font-size: 14px; }

    .container { max-width: 1050px; margin: 24px auto; padding: 0 16px; }

    /* Windows Grid */
    .windows-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-bottom: 24px;
    }
    .window-tile {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      cursor: pointer;
      transition: transform 0.12s, border-color 0.12s;
    }
    .window-tile:hover { transform: translateY(-2px); border-color: var(--primary); }
    .window-tile.active { border-color: var(--primary); background: #eff6ff; }
    .window-tile h3 { margin: 0 0 6px; font-size: 17px; }
    .window-tile p { margin: 0; color: var(--muted); font-size: 13px; }

    /* Panel */
    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px;
    }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { text-align: left; padding: 12px; border-bottom: 1px solid var(--border); font-size: 14px; }
    th { color: var(--muted); font-weight: 600; }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      background: #dbeafe;
      color: #1e40af;
    }
    .notice {
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 8px;
      background: #f0fdf4;
      color: var(--success);
      border: 1px solid #bbf7d0;
      font-size: 14px;
      display: none;
    }
    .email-box {
      background: #f8fafc;
      border: 1px dashed #94a3b8;
      padding: 14px;
      border-radius: 8px;
      margin-bottom: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }
  </style>
</head>
<body>

  <!-- LOGIN VIEW -->
  <section class="login-wrap" id="loginView">
    <form class="login-card" id="loginForm">
      <h2>Sign In</h2>
      <p>Log in to access Buy, Prices, Support Service, and Transportation.</p>

      <label for="username">Email or Username</label>
      <input id="username" type="text" required placeholder="customer@example.com" />

      <label for="password">Password</label>
      <input id="password" type="password" required placeholder="••••••••" />

      <button type="submit" style="width:100%;">Login</button>
    </form>
  </section>

  <!-- HOME PAGE VIEW -->
  <div class="app" id="appView">
    <header>
      <div class="brand">GlobalGoods Home</div>
      <div class="user-bar">
        <span id="welcomeUser"></span>
        <button class="secondary" id="logoutBtn">Logout</button>
      </div>
    </header>

    <main class="container">
      <!-- 4 Main Windows -->
      <div class="windows-grid">
        <div class="window-tile" data-window="buy">
          <h3>Buy</h3>
          <p>Order goods, choose transport, and pay.</p>
        </div>
        <div class="window-tile active" data-window="prices">
          <h3>Prices</h3>
          <p>View available goods and current prices.</p>
        </div>
        <div class="window-tile" data-window="support">
          <h3>Support Service</h3>
          <p>See owner emails and request help.</p>
        </div>
        <div class="window-tile" data-window="transport">
          <h3>Mode of Transportation</h3>
          <p>Check whether shipping is by Air or Water.</p>
        </div>
      </div>

      <!-- Dynamic Window Content -->
      <section class="panel" id="windowPanel"></section>
    </main>
  </div>

  <script>
    // Sample catalog data
    const GOODS = [
      { id: 1, name: "Solar Inverter Kit", price: 450, mode: "Air", eta: "3–5 days" },
      { id: 2, name: "Industrial Rice Sack (50kg)", price: 85, mode: "Water", eta: "14–21 days" },
      { id: 3, name: "Medical Diagnostic Tablet", price: 620, mode: "Air", eta: "2–4 days" },
      { id: 4, name: "Steel Roofing Sheets (Bundle)", price: 950, mode: "Water", eta: "18–28 days" }
    ];

    const OWNER_EMAILS = [
      "owner@globalgoods.example",
      "support@globalgoods.example"
    ];

    let currentUser = "";
    let activeWindow = "prices";

    const loginView = document.getElementById("loginView");
    const appView = document.getElementById("appView");
    const windowPanel = document.getElementById("windowPanel");

    // Handle Login
    document.getElementById("loginForm").addEventListener("submit", (e) => {
      e.preventDefault();
      currentUser = document.getElementById("username").value.trim();
      document.getElementById("welcomeUser").textContent = `Logged in as ${currentUser}`;
      loginView.style.display = "none";
      appView.style.display = "block";
      renderWindow("prices");
    });

    // Handle Logout
    document.getElementById("logoutBtn").addEventListener("click", () => {
      currentUser = "";
      appView.style.display = "none";
      loginView.style.display = "grid";
    });

    // Switch Windows
    document.querySelectorAll(".window-tile").forEach((tile) => {
      tile.addEventListener("click", () => {
        document.querySelectorAll(".window-tile").forEach(t => t.classList.remove("active"));
        tile.classList.add("active");
        renderWindow(tile.dataset.window);
      });
    });

    function renderWindow(win) {
      activeWindow = win;

      if (win === "prices") {
        windowPanel.innerHTML = `
          <h2>Available Goods & Prices</h2>
          <table>
            <thead>
              <tr>
                <th>Item</th>
                <th>Price (USD)</th>
                <th>Default Transport</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody>
              ${GOODS.map(g => `
                <tr>
                  <td>${g.name}</td>
                  <td>$${g.price}</td>
                  <td><span class="badge">${g.mode}</span></td>
                  <td><button onclick="goToBuy(${g.id})">Buy This</button></td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        `;
      }

      if (win === "buy") {
        windowPanel.innerHTML = `
          <h2>Buy & Pay for Goods</h2>
          <form id="orderForm">
            <label for="goodSelect">Select Goods</label>
            <select id="goodSelect">
              ${GOODS.map(g => `<option value="${g.id}">${g.name} — $${g.price} (${g.mode})</option>`).join("")}
            </select>

            <label for="qtyInput">Quantity</label>
            <input id="qtyInput" type="number" min="1" value="1" required />

            <label for="modeSelect">Mode of Transportation</label>
            <select id="modeSelect">
              <option value="Air">Air Transport</option>
              <option value="Water">Water Transport (Sea/Cargo Ship)</option>
            </select>

            <label for="paymentMethod">Payment Method</label>
            <select id="paymentMethod">
              <option value="Card">Debit / Credit Card</option>
              <option value="Mobile Money">Mobile Money</option>
              <option value="Bank Transfer">Bank Transfer</option>
            </select>

            <p id="totalPreview"><strong>Total: $450</strong></p>
            <button type="submit">Order & Pay</button>
          </form>
          <div class="notice" id="orderNotice"></div>
        `;

        const goodSelect = document.getElementById("goodSelect");
        const qtyInput = document.getElementById("qtyInput");
        const modeSelect = document.getElementById("modeSelect");

        const syncPreview = () => {
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          const qty = Math.max(1, Number(qtyInput.value) || 1);
          const shippingFee = modeSelect.value === "Air" ? 60 : 25;
          document.getElementById("totalPreview").innerHTML =
            `<strong>Total: $${item.price * qty + shippingFee}</strong> (includes $${shippingFee} ${modeSelect.value} shipping)`;
        };

        goodSelect.addEventListener("change", () => {
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          modeSelect.value = item.mode;
          syncPreview();
        });
        qtyInput.addEventListener("input", syncPreview);
        modeSelect.addEventListener("change", syncPreview);
        syncPreview();

        document.getElementById("orderForm").addEventListener("submit", (e) => {
          e.preventDefault();
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          const qty = Number(qtyInput.value);
          const mode = modeSelect.value;
          const method = document.getElementById("paymentMethod").value;
          const notice = document.getElementById("orderNotice");
          notice.style.display = "block";
          notice.textContent = `Payment confirmed via ${method}! Order placed for ${qty} × ${item.name} via ${mode} transport.`;
        });
      }

      if (win === "support") {
        windowPanel.innerHTML = `
          <h2>Support Service</h2>
          <p>Contact the website owner directly for help:</p>
          ${OWNER_EMAILS.map(email => `
            <div class="email-box">
              <strong>${email}</strong>
              <div>
                <a href="mailto:${email}?subject=Help%20Request">
                  <button type="button">Email Owner</button>
                </a>
                <button type="button" class="secondary" onclick="copyEmail('${email}')">Copy</button>
              </div>
            </div>
          `).join("")}

          <form id="supportForm">
            <label for="helpMsg">Write your help message</label>
            <textarea id="helpMsg" rows="4" required placeholder="Describe your issue..."></textarea>
            <button type="submit">Send Help Request</button>
          </form>
          <div class="notice" id="supportNotice"></div>
        `;

        document.getElementById("supportForm").addEventListener("submit", (e) => {
          e.preventDefault();
          const msg = document.getElementById("helpMsg").value.trim();
          const notice = document.getElementById("supportNotice");
          notice.style.display = "block";
          notice.textContent = `Support request prepared for ${OWNER_EMAILS[0]}: "${msg}"`;
        });
      }

      if (win === "transport") {
        windowPanel.innerHTML = `
          <h2>Mode of Transportation</h2>
          <p>Check how your goods will be transported — by <strong>Air</strong> or <strong>Water</strong>:</p>
          <table>
            <thead>
              <tr>
                <th>Goods</th>
                <th>Transport Mode</th>
                <th>Estimated Transit</th>
              </tr>
            </thead>
            <tbody>
              ${GOODS.map(g => `
                <tr>
                  <td>${g.name}</td>
                  <td><span class="badge">${g.mode}</span></td>
                  <td>${g.eta}</td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        `;
      }
    }

    function goToBuy(goodId) {
      document.querySelectorAll(".window-tile").forEach(t => {
        t.classList.toggle("active", t.dataset.window === "buy");
      });
      renderWindow("buy");
      document.getElementById("goodSelect").value = String(goodId);
      document.getElementById("goodSelect").dispatchEvent(new Event("change"));
    }

    function copyEmail(email) {
      navigator.clipboard?.writeText(email);
      alert(`Copied ${email}`);
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cargo & Goods Portal</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --success: #15803d;
    }

    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); }

    /* Login */
    .login-wrap {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 16px;
    }
    .login-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 28px;
      width: 100%;
      max-width: 380px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
    }
    .login-card h2 { margin: 0 0 8px; }
    .login-card p { margin: 0 0 20px; color: var(--muted); font-size: 14px; }

    label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 6px; }
    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      margin-bottom: 14px;
      font-size: 14px;
    }
    button {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 10px 16px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: var(--primary-hover); }
    button.secondary {
      background: #e2e8f0;
      color: var(--text);
    }
    button.secondary:hover { background: #cbd5e1; }

    /* App Layout */
    .app { display: none; min-height: 100vh; }
    header {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    .brand { font-weight: 700; font-size: 18px; }
    .user-bar { display: flex; align-items: center; gap: 12px; font-size: 14px; }

    .container { max-width: 1050px; margin: 24px auto; padding: 0 16px; }

    /* Windows Grid */
    .windows-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-bottom: 24px;
    }
    .window-tile {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      cursor: pointer;
      transition: transform 0.12s, border-color 0.12s;
    }
    .window-tile:hover { transform: translateY(-2px); border-color: var(--primary); }
    .window-tile.active { border-color: var(--primary); background: #eff6ff; }
    .window-tile h3 { margin: 0 0 6px; font-size: 17px; }
    .window-tile p { margin: 0; color: var(--muted); font-size: 13px; }

    /* Panel */
    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px;
    }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { text-align: left; padding: 12px; border-bottom: 1px solid var(--border); font-size: 14px; }
    th { color: var(--muted); font-weight: 600; }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      background: #dbeafe;
      color: #1e40af;
    }
    .notice {
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 8px;
      background: #f0fdf4;
      color: var(--success);
      border: 1px solid #bbf7d0;
      font-size: 14px;
      display: none;
    }
    .email-box {
      background: #f8fafc;
      border: 1px dashed #94a3b8;
      padding: 14px;
      border-radius: 8px;
      margin-bottom: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }
  </style>
</head>
<body>

  <!-- LOGIN VIEW -->
  <section class="login-wrap" id="loginView">
    <form class="login-card" id="loginForm">
      <h2>Sign In</h2>
      <p>Log in to access Buy, Prices, Support Service, and Transportation.</p>

      <label for="username">Email or Username</label>
      <input id="username" type="text" required placeholder="customer@example.com" />

      <label for="password">Password</label>
      <input id="password" type="password" required placeholder="••••••••" />

      <button type="submit" style="width:100%;">Login</button>
    </form>
  </section>

  <!-- HOME PAGE VIEW -->
  <div class="app" id="appView">
    <header>
      <div class="brand">GlobalGoods Home</div>
      <div class="user-bar">
        <span id="welcomeUser"></span>
        <button class="secondary" id="logoutBtn">Logout</button>
      </div>
    </header>

    <main class="container">
      <!-- 4 Main Windows -->
      <div class="windows-grid">
        <div class="window-tile" data-window="buy">
          <h3>Buy</h3>
          <p>Order goods, choose transport, and pay.</p>
        </div>
        <div class="window-tile active" data-window="prices">
          <h3>Prices</h3>
          <p>View available goods and current prices.</p>
        </div>
        <div class="window-tile" data-window="support">
          <h3>Support Service</h3>
          <p>See owner emails and request help.</p>
        </div>
        <div class="window-tile" data-window="transport">
          <h3>Mode of Transportation</h3>
          <p>Check whether shipping is by Air or Water.</p>
        </div>
      </div>

      <!-- Dynamic Window Content -->
      <section class="panel" id="windowPanel"></section>
    </main>
  </div>

  <script>
    // Sample catalog data
    const GOODS = [
      { id: 1, name: "Solar Inverter Kit", price: 450, mode: "Air", eta: "3–5 days" },
      { id: 2, name: "Industrial Rice Sack (50kg)", price: 85, mode: "Water", eta: "14–21 days" },
      { id: 3, name: "Medical Diagnostic Tablet", price: 620, mode: "Air", eta: "2–4 days" },
      { id: 4, name: "Steel Roofing Sheets (Bundle)", price: 950, mode: "Water", eta: "18–28 days" }
    ];

    const OWNER_EMAILS = [
      "owner@globalgoods.example",
      "support@globalgoods.example"
    ];

    let currentUser = "";
    let activeWindow = "prices";

    const loginView = document.getElementById("loginView");
    const appView = document.getElementById("appView");
    const windowPanel = document.getElementById("windowPanel");

    // Handle Login
    document.getElementById("loginForm").addEventListener("submit", (e) => {
      e.preventDefault();
      currentUser = document.getElementById("username").value.trim();
      document.getElementById("welcomeUser").textContent = `Logged in as ${currentUser}`;
      loginView.style.display = "none";
      appView.style.display = "block";
      renderWindow("prices");
    });

    // Handle Logout
    document.getElementById("logoutBtn").addEventListener("click", () => {
      currentUser = "";
      appView.style.display = "none";
      loginView.style.display = "grid";
    });

    // Switch Windows
    document.querySelectorAll(".window-tile").forEach((tile) => {
      tile.addEventListener("click", () => {
        document.querySelectorAll(".window-tile").forEach(t => t.classList.remove("active"));
        tile.classList.add("active");
        renderWindow(tile.dataset.window);
      });
    });

    function renderWindow(win) {
      activeWindow = win;

      if (win === "prices") {
        windowPanel.innerHTML = `
          <h2>Available Goods & Prices</h2>
          <table>
            <thead>
              <tr>
                <th>Item</th>
                <th>Price (USD)</th>
                <th>Default Transport</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody>
              ${GOODS.map(g => `
                <tr>
                  <td>${g.name}</td>
                  <td>$${g.price}</td>
                  <td><span class="badge">${g.mode}</span></td>
                  <td><button onclick="goToBuy(${g.id})">Buy This</button></td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        `;
      }

      if (win === "buy") {
        windowPanel.innerHTML = `
          <h2>Buy & Pay for Goods</h2>
          <form id="orderForm">
            <label for="goodSelect">Select Goods</label>
            <select id="goodSelect">
              ${GOODS.map(g => `<option value="${g.id}">${g.name} — $${g.price} (${g.mode})</option>`).join("")}
            </select>

            <label for="qtyInput">Quantity</label>
            <input id="qtyInput" type="number" min="1" value="1" required />

            <label for="modeSelect">Mode of Transportation</label>
            <select id="modeSelect">
              <option value="Air">Air Transport</option>
              <option value="Water">Water Transport (Sea/Cargo Ship)</option>
            </select>

            <label for="paymentMethod">Payment Method</label>
            <select id="paymentMethod">
              <option value="Card">Debit / Credit Card</option>
              <option value="Mobile Money">Mobile Money</option>
              <option value="Bank Transfer">Bank Transfer</option>
            </select>

            <p id="totalPreview"><strong>Total: $450</strong></p>
            <button type="submit">Order & Pay</button>
          </form>
          <div class="notice" id="orderNotice"></div>
        `;

        const goodSelect = document.getElementById("goodSelect");
        const qtyInput = document.getElementById("qtyInput");
        const modeSelect = document.getElementById("modeSelect");

        const syncPreview = () => {
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          const qty = Math.max(1, Number(qtyInput.value) || 1);
          const shippingFee = modeSelect.value === "Air" ? 60 : 25;
          document.getElementById("totalPreview").innerHTML =
            `<strong>Total: $${item.price * qty + shippingFee}</strong> (includes $${shippingFee} ${modeSelect.value} shipping)`;
        };

        goodSelect.addEventListener("change", () => {
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          modeSelect.value = item.mode;
          syncPreview();
        });
        qtyInput.addEventListener("input", syncPreview);
        modeSelect.addEventListener("change", syncPreview);
        syncPreview();

        document.getElementById("orderForm").addEventListener("submit", (e) => {
          e.preventDefault();
          const item = GOODS.find(g => g.id === Number(goodSelect.value));
          const qty = Number(qtyInput.value);
          const mode = modeSelect.value;
          const method = document.getElementById("paymentMethod").value;
          const notice = document.getElementById("orderNotice");
          notice.style.display = "block";
          notice.textContent = `Payment confirmed via ${method}! Order placed for ${qty} × ${item.name} via ${mode} transport.`;
        });
      }

      if (win === "support") {
        windowPanel.innerHTML = `
          <h2>Support Service</h2>
          <p>Contact the website owner directly for help:</p>
          ${OWNER_EMAILS.map(email => `
            <div class="email-box">
              <strong>${email}</strong>
              <div>
                <a href="mailto:${email}?subject=Help%20Request">
                  <button type="button">Email Owner</button>
                </a>
                <button type="button" class="secondary" onclick="copyEmail('${email}')">Copy</button>
              </div>
            </div>
          `).join("")}

          <form id="supportForm">
            <label for="helpMsg">Write your help message</label>
            <textarea id="helpMsg" rows="4" required placeholder="Describe your issue..."></textarea>
            <button type="submit">Send Help Request</button>
          </form>
          <div class="notice" id="supportNotice"></div>
        `;

        document.getElementById("supportForm").addEventListener("submit", (e) => {
          e.preventDefault();
          const msg = document.getElementById("helpMsg").value.trim();
          const notice = document.getElementById("supportNotice");
          notice.style.display = "block";
          notice.textContent = `Support request prepared for ${OWNER_EMAILS[0]}: "${msg}"`;
        });
      }

      if (win === "transport") {
        windowPanel.innerHTML = `
          <h2>Mode of Transportation</h2>
          <p>Check how your goods will be transported — by <strong>Air</strong> or <strong>Water</strong>:</p>
          <table>
            <thead>
              <tr>
                <th>Goods</th>
                <th>Transport Mode</th>
                <th>Estimated Transit</th>
              </tr>
            </thead>
            <tbody>
              ${GOODS.map(g => `
                <tr>
                  <td>${g.name}</td>
                  <td><span class="badge">${g.mode}</span></td>
                  <td>${g.eta}</td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        `;
      }
    }

    function goToBuy(goodId) {
      document.querySelectorAll(".window-tile").forEach(t => {
        t.classList.toggle("active", t.dataset.window === "buy");
      });
      renderWindow("buy");
      document.getElementById("goodSelect").value = String(goodId);
      document.getElementById("goodSelect").dispatchEvent(new Event("change"));
    }

    function copyEmail(email) {
      navigator.clipboard?.writeText(email);
      alert(`Copied ${email}`);
    }
  </script>
</body>
</html>
