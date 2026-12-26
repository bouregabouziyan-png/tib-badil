<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TIB EL BADIL - الطب البديل</title>
<style>
*{box-sizing:border-box}
body{font-family:system-ui,sans-serif;background:#f0f7f1;margin:0;padding:10px}
header{background:#0a6a3c;color:#fff;padding:16px;border-radius:18px;text-align:center}
header h1{margin:0;font-size:28px}
.badge{background:#fff;color:#0a6a3c;padding:6px 12px;border-radius:20px;display:inline-block;font-weight:700;margin-top:6px}
.steps{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:10px 0}
.step{background:#fff;border-radius:14px;padding:10px;text-align:center;border:2px solid #d1fae5}
.num{background:#16a34a;color:#fff;width:30px;height:30px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 6px;font-weight:800}
.card{background:#fff;border-radius:14px;padding:14px;margin:10px 0}
.order{background:#fff;border-radius:14px;padding:12px;margin:10px 0;border-right:6px solid #f59e0b;display:flex;gap:10px;align-items:flex-start}
.order.confirmed{border-color:#16a34a;background:#f0fdf4}
.order-left{flex:1}
.delbox{width:26px;height:26px;accent-color:#dc2626;cursor:pointer;flex-shrink:0;margin-top:4px}
.btn{padding:11px 12px;border:0;border-radius:10px;margin:3px;cursor:pointer;font-weight:800;font-size:15px}
.green{background:#16a34a;color:#fff;width:100%}
.blue{background:#e0e7ff}
.wa{background:#25D366;color:#fff}
.del{background:#dc2626;color:#fff}
.grey{background:#eee}
.active{background:#0a6a3c!important;color:#fff!important}
input,select{width:100%;padding:11px;border:1px solid #ddd;border-radius:10px;margin:5px 0}
.note{width:100%;padding:9px;border:1px solid #ddd;border-radius:8px;margin-top:6px}
#toast{position:fixed;top:12px;left:12px;right:12px;background:#16a34a;color:#fff;padding:14px;border-radius:12px;text-align:center;font-weight:800;display:none;z-index:999}
footer{background:#0f2a3d;color:#fff;border-radius:16px;padding:14px;text-align:center;margin-top:10px}
</style>
</head>
<body>
<div id="toast"></div>
<header>
<h1>🌿 TIB EL BADIL 🌿</h1>
<p>الطب البديل - 🌱 منتج طبيعي</p>
<span class="badge">🇩🇿 الجزائر - 58 ولاية</span>
<p>📞 المكتب : 0558007915 - <a href="tel:0558007915" style="color:#fff">📞 اتصل بالمكتب</a></p>
<button class="btn green" style="width:auto" onclick="askNotif()">🔔 تفعيل الاشعارات</button>
</header>

<div class="card" style="text-align:center"><h2 style="margin:0">كيفاش راح ينخدم ؟</h2><p style="margin:4px 0">سير العمل الكامل لتأكيد الطلب</p></div>
<div class="steps">
<div class="step"><div class="num">1</div><b>إضافة طلب جديد</b><br>إدخال الاسم والهاتف والولاية</div>
<div class="step"><div class="num">2</div><b>الاتصال بالزبون</b><br>مكالمة تأكيد للتأكد من الطلب</div>
<div class="step"><div class="num">3</div><b>الضغط على تأكيد + Yalidine</b><br>زر التأكيد وإرسال الطلب</div>
<div class="step"><div class="num">4</div><b>يظهر إشعار مع الجرس 🔔</b><br>تنبيه فوري في التطبيق</div>
<div class="step"><div class="num">5</div><b>ترسل رسالة واتساب للزبون 💬</b><br>رسالة تلقائية لتأكيد الطلب</div>
<div class="step"><div class="num">6</div><b>نسخ الطلب إلى Yalidine 🚚</b><br>إنشاء الطلب في Yalidine</div>
</div>

<div class="card"><b>📊 ملخص اليوم</b><br>📦 الكل : <span id="total">0</span> | ✅ المؤكدة : <span id="conf">0</span> | ⏳ في الانتظار : <span id="pend">0</span><br>💰 المبلغ المؤكد : <span id="money">0</span> دج<br><button class="btn blue" onclick="exportOrders()">📤 تصدير القائمة</button> <button class="btn del" onclick="deleteSelected()">🗑️ حذف المحدد</button> <button class="btn grey" onclick="selectAll()">☑️ تحديد الكل</button></div>

<div class="card"><b>🔍 الفلتر :</b><br><button class="btn grey filterBtn active" onclick="setFilter('all',this)">📦 الكل</button><button class="btn grey filterBtn" onclick="setFilter('confirmed',this)">✅ المؤكدة</button><button class="btn grey filterBtn" onclick="setFilter('new',this)">🆕 الجديدة</button></div>

<div class="card"><b>➕ طلب جديد</b><br><input id="n" placeholder="👤 الاسم الكامل - مثال محمد بن يوسف"><input id="p" placeholder="📞 رقم الهاتف - 0550 12 34 56"><select id="w"><option value="">📍 اختر الولاية</option><option>الجزائر - Alger</option><option>وهران - Oran</option><option>قسنطينة - Constantine</option><option>سطيف - Setif</option><option>بليدة - Blida</option><option>بسكرة - Biskra</option><option>مستغانم - Mostaganem</option><option>اخرى - Autre</option></select><input id="c" placeholder="🏠 البلدية - مثال باب الزوار"><div style="background:#f0fdf4;padding:10px;border-radius:10px;text-align:center"><b>2 منتجات - 3300 دج - الدفع عند الاستلام 💰</b></div><button class="btn green" onclick="add()">➕ إضافة طلبية</button></div>

<div id="list"></div>

<footer>
<p>📞 0558007915 للتواصل / الدعم</p>
<p>🚚 58 ولاية توصيل متوفر | 💰 الدفع عند الاستلام | 📦 منتجان 3300 دج</p>
<p>🌿 TIB EL BADIL</p>
</footer>

<script>
let currentFilter='all';
let selected=new Set();
function askNotif(){if('Notification' in window){Notification.requestPermission().then(function(p){if(p=='granted'){alert('🔔 تم تفعيل الاشعارات');}});}}
function showToast(m){let t=document.getElementById('toast');t.innerText=m;t.style.display='block';setTimeout(()=>{t.style.display='none';},4000);}
function showNotif(t,m){showToast(t+' - '+m);if('Notification' in window && Notification.permission=='granted'){try{new Notification(t,{body:m});}catch(e){}}if(navigator.vibrate){navigator.vibrate([200,100,200]);}}
function playBell(){try{let ctx=new (window.AudioContext||window.webkitAudioContext)();let o=ctx.createOscillator();let g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.frequency.value=880;o.start();o.stop(ctx.currentTime+0.6);setTimeout(()=>{let o2=ctx.createOscillator();o2.connect(g);o2.frequency.value=880;o2.start();o2.stop(ctx.currentTime+0.6);},700);}catch(e){}}
let orders=JSON.parse(localStorage.getItem('tib_vide_final')||'[]');
function save(){localStorage.setItem('tib_vide_final',JSON.stringify(orders));}
function setFilter(f,b){currentFilter=f;document.querySelectorAll('.filterBtn').forEach(x=>x.classList.remove('active'));b.classList.add('active');render();}
function exportOrders(){let txt='TIB EL BADIL - Liste\n';orders.forEach(o=>{txt+=o.id+' - '+o.name+' - '+o.phone+' - '+o.wilaya+' - '+o.amount+' DA - '+o.status+' - Note '+(o.note||'')+'\n';});if(navigator.clipboard){navigator.clipboard.writeText(txt);}let blob=new Blob([txt],{type:'text/plain'});let a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='commandes.txt';a.click();showToast('📤 تم تصدير القائمة');}
function saveNote(i,v){orders[i].note=v;save();}
function toggleSelect(idx,checked){if(checked){selected.add(idx);}else{selected.delete(idx);}}
function selectAll(){orders.forEach((o,i)=>selected.add(i));render();}
function deleteSelected(){if(selected.size==0){alert('🗑️ علم على الطلبيات لي حاب تحذفها في الخانة قدامها');return;}if(!confirm('🗑️ حذف '+selected.size+' طلبية محددة ؟')){return;}orders=orders.filter((o,i)=>!selected.has(i));selected.clear();save();render();showToast('🗑️ تم حذف الطلبيات المحددة');}
function sendWA(i){let o=orders[i];let msg='مرحبا '+o.name+' تم تأكيد طلبك ✅ 2 منتجات بـ '+o.amount+' دج - الدفع عند الاستلام - Yalidine 🚚 - مكتب Tib El Badil 0558007915 شكرا';window.open('https://wa.me/213'+o.phone+'?text='+encodeURIComponent(msg),'_blank');}
function confirmYal(i){let o=orders[i];o.status='confirmed';save();render();playBell();showNotif('✅ تم تأكيد الطلب بنجاح','👤 '+o.name+' - 📍 '+o.wilaya+' - 💰 '+o.amount+' دج');let txt='Commande '+o.id+' - '+o.name+' - '+o.wilaya+' - '+o.amount+' DA - Tel '+o.phone;if(navigator.clipboard){navigator.clipboard.writeText(txt);}window.open('https://yalidine.com','_blank');}
function del(i){if(!confirm('🗑️ حذف هذه الطلبية ؟')){return;}orders.splice(i,1);selected.clear();save();render();}
function render(){
let list=document.getElementById('list');list.innerHTML='';
let filt=orders.filter(o=>{if(currentFilter=='all')return true;if(currentFilter=='confirmed')return o.status=='confirmed';return o.status=='new';});
if(filt.length==0){list.innerHTML='<div class="card">📭 لا توجد طلبية - أضف طلبية جديدة ☝️</div>';}
filt.forEach(o=>{
let idx=orders.indexOf(o);
let label=o.status=='confirmed'?'✅ مؤكدة':'🆕 جديدة';
let checked=selected.has(idx)?'checked':'';
list.innerHTML+='<div class="order '+o.status+'"><input type="checkbox" class="delbox" title="حذف" '+checked+' onchange="toggleSelect('+idx+',this.checked)"><div class="order-left"><b>📦 '+o.id+' - 👤 '+o.name+' - 💰 '+o.amount+' دج</b><br>📍 '+o.wilaya+' - 📞 '+(o.phone||'بدون رقم')+' - '+label+'<br><input class="note" value="'+(o.note||'')+'" placeholder="📝 ملاحظة : عيطتلو ما جاوبش - عيطلي في العشية" onchange="saveNote('+idx+',this.value)"><br><a href="tel:'+o.phone+'"><button class="btn blue">📞 اتصال</button></a><button class="btn wa" onclick="sendWA('+idx+')">💬 واتساب الزبون</button><button class="btn green" style="width:auto" onclick="confirmYal('+idx+')">✅ تأكيد + 🚚 Yalidine</button><button class="btn del" onclick="del('+idx+')">🗑️ حذف</button></div></div>';
});
document.getElementById('total').innerText=orders.length;
document.getElementById('conf').innerText=orders.filter(o=>o.status=='confirmed').length;
document.getElementById('pend').innerText=orders.filter(o=>o.status!='confirmed').length;
document.getElementById('money').innerText=orders.filter(o=>o.status=='confirmed').reduce((s,o)=>s+o.amount,0);
}
function add(){
let n=document.getElementById('n').value.trim(),p=document.getElementById('p').value.trim(),w=document.getElementById('w').value,c=document.getElementById('c').value.trim();
if(!n){alert('👤 اكتب الاسم');return;}
if(p && orders.some(o=>o.phone==p)){alert('⚠️ هذا الرقم موجود من قبل : '+p);return;}
orders.unshift({id:'#'+Math.floor(1000+Math.random()*9000),name:n,phone:p,wilaya:w+' '+c,amount:3300,status:'new',note:''});
save();render();showNotif('➕ طلبية جديدة','👤 '+n+' - 📍 '+w);
document.getElementById('n').value='';document.getElementById('p').value='';document.getElementById('c').value='';
}
render();
if('Notification' in window && Notification.permission=='default'){setTimeout(askNotif,1000);}
</script>
</body>
</html>
