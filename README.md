
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080812">
<title>ENZO ENGINE | Gaming Marketplace</title>

<style>
:root{
  --bg:#080812;
  --panel:#11111f;
  --panel2:#171729;
  --purple:#8b5cf6;
  --blue:#22d3ee;
  --text:#f5f3ff;
  --muted:#9695ad;
  --border:rgba(255,255,255,.09);
}
*{box-sizing:border-box;margin:0;padding:0}
body{
  background:var(--bg);
  color:var(--text);
  font-family:Arial,sans-serif;
  min-height:100vh;
  overflow-x:hidden;
}
button,input,select{font:inherit}
button{cursor:pointer}
a{color:inherit;text-decoration:none}
#intro{
  position:fixed;inset:0;z-index:1000;
  background:#070711;display:flex;
  align-items:center;justify-content:center;
  flex-direction:column;gap:22px;
  transition:.8s;
}
.intro-logo{
  font-size:clamp(35px,8vw,75px);
  font-weight:1000;letter-spacing:8px;
  background:linear-gradient(90deg,#22d3ee,#a78bfa,#ec4899);
  -webkit-background-clip:text;color:transparent;
  animation:pulse 2s infinite;
}
.intro-sub{color:#aaa;font-size:12px;letter-spacing:5px}
.loader{width:230px;height:4px;background:#252538;border-radius:10px;overflow:hidden}
.loader span{
  display:block;height:100%;width:0%;
  background:linear-gradient(90deg,#22d3ee,#a855f7);
  animation:load 2.8s forwards;
}
#skip{background:none;color:#aaa;border:1px solid #444;padding:8px 22px;border-radius:20px}
@keyframes load{to{width:100%}}
@keyframes pulse{50%{filter:drop-shadow(0 0 20px #8b5cf6)}}
header{
  position:sticky;top:0;z-index:50;
  background:rgba(8,8,18,.9);
  backdrop-filter:blur(18px);
  border-bottom:1px solid var(--border);
}
.nav{
  max-width:1250px;margin:auto;padding:17px 22px;
  display:flex;align-items:center;justify-content:space-between;gap:15px;
}
.logo{font-size:23px;font-weight:1000;letter-spacing:2px}
.logo span{color:var(--blue)}
.nav-actions{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
select,.search{
  background:var(--panel2);color:white;
  border:1px solid var(--border);padding:10px;
  border-radius:10px;outline:none;
}
.btn{
  border:0;border-radius:10px;padding:11px 17px;
  color:white;font-weight:bold;
  background:linear-gradient(100deg,#7c3aed,#2563eb);
  transition:.2s;
}
.btn:hover{transform:translateY(-2px);filter:brightness(1.2)}
.btn.secondary{background:#24243a;border:1px solid var(--border)}
.btn.danger{background:#991b1b}
.hero{
  max-width:1250px;margin:45px auto 25px;padding:55px 25px;
  border:1px solid var(--border);border-radius:25px;
  background:
    radial-gradient(circle at 80% 20%,rgba(139,92,246,.25),transparent 35%),
    radial-gradient(circle at 10% 90%,rgba(34,211,238,.12),transparent 35%),
    #11111e;
  position:relative;overflow:hidden;
}
.hero:after{
  content:"";position:absolute;width:260px;height:260px;
  border:1px solid rgba(139,92,246,.2);border-radius:50%;
  right:8%;top:10%;box-shadow:0 0 80px #6d28d955;
}
.hero h1{
  font-size:clamp(35px,7vw,68px);
  max-width:750px;line-height:1.1;
}
.gradient{
  background:linear-gradient(90deg,#22d3ee,#a78bfa,#ec4899);
  -webkit-background-clip:text;color:transparent;
}
.hero p{color:var(--muted);margin:18px 0;max-width:550px;line-height:1.8}
.section{max-width:1250px;margin:35px auto;padding:0 22px}
.section-title{font-size:25px;margin-bottom:18px}
.categories{display:flex;gap:10px;overflow-x:auto;padding-bottom:12px}
.category{
  white-space:nowrap;background:var(--panel);
  border:1px solid var(--border);color:#ccc;
  padding:11px 17px;border-radius:30px;
}
.category.active{background:#6d28d9;color:white;border-color:#a78bfa}
.toolbar{display:flex;gap:12px;flex-wrap:wrap;margin:20px 0}
.search{flex:1;min-width:180px}
.products{
  display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));
  gap:18px;
}
.product{
  background:var(--panel);border:1px solid var(--border);
  border-radius:17px;overflow:hidden;transition:.25s;
}
.product:hover{transform:translateY(-5px);border-color:#8b5cf6}
.product-img{
  height:150px;display:flex;align-items:center;justify-content:center;
  background:linear-gradient(135deg,#20203b,#111126);
  font-size:55px;position:relative;
}
.product-img img{width:100%;height:100%;object-fit:cover}
.product-info{padding:16px}
.product-info h3{font-size:17px;margin-bottom:8px}
.product-info p{font-size:13px;color:var(--muted);line-height:1.6;min-height:40px}
.product-meta{display:flex;justify-content:space-between;margin:14px 0;color:#aaa;font-size:12px}
.price{font-size:20px;font-weight:bold;color:#67e8f9}
.product-buttons{display:flex;gap:8px}
.product-buttons button{flex:1}
.empty{text-align:center;color:var(--muted);padding:40px}
footer{
  border-top:1px solid var(--border);
  padding:35px 20px;text-align:center;color:var(--muted);
  margin-top:60px;line-height:2;
}
.overlay{
  display:none;position:fixed;inset:0;background:#000b;
  z-index:100;align-items:center;justify-content:center;padding:15px;
}
.overlay.show{display:flex}
.modal{
  width:min(650px,100%);max-height:90vh;overflow:auto;
  background:#121222;border:1px solid var(--border);
  border-radius:18px;padding:22px;
}
.modal-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px}
.close{background:#29293d;color:white;border:0;border-radius:8px;padding:8px 12px}
.field{display:flex;flex-direction:column;gap:7px;margin:13px 0}
.field label{color:#aaa;font-size:13px}
.field input,.field select,.field textarea{
  width:100%;background:#202035;color:white;
  border:1px solid var(--border);border-radius:9px;padding:12px;
}
.field textarea{min-height:80px}
.cart-item,.admin-item{
  display:flex;justify-content:space-between;gap:12px;
  padding:13px 0;border-bottom:1px solid var(--border);
  align-items:center;
}
.admin-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.stat{background:#202035;padding:17px;border-radius:12px}
.stat strong{display:block;font-size:25px;color:var(--blue);margin-top:7px}
.notice{font-size:12px;color:#aaa;line-height:1.7;margin-top:15px}
[dir="rtl"]{text-align:right}
[dir="rtl"] .nav{flex-direction:row}
@media(max-width:650px){
  .nav{align-items:flex-start;flex-direction:column}
  .hero{margin:20px 12px;padding:35px 20px}
  .section{padding:0 13px}
  .admin-grid{grid-template-columns:1fr}
}
</style>
</head>

<body>

<div id="intro">
  <div class="intro-logo">ENZO ENGINE</div>
  <div class="intro-sub">NEXT GENERATION GAMING STORE</div>
  <div class="loader"><span></span></div>
  <button id="skip" onclick="closeIntro()">SKIP INTRO</button>
</div>

<header>
  <div class="nav">
    <a class="logo" href="#">ENZO <span>ENGINE</span></a>
    <div class="nav-actions">
      <select id="language" onchange="changeLanguage(this.value)">
        <option value="en">English</option>
        <option value="ar">العربية</option>
        <option value="fr">Français</option>
        <option value="es">Español</option>
        <option value="pt">Português</option>
        <option value="de">Deutsch</option>
        <option value="tr">Türkçe</option>
        <option value="hi">हिन्दी</option>
        <option value="zh">中文</option>
        <option value="ja">日本語</option>
        <option value="ko">한국어</option>
        <option value="id">Indonesia</option>
        <option value="vi">Tiếng Việt</option>
        <option value="ru">Русский</option>
        <option value="it">Italiano</option>
      </select>
      <select id="currency" onchange="renderProducts()">
        <option value="USD">$ USD</option>
        <option value="EUR">€ EUR</option>
        <option value="GBP">£ GBP</option>
        <option value="MAD">DH MAD</option>
        <option value="SAR">SAR</option>
        <option value="AED">AED</option>
        <option value="TRY">₺ TRY</option>
        <option value="INR">₹ INR</option>
        <option value="CAD">CAD</option>
        <option value="AUD">AUD</option>
        <option value="JPY">¥ JPY</option>
        <option value="CNY">¥ CNY</option>
      </select>
      <button class="btn secondary" onclick="openCart()">🛒 <span id="cartCount">0</span></button>
    </div>
  </div>
</header>

<main>
  <section class="hero">
    <h1 id="heroTitle">YOUR NEXT LEVEL <span class="gradient">STARTS HERE</span></h1>
    <p id="heroDesc">Discover premium gaming tools, applications and digital products in one powerful marketplace.</p>
    <button class="btn" onclick="document.getElementById('store').scrollIntoView({behavior:'smooth'})" id="shopBtn">EXPLORE STORE →</button>
  </section>

  <section class="section" id="store">
    <h2 class="section-title" id="categoriesTitle">Explore Categories</h2>
    <div class="categories" id="categories"></div>

    <div class="toolbar">
      <input class="search" id="search" placeholder="Search products..." oninput="renderProducts()">
      <select id="sort" onchange="renderProducts()">
        <option value="default">Sort: Default</option>
        <option value="low">Price: Low to High</option>
        <option value="high">Price: High to Low</option>
      </select>
    </div>

    <h2 class="section-title" id="productsTitle">Featured Products</h2>
    <div class="products" id="products"></div>
  </section>
</main>

<footer>
  <div class="logo">ENZO <span>ENGINE</span></div>
  <p>Premium Gaming Marketplace</p>
  <p>Telegram: <a href="https://t.me/enzosaad" target="_blank">ENZO Support</a> |
  <a href="https://t.me/enzoengine" target="_blank">ENZO Channel</a></p>
  <p>© <span id="year"></span> ENZO ENGINE. All rights reserved.</p>
  <button class="btn secondary" onclick="openAdmin()">Admin Panel</button>
</footer>

<div class="overlay" id="productModal">
  <div class="modal">
    <div class="modal-head"><h2 id="detailName">Product</h2><button class="close" onclick="hideModal('productModal')">✕</button></div>
    <div id="detailContent"></div>
  </div>
</div>

<div class="overlay" id="cartModal">
  <div class="modal">
    <div class="modal-head"><h2>🛒 Shopping Cart</h2><button class="close" onclick="hideModal('cartModal')">✕</button></div>
    <div id="cartItems"></div>
    <h3 id="cartTotal" style="margin:20px 0">Total: $0</h3>
    <button class="btn" style="width:100%" onclick="checkout()">Continue to Checkout</button>
    <p class="notice">Demo checkout only. No real payment is processed.</p>
  </div>
</div>

<div class="overlay" id="adminModal">
  <div class="modal">
    <div class="modal-head"><h2>⚙️ Admin Dashboard</h2><button class="close" onclick="hideModal('adminModal')">✕</button></div>
    <div id="adminLogin">
      <p class="notice">Enter your demo admin password.</p>
      <div class="field"><label>Password</label><input type="password" id="adminPassword" placeholder="Password"></div>
      <button class="btn" onclick="adminLogin()">Login</button>
    </div>
    <div id="adminDashboard" style="display:none">
      <div class="admin-grid">
        <div class="stat">Products<strong id="statProducts">0</strong></div>
        <div class="stat">Cart Items<strong id="statCart">0</strong></div>
      </div>
      <h3 style="margin:22px 0 10px">Add New Product</h3>
      <div class="field"><label>Product Name</label><input id="newName" placeholder="Product name"></div>
      <div class="field"><label>Description</label><textarea id="newDesc" placeholder="Description"></textarea></div>
      <div class="field"><label>Category</label>
        <select id="newCategory"></select>
      </div>
      <div class="field"><label>Price (USD)</label><input id="newPrice" type="number" min="0" placeholder="10"></div>
      <div class="field"><label>Version</label><input id="newVersion" placeholder="1.0.0"></div>
      <div class="field"><label>Product Icon (Emoji)</label><input id="newIcon" placeholder="🎮"></div>
      <button class="btn" onclick="addProduct()">+ Add Product</button>
      <h3 style="margin:25px 0 10px">Manage Products</h3>
      <div id="adminProducts"></div>
      <hr style="border-color:#333;margin:20px 0">
      <h3>Intro Settings</h3>
      <label style="display:flex;gap:10px;margin:15px 0"><input type="checkbox" id="introSetting" onchange="toggleIntro(this.checked)"> Enable Intro Animation</label>
      <button class="btn danger" onclick="adminLogout()">Logout</button>
      <p class="notice">This is a local demo dashboard. It is not protected by a real server.</p>
    </div>
  </div>
</div>

<script>
const translations={
en:{hero:"YOUR NEXT LEVEL STARTS HERE",desc:"Discover premium gaming tools, applications and digital products in one powerful marketplace.",shop:"EXPLORE STORE",categories:"Explore Categories",products:"Featured Products",search:"Search products..."},
ar:{hero:"مستواك القادم يبدأ من هنا",desc:"اكتشف أدوات الألعاب والتطبيقات والمنتجات الرقمية المميزة في متجر واحد.",shop:"اكتشف المتجر",categories:"استكشف الأقسام",products:"المنتجات المميزة",search:"ابحث عن المنتجات..."},
fr:{hero:"VOTRE PROCHAIN NIVEAU COMMENCE ICI",desc:"Découvrez des outils de jeu, applications et produits numériques premium.",shop:"EXPLORER",categories:"Explorer les catégories",products:"Produits populaires",search:"Rechercher..."},
es:{hero:"TU SIGUIENTE NIVEL EMPIEZA AQUÍ",desc:"Descubre herramientas de juego, aplicaciones y productos digitales.",shop:"EXPLORAR TIENDA",categories:"Categorías",products:"Productos destacados",search:"Buscar productos..."},
pt:{hero:"SEU PRÓXIMO NÍVEL COMEÇA AQUI",desc:"Descubra ferramentas de jogos, aplicativos e produtos digitais.",shop:"EXPLORAR LOJA",categories:"Categorias",products:"Produtos em destaque",search:"Pesquisar..."},
de:{hero:"DEIN NÄCHSTES LEVEL BEGINNT HIER",desc:"Entdecke Premium-Gaming-Tools, Apps und digitale Produkte.",shop:"SHOP ENTDECKEN",categories:"Kategorien",products:"Empfohlene Produkte",search:"Produkte suchen..."},
tr:{hero:"BİR SONRAKİ SEVİYEN BURADA BAŞLIYOR",desc:"Oyun araçlarını, uygulamaları ve dijital ürünleri keşfet.",shop:"MAĞAZAYI KEŞFET",categories:"Kategoriler",products:"Öne çıkan ürünler",search:"Ürün ara..."},
hi:{hero:"आपका अगला स्तर यहाँ से शुरू होता है",desc:"प्रीमियम गेमिंग टूल, ऐप्स और डिजिटल उत्पाद खोजें।",shop:"स्टोर देखें",categories:"श्रेणियाँ",products:"विशेष उत्पाद",search:"खोजें..."},
zh:{hero:"你的下一個等級從這裡開始",desc:"探索高級遊戲工具、應用程式和數位產品。",shop:"探索商店",categories:"分類",products:"精選產品",search:"搜尋產品..."},
ja:{hero:"次のレベルはここから始まる",desc:"プレミアムゲームツール、アプリ、デジタル製品を発見。",shop:"ストアを見る",categories:"カテゴリー",products:"おすすめ商品",search:"商品を検索..."},
ko:{hero:"다음 레벨은 여기서 시작됩니다",desc:"프리미엄 게임 도구, 앱 및 디지털 제품을 만나보세요.",shop:"스토어 둘러보기",categories:"카테고리",products:"추천 상품",search:"상품 검색..."},
id:{hero:"LEVEL BERIKUTNYA DIMULAI DI SINI",desc:"Temukan alat game, aplikasi, dan produk digital premium.",shop:"JELAJAHI TOKO",categories:"Kategori",products:"Produk unggulan",search:"Cari produk..."},
vi:{hero:"CẤP ĐỘ TIẾP THEO BẮT ĐẦU TẠI ĐÂY",desc:"Khám phá công cụ trò chơi, ứng dụng và sản phẩm kỹ thuật số.",shop:"KHÁM PHÁ CỬA HÀNG",categories:"Danh mục",products:"Sản phẩm nổi bật",search:"Tìm sản phẩm..."},
ru:{hero:"ТВОЙ СЛЕДУЮЩИЙ УРОВЕНЬ НАЧИНАЕТСЯ ЗДЕСЬ",desc:"Откройте для себя игровые инструменты, приложения и цифровые товары.",shop:"ОТКРЫТЬ МАГАЗИН",categories:"Категории",products:"Популярные товары",search:"Поиск товаров..."},
it:{hero:"IL TUO PROSSIMO LIVELLO INIZIA QUI",desc:"Scopri strumenti di gioco, applicazioni e prodotti digitali premium.",shop:"ESPLORA NEGOZIO",categories:"Categorie",products:"Prodotti in evidenza",search:"Cerca prodotti..."}
};

const categories=[
"All","Android Non Root","Android Root","Android + iOS",
"Gaming Applications","Free Fire Tools","Premium Applications",
"Gaming Utilities","Digital Products","Other Games"
];

const defaultProducts=[
{id:1,name:"Gaming Utility Pro",desc:"Premium gaming utility. Add your full product information in the admin panel.",category:"Gaming Utilities",price:9.99,version:"1.0.0",icon:"⚡"},
{id:2,name:"Free Fire Tools",desc:"Gaming tools and utilities. Check compatibility before purchasing.",category:"Free Fire Tools",price:14.99,version:"2.0.0",icon:"🎮"},
{id:3,name:"Android Premium App",desc:"Premium Android application with product details and support.",category:"Premium Applications",price:7.99,version:"1.5.0",icon:"📱"},
{id:4,name:"Digital Package",desc:"Digital product package. Delivery details must be configured.",category:"Digital Products",price:4.99,version:"1.0.0",icon:"💎"},
{id:5,name:"Android Root Utility",desc:"Utility for compatible rooted Android devices.",category:"Android Root",price:12.99,version:"1.2.0",icon:"🛠️"},
{id:6,name:"Android Non Root",desc:"Application designed for supported non-root Android devices.",category:"Android Non Root",price:8.99,version:"1.0.0",icon:"🚀"}
];

let products=JSON.parse(localStorage.getItem("enzo_products")||"null")||defaultProducts;
let cart=JSON.parse(localStorage.getItem("enzo_cart")||"[]");
let activeCategory="All";
let currentLanguage="en";
let admin=false;

const rates={USD:1,EUR:.92,GBP:.79,MAD:10, SAR:3.75,AED:3.67,TRY:32,INR:83,CAD:1.36,AUD:1.5,JPY:150,CNY:7.2};
const symbols={USD:"$",EUR:"€",GBP:"£",MAD:"DH",SAR:"SAR",AED:"AED",TRY:"₺",INR:"₹",CAD:"C$",AUD:"A$",JPY:"¥",CNY:"¥"};

function save(){
 localStorage.setItem("enzo_products",JSON.stringify(products));
 localStorage.setItem("enzo_cart",JSON.stringify(cart));
}
function closeIntro(){document.getElementById("intro").style.opacity="0";setTimeout(()=>document.getElementById("intro").style.display="none",800)}
window.addEventListener("load", function () {
  const intro = document.getElementById("intro");
  if (intro) {
    intro.style.display = "none";
  }
});

setTimeout(function () {
  const intro = document.getElementById("intro");
  if (intro) intro.style.display = "none";
}, 5000);
function changeLanguage(lang){
 currentLanguage=lang;
 document.documentElement.lang=lang;
 document.documentElement.dir=lang==="ar"?"rtl":"ltr";
 const t=translations[lang]||translations.en;
 document.getElementById("heroTitle").textContent=t.hero;
 document.getElementById("heroDesc").textContent=t.desc;
 document.getElementById("shopBtn").textContent=t.shop;
 document.getElementById("categoriesTitle").textContent=t.categories;
 document.getElementById("productsTitle").textContent=t.products;
 document.getElementById("search").placeholder=t.search;
}

function money(price){
 const currency=document.getElementById("currency").value;
 return symbols[currency]+(price*rates[currency]).toFixed(2);
}
function renderCategories(){
 const el=document.getElementById("categories");
 el.innerHTML="";
 categories.forEach(cat=>{
  const b=document.createElement("button");
  b.className="category"+(activeCategory===cat?" active":"");
  b.textContent=cat;
  b.onclick=()=>{activeCategory=cat;renderCategories();renderProducts()};
  el.appendChild(b);
 });
 document.getElementById("newCategory").innerHTML=categories.filter(x=>x!=="All").map(x=>`<option>${x}</option>`).join("");
}
function renderProducts(){
 const search=document.getElementById("search").value.toLowerCase();
 let list=products.filter(p=>
  (activeCategory==="All"||p.category===activeCategory)&&
  (p.name.toLowerCase().includes(search)||p.desc.toLowerCase().includes(search))
 );
 const sort=document.getElementById("sort").value;
 if(sort==="low")list.sort((a,b)=>a.price-b.price);
 if(sort==="high")list.sort((a,b)=>b.price-a.price);
 const el=document.getElementById("products");
 el.innerHTML="";
 if(!list.length){el.innerHTML='<div class="empty">No products found.</div>';return}
 list.forEach(p=>{
  const card=document.createElement("article");
  card.className="product";
  card.innerHTML=`
   <div class="product-img">${escapeHTML(p.icon||"🎮")}</div>
   <div class="product-info">
    <h3>${escapeHTML(p.name)}</h3>
    <p>${escapeHTML(p.desc)}</p>
    <div class="product-meta"><span>${escapeHTML(p.category)}</span><span>v${escapeHTML(p.version||"1.0")}</span></div>
    <div class="price">${money(p.price)}</div>
    <div class="product-buttons">
     <button class="btn secondary" onclick="showDetails(${p.id})">Details</button>
     <button class="btn" onclick="addToCart(${p.id})">Add +</button>
    </div>
   </div>`;
  el.appendChild(card);
 });
}
function esca
