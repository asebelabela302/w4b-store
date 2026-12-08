<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>W4B Store | Gaming Vouchers & Top-Ups</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');
    body {
      font-family: 'Inter', sans-serif;
      background-color: #0b0f19;
      color: #f1f5f9;
    }
    .glass {
      background: rgba(17, 24, 39, 0.85);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }
    .card-hover:hover {
      transform: translateY(-3px);
      border-color: #38bdf8;
      box-shadow: 0 10px 25px -5px rgba(56, 189, 248, 0.15);
    }
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: #0b0f19; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 3px; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden transform transition-all duration-300">
    <div id="toast-box" class="px-5 py-3 rounded-xl shadow-2xl font-medium text-sm flex items-center gap-3 border"></div>
  </div>

  <!-- Navbar -->
  <nav class="glass sticky top-0 z-40 border-b border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <div class="flex items-center gap-2.5 cursor-pointer" onclick="switchView('store')">
        <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-cyan-500 to-blue-600 flex items-center justify-center font-extrabold text-white text-lg shadow-lg shadow-cyan-500/20">
          W4B
        </div>
        <div>
          <span class="font-extrabold text-xl tracking-tight text-white">W4B <span class="text-cyan-400">Store</span></span>
        </div>
      </div>
      <div class="flex items-center gap-2 sm:gap-4" id="nav-actions"></div>
    </div>
  </nav>

  <!-- Main Content -->
  <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">

    <!-- VIEW 1: STOREFRONT -->
    <section id="view-store" class="space-y-8">
      <div class="relative overflow-hidden rounded-2xl bg-gradient-to-r from-slate-900 via-blue-950 to-slate-900 border border-slate-800 p-6 sm:p-10">
        <div class="relative z-10 max-w-2xl space-y-3">
          <span class="inline-block px-3 py-1 rounded-full text-xs font-semibold bg-cyan-500/10 text-cyan-400 border border-cyan-500/20">
            ⚡ Instant Digital Delivery • Easypaisa & JazzCash
          </span>
          <h1 class="text-3xl sm:text-4xl font-extrabold text-white leading-tight">
            Official Gaming Vouchers & Top-Ups at <span class="text-cyan-400">W4B Store</span>
          </h1>
          <p class="text-slate-400 text-sm sm:text-base">
            Register with your Gmail, select your gaming voucher, pay via Easypaisa or JazzCash, and upload your receipt for fast Admin authorization.
          </p>
        </div>
        <div class="hidden md:block absolute right-10 top-1/2 -translate-y-1/2 opacity-15 text-9xl text-cyan-400">
          <i class="fas fa-gamepad"></i>
        </div>
      </div>

      <!-- Search & Filter -->
      <div class="flex flex-col sm:flex-row gap-3 justify-between items-center">
        <div class="flex gap-2 overflow-x-auto w-full sm:w-auto pb-1" id="category-filters">
          <button onclick="filterCategory('All')" class="cat-btn active px-4 py-1.5 rounded-lg text-sm font-medium bg-cyan-600 text-white">All</button>
          <button onclick="filterCategory('PUBG')" class="cat-btn px-4 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700">PUBG UC</button>
          <button onclick="filterCategory('Free Fire')" class="cat-btn px-4 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700">Free Fire</button>
          <button onclick="filterCategory('Valorant')" class="cat-btn px-4 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700">Valorant</button>
          <button onclick="filterCategory('Gift Cards')" class="cat-btn px-4 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700">Gift Cards</button>
        </div>
        <div class="relative w-full sm:w-64">
          <i class="fas fa-search absolute left-3.5 top-3 text-slate-400 text-sm"></i>
          <input type="text" id="search-input" oninput="renderProducts()" placeholder="Search vouchers..."
            class="w-full bg-slate-900 border border-slate-800 rounded-lg pl-9 pr-4 py-2 text-sm text-white focus:outline-none focus:border-cyan-500">
        </div>
      </div>

      <!-- Products Grid -->
      <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5"></div>
    </section>

    <!-- VIEW 2: CLIENT ORDERS -->
    <section id="view-orders" class="hidden space-y-6">
      <div class="flex items-center justify-between">
        <div>
          <h2 class="text-2xl font-bold text-white">My Orders</h2>
          <p class="text-sm text-slate-400">Track your payment verification and voucher codes</p>
        </div>
        <button onclick="switchView('store')" class="px-4 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-sm font-medium">
          <i class="fas fa-arrow-left mr-1.5"></i> Back to Store
        </button>
      </div>
      <div id="client-orders-list" class="space-y-4"></div>
    </section>

    <!-- VIEW 3: ADMIN PANEL -->
    <section id="view-admin" class="hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-slate-800 pb-4">
        <div>
          <div class="flex items-center gap-2">
            <span class="px-2.5 py-0.5 rounded bg-amber-500/20 text-amber-400 text-xs font-bold border border-amber-500/30">ADMIN CONTROL</span>
            <h2 class="text-2xl font-bold text-white">W4B Store Administration</h2>
          </div>
          <p class="text-xs text-slate-400 mt-1">Logged in as: chaudharyasadalii2005@gmail.com</p>
        </div>
        <div class="flex gap-2">
          <button onclick="switchAdminTab('orders')" id="tab-btn-orders" class="px-4 py-2 rounded-lg text-sm font-semibold bg-cyan-600 text-white">Orders</button>
          <button onclick="switchAdminTab('products')" id="tab-btn-products" class="px-4 py-2 rounded-lg text-sm font-semibold bg-slate-800 text-slate-300">Products & Prices</button>
          <button onclick="switchAdminTab('payments')" id="tab-btn-payments" class="px-4 py-2 rounded-lg text-sm font-semibold bg-slate-800 text-slate-300">Payment Accounts</button>
        </div>
      </div>

      <!-- Admin Tab 1: Orders -->
      <div id="admin-tab-orders" class="space-y-4">
        <div class="flex justify-between items-center">
          <h3 class="font-semibold text-lg text-white">Customer Orders & Payment Screenshots</h3>
          <span id="pending-count-badge" class="text-xs px-3 py-1 rounded-full bg-amber-500/20 text-amber-300 font-medium"></span>
        </div>
        <div id="admin-orders-list" class="space-y-4"></div>
      </div>

      <!-- Admin Tab 2: Products -->
      <div id="admin-tab-products" class="hidden space-y-6">
        <div class="glass p-5 rounded-xl space-y-4">
          <h3 class="font-semibold text-lg text-white" id="prod-form-title">Add New Gaming Voucher</h3>
          <form onsubmit="saveProduct(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
            <input type="hidden" id="edit-prod-id">
            <input type="text" id="prod-name" required placeholder="Voucher Name (e.g. 660 UC)" class="bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
            <select id="prod-cat" class="bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
              <option value="PUBG">PUBG</option>
              <option value="Free Fire">Free Fire</option>
              <option value="Valorant">Valorant</option>
              <option value="Gift Cards">Gift Cards</option>
            </select>
            <input type="number" id="prod-price" required placeholder="Price (PKR)" class="bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
            <input type="text" id="prod-desc" required placeholder="Short Note (e.g. Global ID Topup)" class="bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
            <div class="flex gap-2">
              <button type="submit" class="flex-1 bg-cyan-600 hover:bg-cyan-500 text-white font-semibold rounded-lg px-4 py-2 text-sm">Save</button>
              <button type="button" onclick="resetProductForm()" id="cancel-edit-btn" class="hidden bg-slate-700 hover:bg-slate-600 text-white rounded-lg px-3 py-2 text-sm">Cancel</button>
            </div>
          </form>
        </div>

        <div class="overflow-x-auto glass rounded-xl">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b border-slate-800 text-xs uppercase text-slate-400">
                <th class="p-4">Voucher</th>
                <th class="p-4">Category</th>
                <th class="p-4">Price (PKR)</th>
                <th class="p-4">Details</th>
                <th class="p-4 text-right">Actions</th>
              </tr>
            </thead>
            <tbody id="admin-products-table" class="divide-y divide-slate-800 text-sm"></tbody>
          </table>
        </div>
      </div>

      <!-- Admin Tab 3: Payments -->
      <div id="admin-tab-payments" class="hidden max-w-2xl">
        <form onsubmit="savePaymentSettings(event)" class="glass p-6 rounded-xl space-y-5">
          <h3 class="font-semibold text-lg text-white border-b border-slate-800 pb-3">Configure Easypaisa & JazzCash Details</h3>
          <div class="space-y-3 p-4 rounded-lg bg-emerald-950/20 border border-emerald-800/40">
            <div class="font-bold text-emerald-400 flex items-center gap-2">
              <i class="fas fa-wallet"></i> Easypaisa Account Details
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="text-xs text-slate-400">Account Title</label>
                <input type="text" id="ep-title" required class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
              </div>
              <div>
                <label class="text-xs text-slate-400">Account Number</label>
                <input type="text" id="ep-number" required class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
              </div>
            </div>
          </div>

          <div class="space-y-3 p-4 rounded-lg bg-red-950/20 border border-red-800/40">
            <div class="font-bold text-red-400 flex items-center gap-2">
              <i class="fas fa-mobile-alt"></i> JazzCash Account Details
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="text-xs text-slate-400">Account Title</label>
                <input type="text" id="jc-title" required class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
              </div>
              <div>
                <label class="text-xs text-slate-400">Account Number</label>
                <input type="text" id="jc-number" required class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
              </div>
            </div>
          </div>

          <button type="submit" class="w-full bg-cyan-600 hover:bg-cyan-500 text-white font-semibold py-2.5 rounded-lg text-sm transition">
            Update Payment Accounts
          </button>
        </form>
      </div>
    </section>

  </main>

  <!-- MODAL: AUTH -->
  <div id="auth-modal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="glass max-w-md w-full rounded-2xl p-6 space-y-5 relative">
      <button onclick="closeModal('auth-modal')" class="absolute top-4 right-4 text-slate-400 hover:text-white">
        <i class="fas fa-times text-lg"></i>
      </button>

      <div class="flex border-b border-slate-800 gap-4 text-sm font-semibold">
        <button onclick="switchAuthMode('login')" id="auth-tab-login" class="pb-2.5 border-b-2 border-cyan-500 text-cyan-400">Client Login</button>
        <button onclick="switchAuthMode('register')" id="auth-tab-register" class="pb-2.5 border-b-2 border-transparent text-slate-400">Register Gmail</button>
        <button onclick="switchAuthMode('admin')" id="auth-tab-admin" class="pb-2.5 border-b-2 border-transparent text-amber-400 ml-auto"><i class="fas fa-shield-alt mr-1"></i>Admin</button>
      </div>

      <form id="form-login" onsubmit="handleClientLogin(event)" class="space-y-4">
        <div>
          <label class="text-xs text-slate-400">Gmail Address</label>
          <input type="email" id="login-email" required placeholder="yourname@gmail.com" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
        </div>
        <div>
          <label class="text-xs text-slate-400">Password</label>
          <input type="password" id="login-pass" required placeholder="••••••••" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
        </div>
        <button type="submit" class="w-full bg-cyan-600 hover:bg-cyan-500 text-white font-semibold py-2.5 rounded-lg text-sm">
          Sign In with Gmail
        </button>
      </form>

      <form id="form-register" onsubmit="handleClientRegister(event)" class="hidden space-y-4">
        <div>
          <label class="text-xs text-slate-400">Full Name</label>
          <input type="text" id="reg-name" required placeholder="Ali Khan" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
        </div>
        <div>
          <label class="text-xs text-slate-400">Gmail Address (Only @gmail.com allowed)</label>
          <input type="email" id="reg-email" required placeholder="example@gmail.com" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
        </div>
        <div>
          <label class="text-xs text-slate-400">Create Password</label>
          <input type="password" id="reg-pass" required minlength="6" placeholder="Min 6 characters" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
        </div>
        <button type="submit" class="w-full bg-cyan-600 hover:bg-cyan-500 text-white font-semibold py-2.5 rounded-lg text-sm">
          Create W4B Account
        </button>
      </form>

      <form id="form-admin" onsubmit="handleAdminLogin(event)" class="hidden space-y-4">
        <div class="p-3 rounded-lg bg-amber-500/10 border border-amber-500/20 text-xs text-amber-300">
          Restricted Area: Only authorized W4B Store Administrator can access.
        </div>
        <div>
          <label class="text-xs text-slate-400">Admin Gmail</label>
          <input type="email" id="admin-email" required placeholder="Admin Gmail" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
        </div>
        <div>
          <label class="text-xs text-slate-400">Admin Secret Key / Password</label>
          <input type="password" id="admin-key" required placeholder="Enter Secret Key" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
        </div>
        <button type="submit" class="w-full bg-amber-600 hover:bg-amber-500 text-white font-semibold py-2.5 rounded-lg text-sm">
          Unlock Administration
        </button>
      </form>
    </div>
  </div>

  <!-- MODAL: CHECKOUT -->
  <div id="checkout-modal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="glass max-w-lg w-full rounded-2xl p-6 space-y-5 relative max-h-[92vh] overflow-y-auto">
      <button onclick="closeModal('checkout-modal')" class="absolute top-4 right-4 text-slate-400 hover:text-white">
        <i class="fas fa-times text-lg"></i>
      </button>

      <div>
        <span class="text-xs font-semibold text-cyan-400 uppercase">Complete Your Order</span>
        <h3 id="checkout-prod-name" class="text-xl font-bold text-white mt-0.5"></h3>
        <p id="checkout-prod-price" class="text-lg font-extrabold text-emerald-400 mt-1"></p>
      </div>

      <form onsubmit="submitOrder(event)" class="space-y-4">
        <input type="hidden" id="checkout-prod-id">

        <div>
          <label class="text-xs font-medium text-slate-300">Player ID / In-Game UID / Delivery Email *</label>
          <input type="text" id="order-player-id" required placeholder="e.g. 5123456789 (PUBG ID)" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
        </div>

        <div>
          <label class="text-xs font-medium text-slate-300">Select Payment Method *</label>
          <div class="grid grid-cols-2 gap-3 mt-1.5">
            <label class="cursor-pointer">
              <input type="radio" name="pay_method" value="Easypaisa" checked onchange="updateCheckoutPaymentBox()" class="peer hidden">
              <div class="p-3 rounded-xl border border-slate-700 bg-slate-900 peer-checked:border-emerald-500 peer-checked:bg-emerald-950/30 text-center transition">
                <span class="font-bold text-sm text-emerald-400">Easypaisa</span>
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="pay_method" value="JazzCash" onchange="updateCheckoutPaymentBox()" class="peer hidden">
              <div class="p-3 rounded-xl border border-slate-700 bg-slate-900 peer-checked:border-red-500 peer-checked:bg-red-950/30 text-center transition">
                <span class="font-bold text-sm text-red-400">JazzCash</span>
              </div>
            </label>
          </div>
        </div>

        <div id="payment-details-box" class="p-4 rounded-xl bg-slate-900/90 border border-slate-700 space-y-2"></div>

        <div>
          <label class="text-xs font-medium text-slate-300">Transaction ID (TID) *</label>
          <input type="text" id="order-tid" required placeholder="e.g. 12345678901" class="w-full mt-1 bg-slate-900 border border-slate-700 rounded-lg px-3.5 py-2 text-sm text-white focus:border-cyan-500 focus:outline-none">
        </div>

        <div>
          <label class="text-xs font-medium text-slate-300">Upload Payment Screenshot *</label>
          <input type="file" id="order-screenshot" accept="image/*" required onchange="previewScreenshot(event)"
            class="w-full mt-1 text-xs text-slate-400 file:mr-3 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-cyan-600 file:text-white hover:file:bg-cyan-500 cursor-pointer">
          <img id="screenshot-preview" class="hidden mt-3 max-h-40 rounded-lg border border-slate-700 object-contain">
        </div>

        <button type="submit" class="w-full bg-gradient-to-r from-cyan-600 to-blue-600 hover:from-cyan-500 hover:to-blue-500 text-white font-bold py-3 rounded-xl text-sm shadow-lg">
          Submit Order for Admin Approval
        </button>
      </form>
    </div>
  </div>

  <!-- MODAL: SCREENSHOT VIEWER -->
  <div id="image-modal" class="fixed inset-0 z-50 hidden bg-black/85 flex items-center justify-center p-4" onclick="closeModal('image-modal')">
    <img id="full-screenshot-img" class="max-w-full max-h-[88vh] rounded-xl border border-slate-700 shadow-2xl">
  </div>

  <footer class="border-t border-slate-800/80 py-6 text-center text-xs text-slate-500">
    &copy; 2026 <strong class="text-slate-300">W4B Store</strong>. All rights reserved. Secure Gaming Vouchers via Easypaisa & JazzCash.
  </footer>

  <script>
    // ==================== SUPABASE CONFIG ====================
    const SUPABASE_URL =  "https://dukmocdneugxmvqkwasi.supabase.co";
    const SUPABASE_ANON_KEY = "sb_publishable_vHVLl1r4wRKU3CuARg8wUQ_UgybyJA-";
    const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    // ==================== ADMIN CREDENTIALS ====================
    const ADMIN_EMAIL = "chaudharyasadalii2005@gmail.com";
    const ADMIN_SECRET = "@Asad5670760566";

    const defaultProducts = [
      { id: 'p1', name: 'PUBG Mobile 60 UC', category: 'PUBG', price: 280, description: 'Instant Global Player ID Top-Up' },
      { id: 'p2', name: 'PUBG Mobile 325 UC', category: 'PUBG', price: 1380, description: '300 + 25 Bonus UC Global' },
      { id: 'p3', name: 'PUBG Mobile 660 UC', category: 'PUBG', price: 2750, description: '600 + 60 Bonus UC Global' },
      { id: 'p4', name: 'Free Fire 100 Diamonds', category: 'Free Fire', price: 260, description: 'Direct UID Top-Up' },
      { id: 'p5', name: 'Free Fire 520 Diamonds', category: 'Free Fire', price: 1290, description: 'Direct UID Top-Up' },
      { id: 'p6', name: 'Valorant 475 VP', category: 'Valorant', price: 1450, description: 'Digital Redeem Code' },
      { id: 'p7', name: 'Google Play $10 Gift Card', category: 'Gift Cards', price: 2950, description: 'US Region Digital Code' },
      { id: 'p8', name: 'Steam Wallet $5 Code', category: 'Gift Cards', price: 1500, description: 'Global Redeem Voucher' }
    ];

    const defaultPayments = {
      easypaisa: { title: 'Asad Ali', number: '0300-0000000' },
      jazzcash: { title: 'Asad Ali', number: '0301-0000000' }
    };

    if (!localStorage.getItem('w4b_users')) {
      localStorage.setItem('w4b_users', JSON.stringify([]));
    }

    let currentUser = JSON.parse(sessionStorage.getItem('w4b_session')) || null;
    let activeCategory = 'All';
    let compressedScreenshotBase64 = '';
    let cachedProducts = [];
    let cachedPayments = defaultPayments;

    const getUsers = () => JSON.parse(localStorage.getItem('w4b_users'));

    function showToast(msg, type = 'success') {
      const toast = document.getElementById('toast');
      const box = document.getElementById('toast-box');
      box.className = `px-5 py-3 rounded-xl shadow-2xl font-medium text-sm flex items-center gap-2.5 border ${
        type === 'error'
          ? 'bg-red-950 text-red-200 border-red-700'
          : 'bg-emerald-950 text-emerald-200 border-emerald-700'
      }`;
      box.innerHTML = `<i class="fas ${type === 'error' ? 'fa-exclamation-circle' : 'fa-check-circle'}"></i> <span>${msg}</span>`;
      toast.classList.remove('hidden');
      setTimeout(() => toast.classList.add('hidden'), 3200);
    }

    function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
    function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

    // ==================== CLOUD SYNC HELPERS ====================
    async function syncProductsFromCloud() {
      const { data, error } = await db.from('products').select('*').order('created_at', { ascending: true });
      if (error) {
        console.error(error);
        cachedProducts = defaultProducts;
        return;
      }
      if (!data || data.length === 0) {
        await db.from('products').upsert(defaultProducts);
        cachedProducts = defaultProducts;
      } else {
        cachedProducts = data;
      }
    }

    async function syncPaymentsFromCloud() {
      const { data, error } = await db.from('payments').select('*').eq('id', 1).single();
      if (!error && data) {
        cachedPayments = {
          easypaisa: { title: data.ep_title, number: data.ep_number },
          jazzcash: { title: data.jc_title, number: data.jc_number }
        };
      }
    }

    // ==================== NAV & VIEWS ====================
    function renderNav() {
      const nav = document.getElementById('nav-actions');
      if (!currentUser) {
        nav.innerHTML = `
          <button onclick="openAuthModal('login')" class="px-4 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white">Login</button>
          <button onclick="openAuthModal('register')" class="px-4 py-2 rounded-lg text-sm font-semibold bg-cyan-600 hover:bg-cyan-500 text-white shadow-lg shadow-cyan-500/20">
            <i class="fab fa-google mr-1.5"></i> Register Gmail
          </button>
        `;
      } else if (currentUser.role === 'admin') {
        nav.innerHTML = `
          <button onclick="switchView('store')" class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-slate-800 hover:bg-slate-700 text-slate-200">Storefront</button>
          <button onclick="switchView('admin')" class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-amber-600 hover:bg-amber-500 text-white">
            <i class="fas fa-shield-alt mr-1"></i> Admin Panel
          </button>
          <button onclick="logout()" class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-red-400 hover:bg-red-950/50">Logout</button>
        `;
      } else {
        nav.innerHTML = `
          <button onclick="switchView('orders')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-slate-800 hover:bg-slate-700 text-cyan-400">
            <i class="fas fa-receipt mr-1.5"></i> My Orders
          </button>
          <span class="hidden md:inline text-xs text-slate-400">${currentUser.email}</span>
          <button onclick="logout()" class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-red-400 hover:bg-red-950/50">Logout</button>
        `;
      }
    }

    async function switchView(viewName) {
      ['view-store', 'view-orders', 'view-admin'].forEach(v => document.getElementById(v).classList.add('hidden'));
      document.getElementById(`view-${viewName}`).classList.remove('hidden');

      if (viewName === 'store') {
        await syncProductsFromCloud();
        renderProducts();
      }
      if (viewName === 'orders') await renderClientOrders();
      if (viewName === 'admin') {
        if (!currentUser || currentUser.role !== 'admin') {
          switchView('store');
          return showToast('Unauthorized Access!', 'error');
        }
        await syncProductsFromCloud();
        await syncPaymentsFromCloud();
        await renderAdminOrders();
        renderAdminProducts();
        loadPaymentSettingsForm();
      }
    }

    // ==================== AUTH ====================
    function openAuthModal(mode) {
      switchAuthMode(mode);
      openModal('auth-modal');
    }

    function switchAuthMode(mode) {
      ['login', 'register', 'admin'].forEach(m => {
        document.getElementById(`form-${m}`).classList.add('hidden');
        document.getElementById(`auth-tab-${m}`).classList.remove('border-cyan-500', 'text-cyan-400');
        document.getElementById(`auth-tab-${m}`).classList.add('border-transparent');
      });
      document.getElementById(`form-${mode}`).classList.remove('hidden');
      if (mode !== 'admin') {
        document.getElementById(`auth-tab-${mode}`).classList.add('border-cyan-500', 'text-cyan-400');
      }
    }

    function handleClientRegister(e) {
      e.preventDefault();
      const name = document.getElementById('reg-name').value.trim();
      const email = document.getElementById('reg-email').value.trim().toLowerCase();
      const pass = document.getElementById('reg-pass').value;

      if (!email.endsWith('@gmail.com')) return showToast('Please use a valid @gmail.com address.', 'error');
      if (email === ADMIN_EMAIL) return showToast('This email is reserved for Administration.', 'error');

      const users = getUsers();
      if (users.some(u => u.email === email)) return showToast('Gmail already registered. Please login.', 'error');

      const newUser = { name, email, pass, role: 'client' };
      users.push(newUser);
      localStorage.setItem('w4b_users', JSON.stringify(users));

      currentUser = newUser;
      sessionStorage.setItem('w4b_session', JSON.stringify(currentUser));
      closeModal('auth-modal');
      renderNav();
      showToast(`Welcome to W4B Store, ${name}!`);
    }

    function handleClientLogin(e) {
      e.preventDefault();
      const email = document.getElementById('login-email').value.trim().toLowerCase();
      const pass = document.getElementById('login-pass').value;

      const user = getUsers().find(u => u.email === email && u.pass === pass);
      if (!user) return showToast('Invalid Gmail or Password.', 'error');

      currentUser = user;
      sessionStorage.setItem('w4b_session', JSON.stringify(currentUser));
      closeModal('auth-modal');
      renderNav();
      showToast(`Logged in as ${user.name}`);
    }

    function handleAdminLogin(e) {
      e.preventDefault();
      const email = document.getElementById('admin-email').value.trim().toLowerCase();
      const key = document.getElementById('admin-key').value;

      if (email === ADMIN_EMAIL && key === ADMIN_SECRET) {
        currentUser = { name: 'W4B Admin', email: ADMIN_EMAIL, role: 'admin' };
        sessionStorage.setItem('w4b_session', JSON.stringify(currentUser));
        closeModal('auth-modal');
        renderNav();
        switchView('admin');
        showToast('Admin Access Granted!');
      } else {
        showToast('Invalid Admin Gmail or Secret Key!', 'error');
      }
    }

    function logout() {
      currentUser = null;
      sessionStorage.removeItem('w4b_session');
      renderNav();
      switchView('store');
      showToast('Logged out successfully.');
    }

    // ==================== STOREFRONT ====================
    function filterCategory(cat) {
      activeCategory = cat;
      document.querySelectorAll('.cat-btn').forEach(btn => {
        btn.className = btn.innerText.includes(cat) || (cat === 'All' && btn.innerText === 'All')
          ? 'cat-btn active px-4 py-1.5 rounded-lg text-sm font-medium bg-cyan-600 text-white'
          : 'cat-btn px-4 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-slate-300 hover:bg-slate-700';
      });
      renderProducts();
    }

    function renderProducts() {
      const grid = document.getElementById('products-grid');
      const query = document.getElementById('search-input').value.toLowerCase();
      const products = cachedProducts.filter(p => {
        const matchCat = activeCategory === 'All' || p.category === activeCategory;
        const matchSearch = p.name.toLowerCase().includes(query) || (p.description || '').toLowerCase().includes(query);
        return matchCat && matchSearch;
      });

      if (products.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-center py-12 text-slate-500">No vouchers found.</div>`;
        return;
      }

      grid.innerHTML = products.map(p => `
        <div class="glass rounded-2xl p-5 flex flex-col justify-between transition duration-200 card-hover">
          <div class="space-y-2.5">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-cyan-500/10 text-cyan-400 border border-cyan-500/20">
                ${p.category}
              </span>
              <i class="fas fa-bolt text-amber-400 text-xs" title="Fast Delivery"></i>
            </div>
            <h3 class="font-bold text-lg text-white">${p.name}</h3>
            <p class="text-xs text-slate-400">${p.description}</p>
          </div>
          <div class="mt-5 pt-4 border-t border-slate-800/80 flex items-center justify-between">
            <div>
              <span class="text-xs text-slate-400 block">Price</span>
              <span class="text-lg font-extrabold text-emerald-400">Rs. ${Number(p.price).toLocaleString()}</span>
            </div>
            <button onclick="openCheckout('${p.id}')" class="px-4 py-2 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-bold transition shadow-md">
              Buy Now
            </button>
          </div>
        </div>
      `).join('');
    }

    // ==================== CHECKOUT & ORDERS ====================
    async function openCheckout(prodId) {
      if (!currentUser) {
        openAuthModal('login');
        return showToast('Please register or login with Gmail to purchase.', 'error');
      }
      if (currentUser.role === 'admin') {
        return showToast('Admin cannot place client orders.', 'error');
      }

      const prod = cachedProducts.find(p => p.id === prodId);
      if (!prod) return;

      await syncPaymentsFromCloud();

      document.getElementById('checkout-prod-id').value = prod.id;
      document.getElementById('checkout-prod-name').innerText = prod.name;
      document.getElementById('checkout-prod-price').innerText = `Total Payable: Rs. ${Number(prod.price).toLocaleString()}`;
      document.getElementById('order-player-id').value = '';
      document.getElementById('order-tid').value = '';
      document.getElementById('order-screenshot').value = '';
      document.getElementById('screenshot-preview').classList.add('hidden');
      compressedScreenshotBase64 = '';

      updateCheckoutPaymentBox();
      openModal('checkout-modal');
    }

    function updateCheckoutPaymentBox() {
      const method = document.querySelector('input[name="pay_method"]:checked').value;
      const acc = method === 'Easypaisa' ? cachedPayments.easypaisa : cachedPayments.jazzcash;
      const colorClass = method === 'Easypaisa' ? 'text-emerald-400' : 'text-red-400';

      document.getElementById('payment-details-box').innerHTML = `
        <div class="flex justify-between items-center">
          <span class="text-xs text-slate-400">Send Payment to (${method}):</span>
          <span class="text-xs font-bold ${colorClass}">${method}</span>
        </div>
        <div class="flex justify-between items-center pt-1">
          <div>
            <p class="text-xs text-slate-400">Account Title: <strong class="text-white">${acc.title}</strong></p>
            <p class="text-sm font-extrabold text-white mt-0.5">${acc.number}</p>
          </div>
          <button type="button" onclick="copyText('${acc.number}')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-cyan-400 font-semibold">
            <i class="fas fa-copy mr-1"></i> Copy
          </button>
        </div>
      `;
    }

    function copyText(text) {
      navigator.clipboard.writeText(text);
      showToast('Account number copied!');
    }

    function previewScreenshot(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        const img = new Image();
        img.onload = function() {
          const canvas = document.createElement('canvas');
          const maxW = 550;
          const scale = Math.min(1, maxW / img.width);
          canvas.width = img.width * scale;
          canvas.height = img.height * scale;
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          compressedScreenshotBase64 = canvas.toDataURL('image/jpeg', 0.65);

          const prev = document.getElementById('screenshot-preview');
          prev.src = compressedScreenshotBase64;
          prev.classList.remove('hidden');
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    async function submitOrder(e) {
      e.preventDefault();
      if (!compressedScreenshotBase64) return showToast('Please upload a payment screenshot.', 'error');

      const prodId = document.getElementById('checkout-prod-id').value;
      const prod = cachedProducts.find(p => p.id === prodId);
      const playerId = document.getElementById('order-player-id').value.trim();
      const method = document.querySelector('input[name="pay_method"]:checked').value;
      const tid = document.getElementById('order-tid').value.trim();

      const newOrder = {
        id: 'ORD-' + Date.now().toString().slice(-6),
        user_email: currentUser.email,
        user_name: currentUser.name,
        product_name: prod.name,
        price: Number(prod.price),
        player_id: playerId,
        method,
        tid,
        screenshot: compressedScreenshotBase64,
        status: 'Pending',
        admin_note: '',
        created_at: new Date().toLocaleString()
      };

      const { error } = await db.from('orders').insert([newOrder]);
      if (error) {
        console.error(error);
        return showToast('Order submit nahi ho saka. Supabase setup check karein.', 'error');
      }

      closeModal('checkout-modal');
      showToast('Order submitted! Waiting for Admin confirmation.');
      switchView('orders');
    }

    async function renderClientOrders() {
      const list = document.getElementById('client-orders-list');
      list.innerHTML = `<div class="glass p-6 rounded-xl text-center text-slate-400">Loading orders...</div>`;

      const { data: orders, error } = await db
        .from('orders')
        .select('*')
        .eq('user_email', currentUser.email);

      if (error || !orders || orders.length === 0) {
        list.innerHTML = `<div class="glass p-8 rounded-xl text-center text-slate-400">You have not placed any orders yet.</div>`;
        return;
      }

      list.innerHTML = orders.map(o => {
        const statusBadge = o.status === 'Authorized'
          ? '<span class="px-3 py-1 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30">Authorized / Completed</span>'
          : o.status === 'Rejected'
          ? '<span class="px-3 py-1 rounded-full text-xs font-bold bg-red-500/20 text-red-400 border border-red-500/30">Rejected</span>'
          : '<span class="px-3 py-1 rounded-full text-xs font-bold bg-amber-500/20 text-amber-400 border border-amber-500/30">Pending Verification</span>';

        return `
          <div class="glass p-5 rounded-xl flex flex-col sm:flex-row justify-between gap-4">
            <div class="space-y-1.5">
              <div class="flex items-center gap-2.5">
                <span class="font-mono text-xs text-slate-400">#${o.id}</span>
                ${statusBadge}
              </div>
              <h4 class="font-bold text-lg text-white">${o.product_name} <span class="text-emerald-400 text-sm">(Rs. ${o.price})</span></h4>
              <p class="text-xs text-slate-400">Player ID: <strong class="text-slate-200">${o.player_id}</strong> • Method: <strong class="text-slate-200">${o.method}</strong> (TID: ${o.tid})</p>
              <p class="text-xs text-slate-500">${o.created_at}</p>
              ${o.admin_note ? `<div class="mt-2 p-2.5 rounded-lg bg-cyan-950/40 border border-cyan-800/50 text-xs text-cyan-300"><strong>Admin Note / Code:</strong> ${o.admin_note}</div>` : ''}
            </div>
            <div class="flex sm:flex-col items-center justify-end gap-2">
              <button onclick="viewImage('${o.screenshot}')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-300">
                <i class="fas fa-image mr-1"></i> View Receipt
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function viewImage(src) {
      document.getElementById('full-screenshot-img').src = src;
      openModal('image-modal');
    }

    // ==================== ADMIN ====================
    function switchAdminTab(tab) {
      ['orders', 'products', 'payments'].forEach(t => {
        document.getElementById(`admin-tab-${t}`).classList.add('hidden');
        document.getElementById(`tab-btn-${t}`).className = 'px-4 py-2 rounded-lg text-sm font-semibold bg-slate-800 text-slate-300';
      });
      document.getElementById(`admin-tab-${tab}`).classList.remove('hidden');
      document.getElementById(`tab-btn-${tab}`).className = 'px-4 py-2 rounded-lg text-sm font-semibold bg-cyan-600 text-white';
    }

    async function renderAdminOrders() {
      const list = document.getElementById('admin-orders-list');
      list.innerHTML = `<div class="glass p-6 rounded-xl text-center text-slate-400">Loading customer orders...</div>`;

      const { data: orders, error } = await db.from('orders').select('*');
      if (error || !orders) {
        list.innerHTML = `<div class="glass p-8 rounded-xl text-center text-slate-400">No customer orders yet.</div>`;
        return;
      }

      const pendingCount = orders.filter(o => o.status === 'Pending').length;
      document.getElementById('pending-count-badge').innerText = `${pendingCount} Pending Orders`;

      if (orders.length === 0) {
        list.innerHTML = `<div class="glass p-8 rounded-xl text-center text-slate-400">No customer orders yet.</div>`;
        return;
      }

      list.innerHTML = orders.map(o => `
        <div class="glass p-5 rounded-xl flex flex-col lg:flex-row justify-between gap-4 border-l-4 ${
          o.status === 'Authorized' ? 'border-l-emerald-500' : o.status === 'Rejected' ? 'border-l-red-500' : 'border-l-amber-500'
        }">
          <div class="space-y-1.5">
            <div class="flex flex-wrap items-center gap-2">
              <span class="font-mono text-xs bg-slate-800 px-2 py-0.5 rounded text-slate-300">#${o.id}</span>
              <span class="text-xs font-bold ${o.status === 'Authorized' ? 'text-emerald-400' : o.status === 'Rejected' ? 'text-red-400' : 'text-amber-400'}">${o.status.toUpperCase()}</span>
              <span class="text-xs text-slate-500">• ${o.created_at}</span>
            </div>
            <h4 class="font-bold text-white text-base">${o.product_name} — <span class="text-emerald-400">Rs. ${o.price}</span></h4>
            <p class="text-xs text-slate-300">Client: <strong>${o.user_name}</strong> (${o.user_email})</p>
            <p class="text-xs text-slate-300">Player ID: <span class="text-cyan-400 font-semibold">${o.player_id}</span> | Payment: <strong>${o.method}</strong> | TID: <span class="font-mono text-amber-300">${o.tid}</span></p>
            ${o.admin_note ? `<p class="text-xs text-cyan-400">Note: ${o.admin_note}</p>` : ''}
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <button onclick="viewImage('${o.screenshot}')" class="px-3 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-semibold text-white">
              <i class="fas fa-eye mr-1"></i> Screenshot
            </button>
            ${o.status === 'Pending' ? `
              <button onclick="authorizeOrder('${o.id}', 'Authorized')" class="px-3.5 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-xs font-bold text-white">
                <i class="fas fa-check mr-1"></i> Authorize
              </button>
              <button onclick="authorizeOrder('${o.id}', 'Rejected')" class="px-3.5 py-2 rounded-lg bg-red-600 hover:bg-red-500 text-xs font-bold text-white">
                <i class="fas fa-times mr-1"></i> Reject
              </button>
            ` : ''}
          </div>
        </div>
      `).join('');
    }

    async function authorizeOrder(orderId, newStatus) {
      const note = prompt(
        newStatus === 'Authorized'
          ? 'Enter Redeem Code or confirmation note for client (optional):'
          : 'Enter reason for rejection (optional):'
      ) || '';

      const { error } = await db
        .from('orders')
        .update({ status: newStatus, admin_note: note })
        .eq('id', orderId);

      if (error) return showToast('Status update nahi ho saka.', 'error');

      await renderAdminOrders();
      showToast(`Order #${orderId} marked as ${newStatus}`);
    }

    function renderAdminProducts() {
      const tbody = document.getElementById('admin-products-table');
      tbody.innerHTML = cachedProducts.map(p => `
        <tr class="hover:bg-slate-900/50">
          <td class="p-4 font-semibold text-white">${p.name}</td>
          <td class="p-4 text-slate-400">${p.category}</td>
          <td class="p-4 font-bold text-emerald-400">Rs. ${p.price}</td>
          <td class="p-4 text-slate-400 text-xs">${p.description}</td>
          <td class="p-4 text-right space-x-2">
            <button onclick="editProduct('${p.id}')" class="px-2.5 py-1 rounded bg-cyan-600/20 text-cyan-400 hover:bg-cyan-600 hover:text-white text-xs">Edit</button>
            <button onclick="deleteProduct('${p.id}')" class="px-2.5 py-1 rounded bg-red-600/20 text-red-400 hover:bg-red-600 hover:text-white text-xs">Delete</button>
          </td>
        </tr>
      `).join('');
    }

    async function saveProduct(e) {
      e.preventDefault();
      const id = document.getElementById('edit-prod-id').value;
      const name = document.getElementById('prod-name').value.trim();
      const category = document.getElementById('prod-cat').value;
      const price = Number(document.getElementById('prod-price').value);
      const description = document.getElementById('prod-desc').value.trim();

      const item = { id: id || ('p' + Date.now()), name, category, price, description };
      const { error } = await db.from('products').upsert([item]);
      if (error) return showToast('Voucher save nahi ho saka.', 'error');

      showToast(id ? 'Voucher updated!' : 'New voucher added!');
      resetProductForm();
      await syncProductsFromCloud();
      renderAdminProducts();
      renderProducts();
    }

    function editProduct(id) {
      const p = cachedProducts.find(item => item.id === id);
      if (!p) return;
      document.getElementById('edit-prod-id').value = p.id;
      document.getElementById('prod-name').value = p.name;
      document.getElementById('prod-cat').value = p.category;
      document.getElementById('prod-price').value = p.price;
      document.getElementById('prod-desc').value = p.description;
      document.getElementById('prod-form-title').innerText = 'Edit Voucher';
      document.getElementById('cancel-edit-btn').classList.remove('hidden');
    }

    function resetProductForm() {
      document.getElementById('edit-prod-id').value = '';
      document.getElementById('prod-name').value = '';
      document.getElementById('prod-price').value = '';
      document.getElementById('prod-desc').value = '';
      document.getElementById('prod-form-title').innerText = 'Add New Gaming Voucher';
      document.getElementById('cancel-edit-btn').classList.add('hidden');
    }

    async function deleteProduct(id) {
      if (!confirm('Delete this voucher?')) return;
      const { error } = await db.from('products').delete().eq('id', id);
      if (error) return showToast('Delete nahi ho saka.', 'error');

      await syncProductsFromCloud();
      renderAdminProducts();
      renderProducts();
      showToast('Voucher deleted.');
    }

    function loadPaymentSettingsForm() {
      document.getElementById('ep-title').value = cachedPayments.easypaisa.title;
      document.getElementById('ep-number').value = cachedPayments.easypaisa.number;
      document.getElementById('jc-title').value = cachedPayments.jazzcash.title;
      document.getElementById('jc-number').value = cachedPayments.jazzcash.number;
    }

    async function savePaymentSettings(e) {
      e.preventDefault();
      const updatedRow = {
        id: 1,
        ep_title: document.getElementById('ep-title').value.trim(),
        ep_number: document.getElementById('ep-number').value.trim(),
        jc_title: document.getElementById('jc-title').value.trim(),
        jc_number: document.getElementById('jc-number').value.trim()
      };

      const { error } = await db.from('payments').upsert([updatedRow]);
      if (error) return showToast('Payment settings save nahi huin.', 'error');

      await syncPaymentsFromCloud();
      showToast('Easypaisa & JazzCash)
