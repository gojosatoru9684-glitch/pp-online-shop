# pp-online-shop
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ร้านค้าออนไลน์เสื้อผ้า</title>
<style>
body { font-family:'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin:0; padding:0; background: linear-gradient(to right, #fbc2eb, #a6c1ee);}
header { background:#222; color:#fff; text-align:center; padding:1.5rem 0; position:sticky; top:0; z-index:10;}
header h1 { margin:0; font-size:2rem; }
.section { display:none; padding:2rem; max-width:1000px; margin:2rem auto; background:#fff; border-radius:12px; box-shadow:0 12px 30px rgba(0,0,0,0.15); }
.active { display:block; }
input, select, button { display:block; width:100%; padding:0.6rem; margin:0.5rem 0; border-radius:6px; border:1px solid #ccc; box-sizing:border-box; }
button { background:#28a745; color:#fff; border:none; cursor:pointer; font-weight:bold; transition:0.3s; }
button:hover { background:#218838; }
.back-btn { background:#ff4d4d; }
.back-btn:hover { background:#cc0000; }
.admin-btn { background:#00c300; }
.admin-btn:hover { background:#009900; }
.tabs { display:flex; justify-content:space-around; margin-bottom:1rem; cursor:pointer; flex-wrap:wrap; }
.tab { padding:0.5rem 1rem; border-radius:6px; background:#ccc; color:#000; transition:0.3s; margin:0.2rem 0; }
.tab.active { background:#28a745; color:#fff; }
.form-container { display:none; }
.form-container.active { display:block; }
.products { display:grid; grid-template-columns:repeat(auto-fill,minmax(220px,1fr)); gap:1rem; }
.product { background:#fff; border-radius:16px; overflow:hidden; box-shadow:0 10px 25px rgba(0,0,0,0.1); transition:0.4s; position:relative; }
.product:hover { transform:translateY(-8px) scale(1.02); box-shadow:0 15px 35px rgba(0,0,0,0.25); }
.product img { width:100%; height:260px; object-fit:cover; transition:0.3s; cursor:pointer; }
.product:hover img { transform:scale(1.05); }
.product h3 { text-align:center; margin:0.5rem 0; cursor:pointer; }
.product p { text-align:center; margin:0.5rem 0; }
.badge { position:absolute; top:12px; left:12px; background:#ff4d4d; color:#fff; font-weight:bold; padding:0.3rem 0.6rem; border-radius:6px; font-size:0.8rem; box-shadow:0 2px 5px rgba(0,0,0,0.2); }
.checkout { display:grid; grid-template-columns:1fr; max-width:500px; margin:0 auto; text-align:center; }
.flex-row { display:flex; gap:0.5rem; }
.flex-row select, .flex-row input { flex:1; }
.cart-item { display:flex; justify-content:space-between; align-items:center; margin-bottom:0.5rem; }
.cart-item span { margin-right:0.5rem; }
.autocomplete-items { position: absolute; border: 1px solid #d4d4d4; border-bottom:none; border-top:none; z-index:99; top:100%; left:0; right:0; background:#fff; max-height:150px; overflow-y:auto; }
.autocomplete-item { padding: 0.5rem; cursor: pointer; }
.autocomplete-item:hover { background-color:#e9e9e9; }
.autocomplete-container { position:relative; }
#searchContainer { display:flex; gap:0.5rem; margin-bottom:1rem; flex-wrap:wrap; }
#searchContainer input, #searchContainer select { flex:1; min-width:120px; }
@media(max-width:600px){ .products{grid-template-columns:repeat(auto-fill,minmax(160px,1fr));} }

/* --- Auth Card --- */
.auth-card {
  max-width: 400px;
  margin: 2rem auto;
  background: linear-gradient(135deg, #ffffff, #f0f0f5);
  border-radius: 20px;
  padding: 2rem;
  box-shadow: 0 12px 25px rgba(0,0,0,0.2);
  transition: transform 0.3s, box-shadow 0.3s;
}
.auth-card:hover { transform: translateY(-5px); box-shadow: 0 18px 35px rgba(0,0,0,0.25); }
.auth-card h2 { text-align: center; margin-bottom: 1.5rem; color: #333; font-size: 1.8rem; }
.auth-card input { padding: 0.8rem; margin-bottom: 1rem; border-radius: 12px; border: 1px solid #ccc; transition: 0.3s; }
.auth-card input:focus { border-color: #28a745; box-shadow: 0 0 8px rgba(40,167,69,0.4); outline: none; }
.auth-card button { padding: 0.8rem; border-radius: 12px; font-weight: bold; font-size: 1rem; transition: 0.3s; }

/* --- Popup --- */
#productPopup { display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.7); justify-content:center; align-items:center; z-index:1000; }
#productPopup div { background:#fff; border-radius:16px; max-width:500px; width:90%; padding:1rem; position:relative; text-align:center; }
#productPopup span { position:absolute; top:10px; right:15px; font-size:24px; cursor:pointer; }
#productPopup img { width:100%; border-radius:12px; margin-bottom:1rem; }
#productPopup h2, #productPopup p { margin:0.5rem 0; }
#productPopup button { margin-top:1rem; }
</style>
</head>
<body>

<header><h1>ร้านค้าออนไลน์เสื้อผ้า</h1></header>

<!-- Auth -->
<section id="authPage" class="section active">
  <div class="tabs">
    <div class="tab active" onclick="showForm('register', event)">สมัครสมาชิก</div>
    <div class="tab" onclick="showForm('login', event)">เข้าสู่ระบบ</div>
  </div>

  <div id="register" class="form-container active auth-card">
    <h2>สมัครสมาชิก</h2>
    <input type="text" id="regUsername" placeholder="ชื่อผู้ใช้ (5-6 ตัวอักษร)" required>
    <input type="password" id="regPassword" placeholder="รหัสผ่าน (6 ตัวขึ้นไป)" required>
    <input type="tel" id="regPhone" placeholder="เบอร์โทร (ใช้ OTP ยืนยัน)" required>
    <button onclick="sendOTP()">ส่งรหัส OTP</button>
    <div id="otpSection" style="display:none; margin-top:1rem;">
      <input type="text" id="regOTP" placeholder="กรอกรหัส OTP">
      <button onclick="verifyOTP()">ยืนยัน OTP</button>
    </div>
  </div>

  <div id="login" class="form-container auth-card">
    <h2>เข้าสู่ระบบ</h2>
    <input type="text" id="loginUsername" placeholder="ชื่อผู้ใช้" required>
    <input type="password" id="loginPassword" placeholder="รหัสผ่าน" required>
    <button onclick="login()">เข้าสู่ร้าน</button>
  </div>
</section>

<!-- Products -->
<section id="productsPage" class="section">
  <div style="text-align:center; margin-bottom:1rem;">
    <a href="https://line.me/ti/p/hYQzJ-ueWg" target="_blank"><button class="admin-btn">ติดต่อแอดมิน</button></a>
    <button class="back-btn" onclick="resetSite()">รีเซ็ตหน้าเว็บ</button>
  </div>

  <div id="searchContainer">
    <input type="text" id="searchInput" placeholder="ค้นหาสินค้า...">
    <select id="filterCategory">
      <option value="">ทุกประเภท</option>
      <option value="นาฬิกา">นาฬิกา</option>
      <option value="แหวน">แหวน</option>
      <option value="น้ำหอม">น้ำหอม</option>
    </select>
    <select id="filterPrice">
      <option value="">ทุกราคา</option>
      <option value="0-500">0 - 500</option>
      <option value="501-1000">501 - 1000</option>
      <option value="1001-1500">1001 - 1500</option>
      <option value="1501-5000">1501+</option>
    </select>
  </div>

  <div class="products" id="productList"></div>

  <div style="max-width:500px; margin:2rem auto;">
    <h2>ตะกร้าสินค้า</h2>
    <div id="cartList"></div>
    <p id="cartTotal">ราคารวม: 0 B</p>
    <button onclick="goCheckoutFromCart()" id="checkoutCartBtn" style="display:none;">ไปชำระเงิน</button>
  </div>
</section>

<!-- Checkout -->
<section id="checkoutPage" class="section">
  <div class="checkout">
    <h2 id="checkoutTitle">ชำระสินค้า</h2>
    <div id="checkoutPrice">ราคา: 0 B</div>
    <form id="checkoutForm" onsubmit="confirmPayment(); return false;">
      <input type="text" id="fullname" placeholder="ชื่อ-นามสกุล" required>
      <label>ค้นหาจังหวัด:</label>
      <div class="autocomplete-container">
        <input type="text" id="provinceSearch" placeholder="พิมพ์เพื่อค้นหาจังหวัด..." required>
        <div id="autocompleteList" class="autocomplete-items"></div>
      </div>
      <select id="province" required style="width:100%; margin-top:0.5rem;"></select>

      <label>เบอร์โทร:</label>
      <div class="flex-row">
        <select id="countryCode" required>
          <option value="+66">ไทย +66</option>
          <option value="+60">มาเลเซีย +60</option>
          <option value="+65">สิงคโปร์ +65</option>
          <option value="+62">อินโดนีเซีย +62</option>
          <option value="+63">ฟิลิปปินส์ +63</option>
          <option value="+84">เวียดนาม +84</option>
          <option value="+95">พม่า +95</option>
          <option value="+856">ลาว +856</option>
          <option value="+673">บรูไน +673</option>
          <option value="+670">ติมอร์-เลสเต +670</option>
        </select>
        <input type="tel" id="tel" placeholder="เบอร์โทร" required>
      </div>
      <input type="text" placeholder="เลขบัตรเครดิต / โมบายแบงค์กิ้ง" required>
      <button type="submit">ยืนยันชำระเงิน</button>
    </form>
    <button class="back-btn" onclick="goHome()">กลับไปหน้าสินค้า</button>
  </div>
</section>

<!-- Delivery -->
<section id="deliveryPage" class="section">
  <div style="text-align:center;">
    <h2>สั่งซื้อสำเร็จ!</h2>
    <p>กรุณาติดต่อแอดมินเพื่อยืนยันการชำระเงิน เพื่อเริ่มจัดส่งสินค้า</p>
    <a href="https://line.me/ti/p/hYQzJ-ueWg" target="_blank"><button class="admin-btn">ติดต่อแอดมิน</button></a>
    <button class="back-btn" onclick="goHome()">กลับไปหน้าสินค้า</button>
    <button class="back-btn" onclick="resetSite()">รีเซ็ตหน้าเว็บ</button>
  </div>
</section>

<!-- Product Popup -->
<div id="productPopup">
  <div>
    <span onclick="closePopup()">×</span>
    <img id="popupImg" src="">
    <h2 id="popupName"></h2>
    <p id="popupCategory"></p>
    <p id="popupPrice"></p>
    <p id="popupBadge" style="color:red; font-weight:bold;"></p>
    <button onclick="addFromPopup()">เพิ่มใส่ตะกร้า</button>
  </div>
</div>

<script>
// --- Provinces ---
const provinces=["กรุงเทพมหานคร","กระบี่","กาญจนบุรี","กาฬสินธุ์","กำแพงเพชร","ขอนแก่น","จันทบุรี","ฉะเชิงเทรา","ชลบุรี","ชัยนาท","ชัยภูมิ","ชุมพร","เชียงใหม่","เชียงราย","ตรัง","ตราด","ตาก","นครนายก","นครปฐม","นครพนม","นครราชสีมา","นครศรีธรรมราช","นครสวรรค์","นราธิวาส","น่าน","บึงกาฬ","บุรีรัมย์","ปทุมธานี","ประจวบคีรีขันธ์","ปราจีนบุรี","ปัตตานี","พระนครศรีอยุธยา","พะเยา","พังงา","พัทลุง","พิจิตร","พิษณุโลก","เพชรบุรี","เพชรบูรณ์","แพร่","ภูเก็ต","มหาสารคาม","มุกดาหาร","แม่ฮ่องสอน","ยโสธร","ยะลา","ร้อยเอ็ด","ระนอง","ระยอง","ราชบุรี","ลพบุรี","ลำปาง","ลำพูน","เลย","ศรีสะเกษ","สกลนคร","สงขลา","สมุทรสาคร","สมุทรปราการ","สมุทรสงคราม","สระแก้ว","สระบุรี","สิงห์บุรี","สุโขทัย","สุพรรณบุรี","สุราษฎร์ธานี","สุรินทร์","สตูล","หนองคาย","หนองบัวลำภู","อ่างทอง","อำนาจเจริญ","อุดรธานี","อุทัยธานี","อุตรดิตถ์","อุบลราชธานี"];

// --- Products ---
const productData=[
{name:"นาฬิกาผู้ชาย", price:1200, img:"https://images.pexels.com/photos/190819/pexels-photo-190819.jpeg", category:"นาฬิกา", badge:"ใหม่"},
{name:"นาฬิกาข้อมือผู้หญิง", price:950, img:"https://images.pexels.com/photos/190819/pexels-photo-190819.jpeg", category:"นาฬิกา", badge:"ลดราคา"},
{name:"นาฬิกาสมาร์ทวอทช์", price:3000, img:"https://images.pexels.com/photos/277394/pexels-photo-277394.jpeg", category:"นาฬิกา", badge:"ใหม่"},
{name:"แหวนทอง", price:800, img:"https://images.pexels.com/photos/190819/pexels-photo-190819.jpeg", category:"แหวน", badge:"ใหม่"},
{name:"แหวนเงิน", price:650, img:"https://images.pexels.com/photos/190819/pexels-photo-190819.jpeg", category:"แหวน"},
{name:"น้ำหอมแบรนด์ A", price:1800, img:"https://images.pexels.com/photos/298863/pexels-photo-298863.jpeg", category:"น้ำหอม", badge:"ลดราคา"},
{name:"น้ำหอมแบรนด์ B", price:2200, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ C", price:2000, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ D", price:2500, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ E", price:2800, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ F", price:1900, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ G", price:2100, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ H", price:2300, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ I", price:2400, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"},
{name:"น้ำหอมแบรนด์ J", price:2600, img:"https://images.pexels.com/photos/267507/pexels-photo-267507.jpeg", category:"น้ำหอม"}
];

// --- Auth ---
let registeredUser=null;
let tempOTP=null;

function showForm(form,event){
  document.querySelectorAll('.form-container').forEach(f=>f.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  document.getElementById(form).classList.add('active');
  event.currentTarget.classList.add('active');
}

function sendOTP(){
  const username=document.getElementById('regUsername').value.trim();
  const password=document.getElementById('regPassword').value.trim();
  const phone=document.getElementById('regPhone').value.trim();
  if(username.length<5||username.length>6){ alert('ชื่อผู้ใช้ 5-6 ตัวอักษร'); return;}
  if(password.length<6){ alert('รหัสผ่าน 6 ตัวขึ้นไป'); return;}
  if(!phone.match(/^\+?\d{6,15}$/)){ alert('กรุณาใส่เบอร์โทรจริง'); return;}
  tempOTP=Math.floor(100000 + Math.random()*900000); 
  alert('ส่ง OTP ปลอม: '+tempOTP); // ในจริงต้องส่ง SMS
  document.getElementById('otpSection').style.display='block';
}

function verifyOTP(){
  const otp=document.getElementById('regOTP').value.trim();
  if(otp==tempOTP){
    registeredUser={
      username:document.getElementById('regUsername').value.trim(),
      password:document.getElementById('regPassword').value.trim(),
      phone:document.getElementById('regPhone').value.trim()
    };
    alert('สมัครสมาชิกสำเร็จ!');
    document.getElementById('regUsername').value='';
    document.getElementById('regPassword').value='';
    document.getElementById('regPhone').value='';
    document.getElementById('regOTP').value='';
    document.getElementById('otpSection').style.display='none';
  } else { alert('รหัส OTP ไม่ถูกต้อง'); }
}

function login(){
  const u=document.getElementById('loginUsername').value.trim();
  const p=document.getElementById('loginPassword').value.trim();
  if(!registeredUser || u!==registeredUser.username || p!==registeredUser.password){ alert('ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง'); return;}
  document.getElementById('authPage').classList.remove('active');
  document.getElementById('productsPage').classList.add('active');
  loadProducts();
  updateCart();
}

// --- Reset ---
function resetSite(){ location.reload(); }
function goHome(){ document.querySelectorAll('.section').forEach(s=>s.classList.remove('active')); document.getElementById('productsPage').classList.add('active'); }

// --- Products ---
function loadProducts(filteredData){
  const container=document.getElementById('productList'); container.innerHTML='';
  (filteredData||productData).forEach(p=>{
    const div=document.createElement('div'); div.classList.add('product');
    div.innerHTML=`${p.badge?`<div class="badge">${p.badge}</div>`:''}
      <img src="${p.img}" alt="${p.name}">
      <h3>${p.name}</h3>
      <p>ราคา: ${p.price} B</p>
      <button onclick="addToCart('${p.name}',${p.price})">เพิ่มใส่ตะกร้า</button>`;
    div.querySelector('img').addEventListener('click',()=>showPopup(p));
    div.querySelector('h3').addEventListener('click',()=>showPopup(p));
    container.appendChild(div);
  });
}

// --- Filter/Search ---
document.getElementById('searchInput').addEventListener('input', applyFilters);
document.getElementById('filterCategory').addEventListener('change', applyFilters);
document.getElementById('filterPrice').addEventListener('change', applyFilters);

function applyFilters(){
  const q=document.getElementById('searchInput').value.toLowerCase();
  const cat=document.getElementById('filterCategory').value;
  const priceRange=document.getElementById('filterPrice').value;
  let filtered=productData.filter(p=>p.name.toLowerCase().includes(q));
  if(cat) filtered=filtered.filter(p=>p.category===cat);
  if(priceRange){
    const [min,max]=priceRange.split('-');
    filtered=filtered.filter(p=>{ if(max) return p.price>=min && p.price<=max; return p.price>=min; });
  }
  loadProducts(filtered);
}

// --- Cart ---
let cart=[];
function addToCart(name,price){ cart.push({name,price}); updateCart(); }
function removeFromCart(i){ cart.splice(i,1); updateCart(); }
function updateCart(){
  const list=document.getElementById('cartList'); list.innerHTML='';
  cart.forEach((c,i)=>{
    const div=document.createElement('div'); div.className='cart-item';
    div.innerHTML=`<span>${c.name}</span> <span>${c.price} B</span> <button onclick="removeFromCart(${i})">ลบ</button>`;
    list.appendChild(div);
  });
  document.getElementById('cartTotal').innerText='ราคารวม: '+cart.reduce((a,b)=>a+b.price,0)+' B';
  document.getElementById('checkoutCartBtn').style.display=cart.length?'block':'none';
}
function goCheckoutFromCart(){ document.getElementById('productsPage').classList.remove('active'); document.getElementById('checkoutPage').classList.add('active'); document.getElementById('checkoutPrice').innerText='ราคา: '+cart.reduce((a,b)=>a+b.price,0)+' B'; }

// --- Checkout ---
function confirmPayment(){ alert('ชำระสินค้าเรียบร้อย!'); cart=[]; updateCart(); document.querySelectorAll('.section').forEach(s=>s.classList.remove('active')); document.getElementById('deliveryPage').classList.add('active'); return false; }

// --- Province autocomplete ---
const provInput=document.getElementById('provinceSearch');
const provSelect=document.getElementById('province');
const provList=document.getElementById('autocompleteList');

provinces.forEach(p=>{
  const opt=document.createElement('option'); opt.value=p; opt.innerText=p;
  provSelect.appendChild(opt);
});

provInput.addEventListener('input', function(){
  const val=this.value.toLowerCase(); provList.innerHTML='';
  if(!val) return;
  provinces.filter(p=>p.toLowerCase().includes(val)).forEach(p=>{
    const div=document.createElement('div'); div.className='autocomplete-item'; div.innerText=p;
    div.addEventListener('click', ()=>{ provInput.value=p; provList.innerHTML=''; });
    provList.appendChild(div);
  });
});

// --- Popup ---
let currentPopupProduct=null;
function showPopup(p){ currentPopupProduct=p; document.getElementById('popupImg').src=p.img; document.getElementById('popupName').innerText=p.name; document.getElementById('popupCategory').innerText=p.category; document.getElementById('popupPrice').innerText='ราคา: '+p.price+' B'; document.getElementById('popupBadge').innerText=p.badge||''; document.getElementById('productPopup').style.display='flex'; }
function closePopup(){ document.getElementById('productPopup').style.display='none'; currentPopupProduct=null; }
function addFromPopup(){ if(currentPopupProduct){ addToCart(currentPopupProduct.name,currentPopupProduct.price); closePopup(); } }

</script>

</body>
</html>

