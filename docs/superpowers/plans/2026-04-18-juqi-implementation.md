# 聚栖 JuQi Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a fully functional single-file HTML demo of the JuQi AI Business Travel Hotel Platform with 15 pages, hash routing, embedded mock data, and complete user flows for three roles (employee, enterprise admin, hotel admin).

**Architecture:** Single HTML file SPA using hash-based routing. All CSS in a `<style>` block, all JS in a `<script>` block, all mock data as JS objects. The app renders pages dynamically into a `<div id="app">` container. A global `state` object tracks current user, role, and session data. Each page is a render function that returns an HTML string.

**Tech Stack:** Pure HTML5 + CSS3 + vanilla JavaScript (ES6+). No frameworks, no build tools, no external dependencies. Double-click to run.

**Design Spec:** `docs/superpowers/specs/2026-04-18-juqi-hotel-platform-design.md`

---

## File Structure

This project produces a single file:

- **Create:** `index.html` — the entire application (~4000-5000 lines)

The file is organized into clearly marked sections using comment banners:

```
<!-- ========== HTML ========== -->
<div id="app"></div>

<style>
/* ===== RESET & BASE ===== */
/* ===== LAYOUT: Header, Sidebar, Content ===== */
/* ===== COMPONENTS: Cards, Tables, Charts, Tags, Forms ===== */
/* ===== PAGE-SPECIFIC STYLES ===== */
</style>

<script>
// ===== MOCK DATA =====
// ===== STATE MANAGEMENT =====
// ===== ROUTER =====
// ===== SHARED COMPONENTS =====
// ===== PAGE RENDERERS: Public =====
// ===== PAGE RENDERERS: Employee =====
// ===== PAGE RENDERERS: Enterprise Admin =====
// ===== PAGE RENDERERS: Hotel Admin =====
// ===== EVENT HANDLERS =====
// ===== INIT =====
</script>
```

---

## Task 1: Foundation — HTML Skeleton, CSS Base, Router, State

**Files:**
- Create: `index.html`

This task creates the runnable shell: open the file, see a blank page with working route transitions.

- [ ] **Step 1: Create `index.html` with HTML skeleton and CSS reset/base**

Create `index.html` with the full CSS foundation. This includes:
- HTML5 doctype, meta charset, viewport, title
- CSS reset (box-sizing, margin/padding reset)
- CSS custom properties for all design tokens (colors, fonts, spacing)
- Base typography styles
- Layout classes: `.page`, `.header`, `.sidebar`, `.main-content`, `.card`, `.btn`
- Component classes: `.tag`, `.badge`, `.stat-card`, `.table`, `.form-group`, `.input`, `.tab-bar`, `.tab`
- Chart helpers: `.bar-chart`, `.progress-bar`
- Responsive considerations
- The `<div id="app"></div>` container
- Empty `<script>` block

The CSS should define all design tokens as custom properties:

```css
:root {
  --primary: #0086f6;
  --green: #00b386;
  --orange: #ff6913;
  --red: #ff4444;
  --purple: #9b59b6;
  --gold: #ffc107;
  --bg: #f5f7fa;
  --card-bg: #ffffff;
  --text-primary: #333;
  --text-secondary: #666;
  --text-muted: #999;
  --border: #e8e8e8;
  --font-cn: 'PingFang SC', 'Microsoft YaHei', sans-serif;
  --font-num: 'DIN Alternate', 'Helvetica Neue', Arial, sans-serif;
  --radius: 8px;
  --shadow: 0 2px 8px rgba(0,0,0,0.08);
}
```

- [ ] **Step 2: Add state management and hash router**

Inside the `<script>` block, add:

```javascript
// ===== STATE MANAGEMENT =====
const state = {
  currentUser: null,  // { id, name, role, company/hotel }
  currentRoute: '/',
  bookingDraft: null, // temp booking data between pages
  orders: [],         // dynamically created orders
  notifications: [],
};

function setState(updates) {
  Object.assign(state, updates);
}

function isLoggedIn() {
  return state.currentUser !== null;
}

function requireLogin(role) {
  if (!isLoggedIn() || (role && state.currentUser.role !== role)) {
    navigate('/login');
    return false;
  }
  return true;
}

// ===== ROUTER =====
const routes = {};

function registerRoute(path, renderFn) {
  routes[path] = renderFn;
}

function navigate(path) {
  window.location.hash = '#' + path;
}

function getCurrentPath() {
  return window.location.hash.slice(1) || '/';
}

function matchRoute(path) {
  // Exact match first
  if (routes[path]) return { handler: routes[path], params: {} };

  // Pattern match (e.g., /hotel/:id)
  for (const pattern of Object.keys(routes)) {
    const paramNames = [];
    const regexStr = pattern.replace(/:(\w+)/g, (_, name) => {
      paramNames.push(name);
      return '([^/]+)';
    });
    const match = path.match(new RegExp('^' + regexStr + '$'));
    if (match) {
      const params = {};
      paramNames.forEach((name, i) => params[name] = match[i + 1]);
      return { handler: routes[pattern], params };
    }
  }
  return null;
}

function render() {
  const path = getCurrentPath();
  state.currentRoute = path;
  const match = matchRoute(path);
  const app = document.getElementById('app');
  if (match) {
    app.innerHTML = match.handler(match.params);
    bindEvents();
    window.scrollTo(0, 0);
  } else {
    app.innerHTML = renderNotFound();
  }
}

function renderNotFound() {
  return `<div style="text-align:center;padding:100px 20px;">
    <h1 style="font-size:48px;color:var(--primary);">404</h1>
    <p style="color:var(--text-muted);margin-top:12px;">页面未找到</p>
    <a href="#/" class="btn btn-primary" style="margin-top:24px;display:inline-block;">返回首页</a>
  </div>`;
}

// Global event binding — called after each render
function bindEvents() {
  // Delegated click handler for data-action elements
  document.getElementById('app').onclick = function(e) {
    const actionEl = e.target.closest('[data-action]');
    if (actionEl) {
      e.preventDefault();
      const action = actionEl.dataset.action;
      const handler = eventHandlers[action];
      if (handler) handler(actionEl, e);
    }
  };
}

const eventHandlers = {};

function registerHandler(name, fn) {
  eventHandlers[name] = fn;
}

window.addEventListener('hashchange', render);
window.addEventListener('DOMContentLoaded', render);
```

- [ ] **Step 3: Add a placeholder home route and verify**

```javascript
registerRoute('/', () => {
  return '<div style="text-align:center;padding:100px;"><h1>聚栖 JuQi</h1><p>Loading...</p></div>';
});
```

Open `index.html` in a browser. Verify:
- The page shows "聚栖 JuQi" centered text
- Typing `#/login` in the URL shows the 404 page
- Going back to `#/` shows the home text

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add foundation — HTML skeleton, CSS base, hash router, state management"
```

---

## Task 2: Mock Data

**Files:**
- Modify: `index.html` (add mock data objects in the `<script>` block before the state management section)

All mock data the application needs. This is the single source of truth for the entire demo.

- [ ] **Step 1: Add hotel mock data**

Add 10 hotels with complete data. Each hotel has: id, name, nameEn, star (3-5), city, district, address, distanceFromCenter, rating (4.0-4.9), reviewCount, tags (array), image gradient colors (for CSS placeholders), rooms (array of room types), facilities (array), reviews (array), isFlashSale (boolean), flashSaleDiscount (0.8), flashSaleExpiry (ISO timestamp).

Each room type has: id, name, area (m²), bedType, maxGuests, originalPrice, basePrice (hotel's base for AI pricing), breakfast (boolean), cancellable (boolean).

Hotels should span Shanghai, Beijing, Shenzhen, Hangzhou, Chengdu — cities that make sense for business travel. Include a mix of international brands (仿) and local boutique hotels.

Example structure for one hotel:

```javascript
const HOTELS = [
  {
    id: 'h1',
    name: '上海外滩华尔道夫酒店',
    star: 5,
    city: '上海',
    district: '外滩/陆家嘴',
    address: '上海市黄浦区中山东一路2号',
    distanceFromCenter: '0.5km',
    rating: 4.8,
    reviewCount: 3256,
    tags: ['免费取消', '含早餐', '行政酒廊'],
    gradient: ['#667eea', '#764ba2'],
    rooms: [
      { id: 'h1r1', name: '豪华大床房', area: 45, bedType: '大床', maxGuests: 2, originalPrice: 2800, basePrice: 1800, breakfast: true, cancellable: true },
      { id: 'h1r2', name: '外滩景观套房', area: 68, bedType: '大床', maxGuests: 2, originalPrice: 4500, basePrice: 3000, breakfast: true, cancellable: true },
      { id: 'h1r3', name: '商务双床房', area: 42, bedType: '双床', maxGuests: 2, originalPrice: 2600, basePrice: 1700, breakfast: false, cancellable: true },
    ],
    facilities: ['WiFi', '健身房', '游泳池', '商务中心', '餐厅', '洗衣服务', '礼宾服务', '会议室'],
    reviews: [
      { user: '张先生', date: '2026-03-15', rating: 5, text: '商务出差首选，服务一流，位置绝佳' },
      { user: '李女士', date: '2026-03-02', rating: 4, text: '房间很大，早餐丰富，就是价格偏贵' },
    ],
    isFlashSale: false,
    flashSaleDiscount: 1,
    flashSaleExpiry: null,
  },
  // ... 9 more hotels following the same structure
];
```

Include all 10 hotels with varied data. Make 2 of the 10 hotels have `isFlashSale: true` with `flashSaleDiscount: 0.8` and a future `flashSaleExpiry` timestamp.

- [ ] **Step 2: Add enterprise and user mock data**

```javascript
const ENTERPRISES = [
  {
    id: 'e1',
    name: '华为技术有限公司',
    industry: '科技/通信',
    size: '10000+',
    monthlyNights: 156,
    nightsTrend: 0.23,  // +23%
    totalBudget: 12000000,  // annual hotel budget estimate
    walletShare: 0.18,  // 18% captured by our hotel
    signDate: '2025-06-15',
    policy: {
      tier1: { employee: 500, manager: 800, director: 1200, vp: 2000 }, // 一线城市
      tier2: { employee: 400, manager: 600, director: 900, vp: 1500 },  // 二线
      tier3: { employee: 300, manager: 500, director: 700, vp: 1200 },  // 其他
      savingsSharePercent: 30,
      approver: '王建国',
    },
    departments: [
      { name: '研发部', monthlySpend: 85000, bookings: 42 },
      { name: '销售部', monthlySpend: 62000, bookings: 35 },
      { name: '市场部', monthlySpend: 38000, bookings: 18 },
      { name: '人力资源部', monthlySpend: 15000, bookings: 8 },
    ],
    riskLevel: 'low',
  },
  // ... 2 more enterprises: 字节跳动 (medium risk, declining), 蔚来汽车 (low risk, growing)
];

const USERS = {
  employee: { id: 'u1', name: '陈明', role: 'employee', title: '高级工程师', level: 'employee', enterpriseId: 'e1', enterprise: '华为技术有限公司', department: '研发部', phone: '138****1234', points: 2360 },
  admin: { id: 'u2', name: '王建国', role: 'admin', title: '行政总监', level: 'director', enterpriseId: 'e1', enterprise: '华为技术有限公司', department: '行政部', phone: '139****5678', points: 0 },
  hotel: { id: 'u3', name: '赵经理', role: 'hotel', title: '收益经理', hotelId: 'h1', hotel: '上海外滩华尔道夫酒店', phone: '137****9012' },
};
```

Include all 3 enterprises with complete data (departments, policy, etc.).

- [ ] **Step 3: Add order, compass, and pricing mock data**

```javascript
// Pre-existing orders
const ORDERS = [
  { id: 'ORD20260401001', hotelId: 'h1', roomId: 'h1r1', userId: 'u1', hotelName: '上海外滩华尔道夫酒店', roomName: '豪华大床房', checkin: '2026-04-20', checkout: '2026-04-21', originalPrice: 2800, finalPrice: 1960, status: 'confirmed', guestName: '陈明', guestPhone: '138****1234', createdAt: '2026-04-15T10:30:00', isCompliant: true, savings: 840 },
  // ... 8-10 more orders across different statuses: confirmed, completed, cancelled, pending_approval
];

// AI Revenue Compass data (for hotel admin)
const COMPASS_DATA = {
  enterpriseProduction: [
    { enterpriseId: 'e1', name: '华为技术有限公司', monthlyNights: 156, revenue: 280000, trend: 0.23, avgRate: 1795 },
    { enterpriseId: 'e2', name: '字节跳动', monthlyNights: 89, revenue: 142000, trend: -0.12, avgRate: 1596 },
    { enterpriseId: 'e3', name: '蔚来汽车', monthlyNights: 42, revenue: 71000, trend: 0.08, avgRate: 1690 },
    { enterpriseId: 'e4', name: '小红书', monthlyNights: 35, revenue: 56000, trend: 0.15, avgRate: 1600 },
    { enterpriseId: 'e5', name: '携程集团', monthlyNights: 28, revenue: 44800, trend: -0.05, avgRate: 1600 },
  ],
  priceHealth: [
    { name: '华为技术有限公司', discount: 0.70, profitMargin: 0.32, status: 'healthy' },
    { name: '字节跳动', discount: 0.75, profitMargin: 0.25, status: 'healthy' },
    { name: '蔚来汽车', discount: 0.72, profitMargin: 0.28, status: 'healthy' },
    { name: '小红书', discount: 0.65, profitMargin: 0.08, status: 'warning' },
    { name: '某初创企业', discount: 0.60, profitMargin: -0.02, status: 'danger' },
  ],
  churnAlerts: [
    { name: '字节跳动', riskLevel: 'high', reason: '连续2月产量下降，本月预订量较峰值-45%', suggestion: '主动联系差旅负责人，提供Q4专属优惠方案', monthlyTrend: [-0.05, -0.08, -0.12] },
    { name: '携程集团', riskLevel: 'medium', reason: '本月产量较上月下降15%，可能切换供应商', suggestion: '了解需求变化，适当调整协议价策略', monthlyTrend: [0.02, -0.03, -0.05] },
  ],
  walletShare: [
    { name: '华为技术有限公司', totalBudget: 12000000, captured: 2160000, share: 0.18 },
    { name: '字节跳动', totalBudget: 8000000, captured: 1280000, share: 0.16 },
    { name: '蔚来汽车', totalBudget: 5000000, captured: 600000, share: 0.12 },
  ],
  demandForecast: [
    { period: '本周', change: 0.35, drivers: ['世界人工智能大会 (4/20-22)', '多家科技企业季末冲刺'], suggestion: '提前3天向协议企业推送保留房服务' },
    { period: '下周', change: 0.10, drivers: ['展会结束回落', '常规商务差旅'], suggestion: '维持正常定价策略' },
    { period: '月底', change: -0.15, drivers: ['五一假期前夕商旅减少'], suggestion: '提前释放尾房到闪购池' },
  ],
  healthScore: {
    overall: 78,
    dimensions: { revenue: 82, diversity: 65, retention: 75, growth: 80, pricing: 85, marketShare: 70 },
    cityRank: 3,
    cityTotal: 27,
  },
};

// Monthly trend data for charts (last 6 months)
const MONTHLY_TRENDS = {
  hotelRevenue: [320000, 285000, 350000, 410000, 380000, 450000],
  hotelNights: [180, 162, 198, 230, 215, 256],
  enterpriseSpend: [180000, 195000, 175000, 210000, 200000, 220000],
  months: ['11月', '12月', '1月', '2月', '3月', '4月'],
};

// Loyalty pricing tiers
const LOYALTY_TIERS = [
  { minNights: 0, discount: 0.85, label: '新企业' },
  { minNights: 10, discount: 0.80, label: '铜牌' },
  { minNights: 20, discount: 0.75, label: '银牌' },
  { minNights: 50, discount: 0.65, label: '金牌' },
  { minNights: 100, discount: 0.60, label: '钻石' },
];
```

Include all order records (at least 10 with varied statuses) and complete compass data.

- [ ] **Step 4: Add AI pricing helper function**

```javascript
function calculateAIPrice(originalPrice, basePrice, enterprise) {
  if (!enterprise) return originalPrice;
  const nights = enterprise.monthlyNights || 0;
  let tier = LOYALTY_TIERS[0];
  for (const t of LOYALTY_TIERS) {
    if (nights >= t.minNights) tier = t;
  }
  return Math.round(basePrice * tier.discount);
}

function getLoyaltyTier(monthlyNights) {
  let tier = LOYALTY_TIERS[0];
  for (const t of LOYALTY_TIERS) {
    if (monthlyNights >= t.minNights) tier = t;
  }
  return tier;
}

function getEnterprise(id) {
  return ENTERPRISES.find(e => e.id === id);
}

function getHotel(id) {
  return HOTELS.find(h => h.id === id);
}

function getCityTier(city) {
  const tier1 = ['上海', '北京', '深圳', '广州'];
  const tier2 = ['杭州', '成都', '南京', '武汉', '苏州'];
  if (tier1.includes(city)) return 'tier1';
  if (tier2.includes(city)) return 'tier2';
  return 'tier3';
}

function getTravelStandard(enterprise, level, city) {
  const tier = getCityTier(city);
  return enterprise.policy[tier][level] || 500;
}
```

- [ ] **Step 5: Verify data loads without errors**

Open `index.html` in browser. Open DevTools console. Type `HOTELS.length` — should return `10`. Type `USERS.employee.name` — should return `'陈明'`. No console errors.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add complete mock data — hotels, enterprises, users, orders, compass, pricing"
```

---

## Task 3: Shared Components

**Files:**
- Modify: `index.html` (add shared component functions in `<script>`)

Reusable HTML-generating functions used across multiple pages.

- [ ] **Step 1: Add header component**

```javascript
// ===== SHARED COMPONENTS =====

function renderHeader() {
  const user = state.currentUser;
  if (!user) {
    // Public header
    return `<header class="header">
      <div class="header-inner">
        <a href="#/" class="logo">聚栖 <span class="logo-sub">JuQi</span></a>
        <nav class="header-nav">
          <a href="#/" class="nav-link">首页</a>
          <a href="#/login" class="btn btn-primary btn-sm">登录</a>
          <a href="#/register" class="btn btn-outline btn-sm">注册</a>
        </nav>
      </div>
    </header>`;
  }

  // Role-specific navigation
  const navMap = {
    employee: [
      { path: '/hotels', label: '搜索酒店' },
      { path: '/orders', label: '我的订单' },
    ],
    admin: [
      { path: '/admin', label: '工作台' },
      { path: '/admin/policy', label: '差旅政策' },
      { path: '/admin/approval', label: '审批中心' },
      { path: '/admin/reports', label: '差旅报表' },
    ],
    hotel: [
      { path: '/hotel-admin', label: '工作台' },
      { path: '/hotel-admin/compass', label: '收益罗盘' },
      { path: '/hotel-admin/rooms', label: '房型管理' },
      { path: '/hotel-admin/clients', label: '企业客户' },
    ],
  };

  const links = (navMap[user.role] || []).map(l =>
    `<a href="#${l.path}" class="nav-link ${state.currentRoute === l.path ? 'active' : ''}">${l.label}</a>`
  ).join('');

  const roleLabel = { employee: '员工', admin: '企业管理', hotel: '酒店' }[user.role];

  return `<header class="header">
    <div class="header-inner">
      <a href="#/" class="logo">聚栖 <span class="logo-sub">JuQi</span></a>
      <nav class="header-nav">${links}</nav>
      <div class="header-user">
        <span class="role-badge role-${user.role}">${roleLabel}</span>
        <span class="user-name">${user.name}</span>
        <a href="#" data-action="logout" class="nav-link">退出</a>
      </div>
    </div>
  </header>`;
}
```

- [ ] **Step 2: Add stat cards, bar chart, table, tag, and toast components**

```javascript
function renderStatCards(cards) {
  // cards: [{ label, value, unit, color, subtext }]
  return `<div class="stat-cards">${cards.map(c => `
    <div class="stat-card">
      <div class="stat-label">${c.label}</div>
      <div class="stat-value" style="color:${c.color || 'var(--primary)'}">${c.value}<span class="stat-unit">${c.unit || ''}</span></div>
      ${c.subtext ? `<div class="stat-sub">${c.subtext}</div>` : ''}
    </div>`).join('')}</div>`;
}

function renderBarChart(data, labels, maxVal, color) {
  // Simple CSS bar chart
  maxVal = maxVal || Math.max(...data);
  return `<div class="bar-chart">${data.map((v, i) => `
    <div class="bar-col">
      <div class="bar-value">${v >= 10000 ? (v/10000).toFixed(1)+'万' : v}</div>
      <div class="bar" style="height:${(v/maxVal)*120}px;background:${color || 'var(--primary)'}"></div>
      <div class="bar-label">${labels[i]}</div>
    </div>`).join('')}</div>`;
}

function renderProgressBar(value, max, color) {
  const pct = Math.round((value / max) * 100);
  return `<div class="progress-wrap">
    <div class="progress-bar" style="width:${pct}%;background:${color || 'var(--primary)'}"></div>
    <span class="progress-text">${pct}%</span>
  </div>`;
}

function renderTable(headers, rows, options) {
  // headers: [{key, label, width?}], rows: array of objects
  options = options || {};
  return `<table class="data-table ${options.className || ''}">
    <thead><tr>${headers.map(h => `<th style="${h.width ? 'width:'+h.width : ''}">${h.label}</th>`).join('')}</tr></thead>
    <tbody>${rows.map(row => `<tr>${headers.map(h => `<td>${typeof h.render === 'function' ? h.render(row) : (row[h.key] ?? '')}</td>`).join('')}</tr>`).join('')}</tbody>
  </table>`;
}

function renderTags(tags, colorMap) {
  colorMap = colorMap || {};
  return tags.map(t => {
    const color = colorMap[t] || 'var(--primary)';
    return `<span class="tag" style="color:${color};border-color:${color}">${t}</span>`;
  }).join('');
}

function showToast(message, type) {
  type = type || 'success';
  const colors = { success: 'var(--green)', error: 'var(--red)', warning: 'var(--orange)' };
  const toast = document.createElement('div');
  toast.className = 'toast';
  toast.style.background = colors[type] || colors.success;
  toast.textContent = message;
  document.body.appendChild(toast);
  setTimeout(() => toast.classList.add('show'), 10);
  setTimeout(() => { toast.classList.remove('show'); setTimeout(() => toast.remove(), 300); }, 2500);
}

function renderTrend(value) {
  if (value > 0) return `<span class="trend-up">↑${(value*100).toFixed(0)}%</span>`;
  if (value < 0) return `<span class="trend-down">↓${(Math.abs(value)*100).toFixed(0)}%</span>`;
  return `<span class="trend-flat">→ 0%</span>`;
}

function renderRiskBadge(level) {
  const map = { high: { text: '高风险', color: 'var(--red)' }, medium: { text: '中风险', color: 'var(--orange)' }, low: { text: '低风险', color: 'var(--green)' } };
  const r = map[level] || map.low;
  return `<span class="risk-badge" style="background:${r.color}">${r.text}</span>`;
}

function renderStatusBadge(status) {
  const map = {
    confirmed: { text: '待入住', color: 'var(--primary)' },
    completed: { text: '已完成', color: 'var(--green)' },
    cancelled: { text: '已取消', color: 'var(--text-muted)' },
    pending_approval: { text: '待审批', color: 'var(--orange)' },
    approved: { text: '已批准', color: 'var(--green)' },
    rejected: { text: '已驳回', color: 'var(--red)' },
  };
  const s = map[status] || { text: status, color: 'var(--text-muted)' };
  return `<span class="status-badge" style="background:${s.color}">${s.text}</span>`;
}
```

- [ ] **Step 3: Add logout handler and tab helper**

```javascript
registerHandler('logout', () => {
  setState({ currentUser: null });
  navigate('/');
});

registerHandler('switchTab', (el) => {
  const tabGroup = el.closest('.tab-bar');
  tabGroup.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  el.classList.add('active');
  const target = el.dataset.tab;
  const container = tabGroup.nextElementSibling || tabGroup.parentElement;
  container.querySelectorAll('.tab-panel').forEach(p => {
    p.style.display = p.dataset.panel === target ? 'block' : 'none';
  });
});
```

- [ ] **Step 4: Add CSS for all shared components**

Add to the `<style>` block the complete styles for: `.header`, `.logo`, `.nav-link`, `.role-badge`, `.stat-cards`, `.stat-card`, `.bar-chart`, `.bar-col`, `.bar`, `.progress-wrap`, `.progress-bar`, `.data-table`, `.tag`, `.toast`, `.trend-up`, `.trend-down`, `.risk-badge`, `.status-badge`, `.tab-bar`, `.tab`, `.tab-panel`, `.btn`, `.btn-primary`, `.btn-outline`, `.btn-sm`, `.btn-danger`, `.form-group`, `.input`, `.card`, `.page-title`, `.page-subtitle`.

- [ ] **Step 5: Verify components render**

Temporarily modify the `/` route to render a few test components:
```javascript
registerRoute('/', () => renderHeader() + renderStatCards([{label:'测试',value:'123',unit:'万'}]));
```
Open browser, verify header and stat card display correctly. Then revert to placeholder.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add shared components — header, stat cards, charts, tables, tags, toast"
```

---

## Task 4: Public Pages — Landing, Login, Register (P1-P3)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement P1 Brand Landing Page**

Register route `/` with a `renderLanding()` function that returns:
- Public header (no user logged in)
- Hero section: gradient background, product name "聚栖 JuQi", tagline "AI商旅酒店直连平台", subtitle "帮酒店经营好商旅客户，帮企业管好差旅支出", two CTA buttons (酒店入驻, 企业注册) linking to `#/register`
- Stats bar: 2,800+ 合作酒店 | 15,000+ 企业客户 | ¥8.6亿 累计节省 | 98.5% 客户满意度
- Four engine cards in a grid: each with icon/emoji, engine name, one-line description, colored left border
- Footer with copyright

Full render function with complete HTML for all sections.

- [ ] **Step 2: Implement P2 Login Page**

Register route `/login` with `renderLogin()`:
- Centered card layout
- Three tabs: 员工登录 / 企业管理登录 / 酒店登录
- Each tab panel has: username input, password input, login button, AND a "演示账户一键登录" button with `data-action="demoLogin"` and `data-role="employee|admin|hotel"`
- Branded styling with logo at top

Add handler:
```javascript
registerHandler('demoLogin', (el) => {
  const role = el.dataset.role;
  setState({ currentUser: { ...USERS[role] } });
  const homeMap = { employee: '/hotels', admin: '/admin', hotel: '/hotel-admin' };
  showToast(`欢迎回来，${USERS[role].name}！`);
  navigate(homeMap[role]);
});

registerHandler('formLogin', (el) => {
  const form = el.closest('.login-form');
  const role = form.dataset.role;
  setState({ currentUser: { ...USERS[role] } });
  const homeMap = { employee: '/hotels', admin: '/admin', hotel: '/hotel-admin' };
  showToast(`登录成功！`);
  navigate(homeMap[role]);
});
```

- [ ] **Step 3: Implement P3 Register Page**

Register route `/register` with `renderRegister()`:
- Two tabs: 酒店入驻 / 企业注册
- Hotel form: hotel name, city (dropdown), star rating, contact name, phone
- Enterprise form: company name, industry (dropdown), size (dropdown), contact name, phone
- Submit handler shows success toast and redirects to `/login`

- [ ] **Step 4: Verify all public pages**

Open browser:
- `#/` — landing page with hero, stats, four engines, footer
- `#/login` — three role tabs, demo login buttons work, clicking "员工一键登录" navigates to `#/hotels`
- `#/register` — two tab forms, submit shows toast
- After login, header shows user name and role-specific navigation

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add public pages — landing, login with demo accounts, register"
```

---

## Task 5: Employee Pages — Hotel List & Detail (P4-P5)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement P4 Hotel Search/List Page**

Register route `/hotels` with `renderHotelList()`:
- Require employee login
- Search bar: city dropdown (all cities from HOTELS), checkin/checkout date inputs, keyword input, search button
- Left sidebar filters: price range checkboxes (¥0-300, ¥300-600, ¥600-1000, ¥1000+), star rating checkboxes (3-5星), rating filter (4.5+, 4.0+)
- Sort bar: 推荐排序 | 价格从低到高 | 好评优先 — clickable with active state
- Hotel cards: for each hotel, render a card showing:
  - Left: 160×120 div with CSS gradient (using hotel.gradient) as image placeholder
  - Right: hotel name + star badge, district + distance, rating badge + review count, tags row, flash sale FLASH badge with countdown if applicable
  - Far right: original price (strikethrough) + AI enterprise price (calculated via `calculateAIPrice`), "查看详情" button linking to `#/hotel/{id}`

Implement client-side filtering and sorting:
```javascript
function filterAndSortHotels() {
  let filtered = [...HOTELS];
  const searchCity = document.getElementById('search-city')?.value;
  if (searchCity && searchCity !== 'all') {
    filtered = filtered.filter(h => h.city === searchCity);
  }
  // ... price, star, rating filters
  // ... sort logic
  return filtered;
}
```

Register handlers for search, filter changes, and sort clicks that re-render the hotel list section.

- [ ] **Step 2: Implement P5 Hotel Detail Page**

Register route `/hotel/:id` with `renderHotelDetail(params)`:
- Require employee login
- Get hotel data: `const hotel = getHotel(params.id)`
- Hero: full-width gradient div as image placeholder, hotel name overlay
- Info section: name, star badge, address, rating + review count
- Room type list: for each room, show:
  - Room name, area, bed type, max guests, breakfast/cancellation tags
  - Original price strikethrough → AI price (highlighted in orange)
  - AI tooltip: "基于华为技术有限公司月入住156间夜，享金牌65折"
  - "预订" button with `data-action="startBooking"` passing hotel id and room id
- Facilities grid
- Reviews section (2-3 reviews from mock data)

Add booking start handler:
```javascript
registerHandler('startBooking', (el) => {
  const hotelId = el.dataset.hotelId;
  const roomId = el.dataset.roomId;
  const hotel = getHotel(hotelId);
  const room = hotel.rooms.find(r => r.id === roomId);
  const enterprise = getEnterprise(state.currentUser.enterpriseId);
  const tier = getLoyaltyTier(enterprise.monthlyNights);
  const aiPrice = Math.round(room.basePrice * tier.discount);
  setState({
    bookingDraft: {
      hotelId, roomId, hotelName: hotel.name, roomName: room.name,
      checkin: document.getElementById('search-checkin')?.value || '2026-04-20',
      checkout: document.getElementById('search-checkout')?.value || '2026-04-21',
      originalPrice: room.originalPrice,
      finalPrice: aiPrice,
      breakfast: room.breakfast,
      cancellable: room.cancellable,
    }
  });
  navigate('/booking');
});
```

- [ ] **Step 3: Add CSS for hotel list and detail pages**

Hotel card styles, flash sale badge with pulsing animation, gradient image placeholders, room type rows, facility grid, review cards.

- [ ] **Step 4: Verify hotel list and detail**

Open browser, login as employee:
- `#/hotels` shows 10 hotel cards with AI prices, filters work, sort works, flash sale hotels have FLASH badge
- Click a hotel → `#/hotel/h1` shows detail with room list, AI prices, booking buttons
- Click "预订" → navigates to `#/booking`

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add employee hotel list with filters/sort and hotel detail with AI pricing"
```

---

## Task 6: Employee Pages — Booking & Orders (P6-P7)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement P6 Booking Confirmation Page**

Register route `/booking` with `renderBooking()`:
- Require employee login, require `state.bookingDraft` exists (else redirect to /hotels)
- Order summary card: hotel name, room name, checkin/checkout, prices
- Guest info form: name (pre-filled from user), phone (pre-filled), special requests textarea
- Compliance check section:
  - Get travel standard: `getTravelStandard(enterprise, user.level, hotel.city)`
  - If `finalPrice <= standard`: green banner "✅ 符合差旅标准（上限¥{standard}/晚）"
  - If `finalPrice > standard`: orange banner "⚠️ 超出差旅标准¥{diff}，提交后需审批" + textarea for reason
  - If `finalPrice < standard`: blue banner "🎉 比差旅标准节省¥{savings}，您将获得¥{Math.round(savings*0.3)}积分奖励"
- Price breakdown: room rate, service fee (¥0), total
- Submit button with `data-action="submitBooking"`

Add handler:
```javascript
registerHandler('submitBooking', () => {
  const draft = state.bookingDraft;
  const enterprise = getEnterprise(state.currentUser.enterpriseId);
  const standard = getTravelStandard(enterprise, state.currentUser.level, getHotel(draft.hotelId).city);
  const isCompliant = draft.finalPrice <= standard;
  const newOrder = {
    id: 'ORD' + Date.now(),
    ...draft,
    userId: state.currentUser.id,
    guestName: state.currentUser.name,
    guestPhone: state.currentUser.phone,
    status: isCompliant ? 'confirmed' : 'pending_approval',
    isCompliant,
    savings: Math.max(0, standard - draft.finalPrice),
    createdAt: new Date().toISOString(),
  };
  ORDERS.push(newOrder);
  setState({ bookingDraft: null });
  showToast(isCompliant ? '预订成功！' : '预订已提交，等待审批');
  navigate('/orders');
});
```

- [ ] **Step 2: Implement P7 My Orders Page**

Register route `/orders` with `renderOrders()`:
- Require employee login
- Points balance card at top: "省钱积分余额: {points}分"
- Tab filters: 全部 | 待入住 | 待审批 | 已完成 | 已取消
- Order list: each order as a card showing:
  - Order ID, hotel name, room name
  - Checkin/checkout dates
  - Status badge (color-coded)
  - Original price strikethrough, final price
  - Savings amount if any
  - Expand/collapse for full details

Register handler for tab filtering that shows/hides orders by status.

- [ ] **Step 3: Verify booking flow end-to-end**

Login as employee → search hotels → click hotel → click room "预订" → booking page shows compliance check → submit → redirected to orders → new order appears in list.

Test both compliant booking (price within standard) and over-standard booking (creates pending_approval status).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add booking confirmation with compliance check and orders page"
```

---

## Task 7: Enterprise Admin Pages (P8-P11)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement P8 Enterprise Dashboard**

Register route `/admin` with `renderAdminDashboard()`:
- Require admin login
- Stat cards: 本月差旅支出 ¥22.0万, 预订总数 103笔, 节省金额 ¥4.8万, 待审批 3件
- Recent bookings table (latest 5 orders for this enterprise)
- Spending trend bar chart (6 months from MONTHLY_TRENDS.enterpriseSpend)
- Department spending ranking table

- [ ] **Step 2: Implement P9 Travel Policy Management**

Register route `/admin/policy` with `renderAdminPolicy()`:
- City tier × level matrix table showing current standards (editable inputs)
- Approval flow config: show current approver, editable
- Savings incentive: slider or input for percentage (default 30%)
- Save button with `data-action="savePolicy"` → toast "差旅政策已更新"

Make policy edits update the enterprise's policy object in memory.

- [ ] **Step 3: Implement P10 Approval Center**

Register route `/admin/approval` with `renderAdminApproval()`:
- Pending tab: filter ORDERS where status === 'pending_approval'
- Each pending order shows: employee name, hotel, room, price, over-standard amount, reason
- Approve button → changes order status to 'confirmed', toast "已批准"
- Reject button → changes order status to 'rejected', toast "已驳回"
- History tab: shows previously approved/rejected orders

- [ ] **Step 4: Implement P11 Travel Reports**

Register route `/admin/reports` with `renderAdminReports()`:
- Monthly spend trend (bar chart, 6 months)
- Department comparison (horizontal bar chart)
- Savings summary card: total saved, average saving per booking, compliance rate percentage
- Top 5 hotels by booking count (table)

All data derived from ORDERS and ENTERPRISES mock data.

- [ ] **Step 5: Verify enterprise admin flow**

Login as admin:
- `#/admin` — dashboard with stats, chart, recent bookings
- `#/admin/policy` — edit policy values, save
- `#/admin/approval` — see pending orders (create one first as employee with over-standard booking), approve/reject
- `#/admin/reports` — charts and tables render correctly

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add enterprise admin — dashboard, policy, approval center, reports"
```

---

## Task 8: Hotel Admin Pages — Dashboard & Compass (P12-P13)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement P12 Hotel Dashboard**

Register route `/hotel-admin` with `renderHotelDashboard()`:
- Require hotel login
- Stat cards: 本月商旅收入 ¥45.0万, 间夜数 256, 合作企业 28家, AI预警 2条
- Today's orders table (filter orders for this hotel, today's date)
- Revenue trend bar chart (6 months from MONTHLY_TRENDS.hotelRevenue)
- AI alerts section: show churn alerts from COMPASS_DATA.churnAlerts as warning cards with risk badges

- [ ] **Step 2: Implement P13 AI Revenue Compass — Tab Structure**

Register route `/hotel-admin/compass` with `renderCompass()`:
- Page title: "AI 商旅收益罗盘"
- Six tabs: 企业产量 | 协议价健康度 | 流失预警 | 钱包份额 | 需求预测 | 经营体检
- Each tab renders a different panel. Use `data-action="switchTab"` for tab switching.

- [ ] **Step 3: Implement Compass Tab 1-3 (Production, Price Health, Churn)**

**企业产量分析 tab:**
- Table with columns: 排名, 企业名称, 月间夜数, 月收入, 趋势, 平均房价
- Data from COMPASS_DATA.enterpriseProduction
- Trend column shows colored arrows via `renderTrend()`

**协议价健康度 tab:**
- Table: 企业名称, 协议折扣, 利润率, 健康状态
- Status column: green "健康", orange "警告", red "亏损风险"
- Warning/danger rows have colored left border

**流失预警 tab:**
- Alert cards for each entry in COMPASS_DATA.churnAlerts
- Each card: risk badge, enterprise name, reason text, AI suggestion in a blue box
- Mini trend line (3 bars showing monthly change)

- [ ] **Step 4: Implement Compass Tab 4-6 (Wallet, Forecast, Health)**

**钱包份额 tab:**
- For each enterprise: name, total budget, captured amount, progress bar showing share
- Below each: "可争取金额: ¥X" highlighted in orange

**商旅需求预测 tab:**
- For each forecast period: period label, change badge (+35%/-15%), driver list, AI suggestion box
- Visual indicator: green for positive, red for negative change

**经营体检 tab:**
- Overall health score: large number display (78/100) with color coding
- Dimension scores as horizontal progress bars: 收入质量, 客户多样性, 客户留存, 增长势头, 定价合理性, 市场份额
- City ranking: "同城排名 第3名 / 共27家"

- [ ] **Step 5: Verify hotel admin dashboard and compass**

Login as hotel:
- `#/hotel-admin` — stats, orders, revenue chart, AI alerts
- `#/hotel-admin/compass` — all 6 tabs switchable, each showing correct data with charts/tables/badges

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add hotel dashboard and AI revenue compass with 6 analysis modules"
```

---

## Task 9: Hotel Admin Pages — Room Management & Client Management (P14-P15)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement P14 Room & Pricing Management**

Register route `/hotel-admin/rooms` with `renderHotelRooms()`:
- Hotel name display at top
- Room type table: 房型名称, 面积, 床型, 门市价, 底价, AI建议价(calculated), 操作
- Each row has an "编辑" button opening an inline edit form for basePrice
- AI pricing rules section:
  - Loyalty tier table showing LOYALTY_TIERS: min nights, discount rate, tier label
  - Editable inputs for each tier's discount
  - Save button → toast "定价规则已更新"
- Flash sale rules section:
  - Trigger threshold input (default 60%)
  - Room count to release input
  - Flash discount input (default 80%)
  - Enable/disable toggle
  - Save button → toast "闪购规则已更新"

- [ ] **Step 2: Implement P15 Enterprise Client Management**

Register route `/hotel-admin/clients` with `renderHotelClients()`:
- Partner enterprises table: enterprise name, industry, sign date, cumulative nights, current discount, status
- Click enterprise name → expand inline detail panel:
  - Enterprise profile: industry, size, monthly nights, trend
  - Historical monthly data (mini bar chart)
  - Current AI pricing: tier label, discount rate, calculated price example
- "AI推荐合作" section at bottom:
  - 2-3 recommended enterprises (not yet partners) with match score
  - "发送合作邀请" button → toast "邀请已发送"

- [ ] **Step 3: Verify hotel admin room and client pages**

Login as hotel:
- `#/hotel-admin/rooms` — room table with prices, editable base price, loyalty tiers, flash sale config
- `#/hotel-admin/clients` — enterprise list, click to expand detail, AI recommendations with invite button

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add hotel room/pricing management and enterprise client management"
```

---

## Task 10: Polish, Cross-Page Integration & Final Verification

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add flash sale countdown timer**

For hotels with `isFlashSale: true`, add a live countdown timer that ticks every second:

```javascript
function startFlashTimers() {
  document.querySelectorAll('[data-countdown]').forEach(el => {
    const expiry = new Date(el.dataset.countdown).getTime();
    function tick() {
      const now = Date.now();
      const diff = expiry - now;
      if (diff <= 0) { el.textContent = '已结束'; return; }
      const h = Math.floor(diff / 3600000);
      const m = Math.floor((diff % 3600000) / 60000);
      const s = Math.floor((diff % 60000) / 1000);
      el.textContent = `${h}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
    }
    tick();
    setInterval(tick, 1000);
  });
}
```

Call `startFlashTimers()` after rendering hotel list and detail pages (at the end of `bindEvents` or after render).

- [ ] **Step 2: Add responsive styles**

Add media queries for tablet (≤1024px) and mobile (≤768px):
- Stack hotel list sidebar below search on mobile
- Single-column stat cards on mobile
- Collapsible header nav with hamburger menu on mobile
- Table horizontal scroll on small screens

- [ ] **Step 3: Add page transition animation**

```css
#app { animation: fadeIn 0.2s ease; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: none; } }
```

Ensure `render()` re-triggers the animation by briefly removing and re-adding the app content.

- [ ] **Step 4: Cross-page integration verification**

Verify the complete flow for each role:

**Employee flow:**
1. Open `index.html` → landing page
2. Click "登录" → login page
3. Click "员工一键登录" → hotel list
4. Use filters (city, star, price) → list updates
5. Click sort "价格从低到高" → list reorders
6. Click a hotel → detail page with AI prices
7. Click "预订" on a room → booking page with compliance check
8. Submit → redirected to orders with new order
9. Verify flash sale hotels show FLASH badge and countdown

**Enterprise admin flow:**
1. Login as admin → dashboard with stats and charts
2. Navigate to policy → edit a standard, save
3. Navigate to approval → approve/reject an order
4. Navigate to reports → charts display

**Hotel admin flow:**
1. Login as hotel → dashboard with revenue data and AI alerts
2. Navigate to compass → switch through all 6 tabs
3. Navigate to rooms → edit pricing rules
4. Navigate to clients → view enterprise details, send invite

- [ ] **Step 5: Fix any issues found during verification**

Address any console errors, layout issues, broken links, or data inconsistencies found in Step 4.

- [ ] **Step 6: Final commit**

```bash
git add index.html
git commit -m "feat: add polish — flash sale timers, responsive styles, animations, integration fixes"
```

---

## Summary

| Task | Pages | Description |
|------|-------|-------------|
| 1 | — | Foundation: HTML, CSS base, router, state |
| 2 | — | Mock data: 10 hotels, 3 enterprises, users, orders, compass |
| 3 | — | Shared components: header, stat cards, charts, tables, tags |
| 4 | P1-P3 | Public: landing, login (3 roles), register |
| 5 | P4-P5 | Employee: hotel list (filter/sort) + hotel detail (AI pricing) |
| 6 | P6-P7 | Employee: booking (compliance check) + orders |
| 7 | P8-P11 | Enterprise admin: dashboard, policy, approval, reports |
| 8 | P12-P13 | Hotel admin: dashboard + AI compass (6 modules) |
| 9 | P14-P15 | Hotel admin: room/pricing management + client management |
| 10 | — | Polish: timers, responsive, animations, integration test |
