<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Perfume Product</title>
<style>
body { font-family: Tahoma, Arial, sans-serif; margin:0; padding:0; background:#f7f7f7; }
header { background:#673ab7; color:#fff; text-align:center; padding:15px; font-size:22px; }
.products { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:15px; padding:20px; max-width:1200px; margin:auto; }
.card { background:#fff; border-radius:10px; padding:10px; box-shadow:0 2px 6px rgba(0,0,0,.1); text-align:center; }
.card img { width:100%; height:180px; object-fit:cover; border-radius:8px; }
.card h3 { margin:10px 0 5px; font-size:16px; }
.price { color:#673ab7; font-weight:bold; margin:5px 0; }
button { background:#673ab7; color:white; border:none; padding:8px 12px; border-radius:6px; cursor:pointer; }
button:hover { background:#512da8; }
.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;justify-content:center;align-items:center;padding:20px;z-index:50}
.modal{background:#fff;padding:18px;border-radius:10px;max-width:520px;width:100%;}
.modal h2{margin:0 0 10px;}
.form-row{margin-bottom:10px;text-align:right;}
input[type=text],input[type=email],textarea,select{width:100%;padding:8px;border:1px solid #ddd;border-radius:6px;}
.flex{display:flex;gap:8px;justify-content:flex-end;}
.small{font-size:13px;color:#666;}
</style>
</head>
<body>

<header>Perfume Product</header>

<div class="products" id="products"></div>

<div id="modalBg" class="modal-bg" role="dialog" aria-hidden="true">
  <div class="modal" role="document">
    <h2 id="modalTitle">طلب منتج</h2>
    <form id="orderForm">
      <input type="hidden" name="product_name" id="product_name">
      <input type="hidden" name="product_price" id="product_price">
      <div class="form-row"><label>اسمك</label><input type="text" name="customer_name" required></div>
      <div class="form-row"><label>الايميل</label><input type="email" name="customer_email" required></div>
      <div class="form-row"><label>رقم الموبايل</label><input type="text" name="phone" required></div>
      <div class="form-row"><label>العنوان / المدينة / البلد</label><input type="text" name="address" required></div>
      <div class="form-row"><label>الكمية</label><input type="text" name="quantity" value="1" required></div>
      <div class="form-row"><label>ملاحظات</label><textarea name="notes" rows="3" placeholder="ملاحظات"></textarea></div>
      <div class="form-row"><label>طريقة الدفع</label>
        <select name="payment">
          <option value="cash">Cash on Delivery</option>
          <option value="paypal">PayPal</option>
        </select>
      </div>
      <div class="flex">
        <button type="button" id="cancelBtn">إلغاء</button>
        <button type="submit">أرسل الطلب</button>
      </div>
      <p class="small">سيصلك إشعار بالإيميل عند إرسال الطلب.</p>
    </form>
  </div>
</div>

<script>
// ======================
// هنا تبدأ الأماكن التي يمكنك تعديلها بسهولة
// ======================

const products=[
  // كل منتج عبارة عن كائن:
  // قم بتغيير 'name' → اسم المنتج
  // قم بتغيير 'price' → السعر
  // قم بتغيير 'image' → رابط الصورة التي تريدها
  {id:1, name:"اسم المنتج 1", price:"اكتب السعر هنا", image:"https://via.placeholder.com/200?text=Perfume+1"},
  {id:2, name:"اسم المنتج 2", price:"اكتب السعر هنا", image:"https://via.placeholder.com/200?text=Perfume+2"},
  {id:3, name:"اسم المنتج 3", price:"اكتب السعر هنا", image:"https://via.placeholder.com/200?text=Perfume+3"},
  // ... كرر هذا حتى تصل إلى 50 منتج
];

// ======================
// لا تحتاج لتعديل أي شيء أسفل هذا السطر
// ======================

const productsDiv=document.getElementById('products');
function renderProducts(){
  productsDiv.innerHTML='';
  products.forEach(p=>{
    const card=document.createElement('div');
    card.className='card';
    card.innerHTML=`
      <img src="${p.image}" alt="${p.name}">
      <h3>${p.name}</h3>
      <p class="price">${p.price}</p>
      <button onclick="openOrder(${p.id})">اطلب الآن</button>
    `;
    productsDiv.appendChild(card);
  });
}
renderProducts();

const modalBg=document.getElementById('modalBg');
const modalTitle=document.getElementById('modalTitle');
const product_name=document.getElementById('product_name');
const product_price=document.getElementById('product_price');
const cancelBtn=document.getElementById('cancelBtn');
const orderForm=document.getElementById('orderForm');

function openOrder(id){
  const p=products.find(x=>x.id===id);
  modalTitle.textContent=`طلب: ${p.name} — ${p.price}`;
  product_name.value=p.name;
  product_price.value=p.price;
  modalBg.style.display='flex';
  modalBg.setAttribute('aria-hidden','false');
}
function closeModal(){modalBg.style.display='none';modalBg.setAttribute('aria-hidden','true');orderForm.reset();}
cancelBtn.addEventListener('click',closeModal);
modalBg.addEventListener('click',e=>{if(e.target===modalBg)closeModal();});

orderForm.addEventListener('submit',e=>{
  e.preventDefault();
  const formData={
    name: orderForm.customer_name.value,
    email: orderForm.customer_email.value,
    phone: orderForm.phone.value,
    address: orderForm.address.value,
    product: product_name.value,
    price: product_price.value,
    quantity: orderForm.quantity.value,
    notes: orderForm.notes.value
  };
  
  // ======================
  // ضع هنا رابط Google Script Web App أو Formspree لتلقي الطلبات
  // مثال:
  // fetch("YOUR_GOOGLE_SCRIPT_WEBAPP_URL", ...
  // ======================
  fetch("YOUR_GOOGLE_SCRIPT_WEBAPP_URL", {
    method:"POST",
    body: JSON.stringify(formData),
    headers: {'Content-Type':'application/json'}
  })
  .then(res=>res.json())
  .then(data=>{
    alert('تم إرسال الطلب! ستصلك رسالة تأكيد.');
    closeModal();
  })
  .catch(err=>{
    alert('حدث خطأ، حاول لاحقاً.');
    console.log(err);
  });
});
</script>

</body>
</html>
