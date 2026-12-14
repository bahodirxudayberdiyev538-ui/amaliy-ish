
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ColorLab — OKLCH, HSL & Fluid Typography</title>
<style>
:root{
 --bg:#f6f5fb;
 --surface:#ffffff;
 --text:#22213a;
 --muted:#77768b;
 --line:#e9e7f1;
 --accent:#7755e9;
 --soft:#f0ecff;
 --shadow:0 12px 35px rgba(43,31,90,.07);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:85px}
body{
 font-family:Inter,"Segoe UI",Arial,sans-serif;
 background:var(--bg);color:var(--text);
 line-height:1.7;transition:.3s;
}
body.dark{
 --bg:#111321;--surface:#1d2031;
 --text:#f3f1ff;--muted:#aaa8bf;
 --line:#33344b;--soft:#292443;
 --shadow:0 12px 35px #0003;
}
header{
 position:sticky;top:0;z-index:50;
 display:flex;align-items:center;justify-content:space-between;
 gap:15px;padding:14px 6%;
 background:var(--surface);
 border-bottom:1px solid var(--line);
}
.logo{font-size:21px;font-weight:900;letter-spacing:-1px}
.logo span{color:var(--accent)}
nav{display:flex;gap:19px}
nav a{font-size:12px;font-weight:700;color:var(--muted);text-decoration:none}
nav a:hover{color:var(--accent)}
button{font:inherit;cursor:pointer}
.header-actions{display:flex;gap:8px}
.btn-light{
 border:1px solid var(--line);background:var(--surface);
 color:var(--text);border-radius:10px;padding:9px 13px;
}
.menu{display:none}
.hero{
 padding:90px 8%;color:white;
 background:linear-gradient(125deg,#201847,#5636b8,#a26deb);
 position:relative;overflow:hidden;
}
.hero:after{
 content:"";position:absolute;right:-80px;top:-150px;
 width:480px;height:480px;border:75px solid #ffffff19;
 border-radius:50%;
}
.hero-content{max-width:820px;position:relative;z-index:1}
.eyebrow{font-size:12px;letter-spacing:3px;font-weight:850;color:#d9cfff}
.hero h1{font-size:clamp(36px,6vw,68px);line-height:1.12;
 margin:20px 0;letter-spacing:-2px}
.hero p{max-width:700px;color:#e8e1ff}
.hero-btn{
 display:inline-block;margin-top:27px;padding:13px 23px;
 border-radius:11px;background:white;color:#5939b9;
 text-decoration:none;font-weight:850;
}
.container{max-width:1180px;margin:auto;padding:65px 25px}
.heading{margin-bottom:27px}
.heading small{color:var(--accent);font-weight:850;letter-spacing:2px}
.heading h2{font-size:clamp(25px,3vw,36px);line-height:1.3;margin:9px 0}
.heading p{color:var(--muted);max-width:850px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:20px}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}
.card{
 background:var(--surface);border:1px solid var(--line);
 border-radius:17px;padding:24px;box-shadow:var(--shadow);
}
.card h3{font-size:19px;margin-bottom:12px}
.card p{font-size:14px;color:var(--muted);margin-bottom:10px}
.label{
 display:inline-block;padding:5px 11px;border-radius:30px;
 color:var(--accent);background:var(--soft);
 font-size:11px;font-weight:850;margin-top:9px;
}
.formula{
 text-align:center;background:var(--soft);color:var(--accent);
 font-size:clamp(19px,3vw,27px);font-weight:900;
 padding:20px;border-radius:12px;margin:17px 0;
 overflow-wrap:anywhere;
}
.note{
 padding:18px 22px;background:var(--soft);
 border-left:4px solid var(--accent);
 border-radius:9px;margin:22px 0;
}
.note strong{color:var(--accent)}
.demo-color{
 height:160px;border-radius:13px;margin:15px 0;
 background:oklch(65% .18 280);
}
.color-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:8px}
.swatch{height:65px;border-radius:9px;border:1px solid #8883}
.field{margin:16px 0}
.field label{
 display:flex;justify-content:space-between;gap:8px;
 font-size:13px;font-weight:750;margin-bottom:5px;
}
input[type=range]{width:100%;accent-color:var(--accent)}
input[type=number]{
 width:100%;padding:11px;border-radius:9px;
 border:1px solid var(--line);background:var(--bg);color:var(--text);
}
.output{
 padding:13px;background:var(--bg);border-radius:9px;
 color:var(--accent);font-family:monospace;
 overflow-wrap:anywhere;font-size:13px;
}
.action{
 border:0;background:var(--accent);color:white;
 padding:12px 20px;border-radius:10px;font-weight:800;
}
.action:hover{opacity:.85}
.preview{
 background:var(--bg);border:1px solid var(--line);
 border-radius:12px;padding:25px;margin:18px 0;
 overflow:hidden;
}
.preview-title{font-weight:900;line-height:1.2}
.preview p{margin-top:13px}
.viewport{
 width:100%;padding:15px;background:var(--soft);
 border-radius:10px;color:var(--accent);font-weight:800;
 text-align:center;
}
.table-wrap{overflow-x:auto;border:1px solid var(--line);
 border-radius:14px;background:var(--surface)}
table{width:100%;border-collapse:collapse;min-width:680px}
th,td{padding:15px;text-align:left;font-size:13px;
 border-bottom:1px solid var(--line)}
th{background:var(--soft);color:var(--accent)}
td:first-child{font-weight:800}
.quiz-q{padding:19px 0;border-bottom:1px solid var(--line)}
.quiz-q label{display:block;font-size:14px;color:var(--muted);padding:6px}
.quiz-q input{accent-color:var(--accent);margin-right:7px}
#result{display:none;background:var(--soft);padding:20px;
 margin-top:20px;border-radius:12px}
.conclusion{
 background:linear-gradient(120deg,#24194f,#7655d7);
 color:white;border-radius:18px;padding:35px;
}
.conclusion p{color:#e7dfff;margin-top:12px}
footer{
 text-align:center;background:var(--surface);
 border-top:1px solid var(--line);padding:30px;color:var(--muted);
 font-size:13px;
}
.progress{position:fixed;top:0;left:0;height:3px;
 background:#a18dfb;width:0;z-index:100}
@media(max-width:850px){
 nav{display:none;position:absolute;top:65px;left:0;right:0;
 background:var(--surface);padding:20px;flex-direction:column}
 nav.open{display:flex}
 .menu{display:block}
 .grid3{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px){
 .grid,.grid3{grid-template-columns:1fr}
 .hero{padding:65px 7%}
 .container{padding:45px 17px}
}
@media print{
 header,.progress,.no-print,footer{display:none!important}
 body{background:white;color:black}
 .container{padding:20px 0}
 .card{box-shadow:none;break-inside:avoid}
}
</style>
</head>
<body>

<div class="progress" id="progress"></div>

<header>
 <a class="logo">COLOR<span>LAB.</span></a>
 <nav id="nav">
  <a href="#intro">Kirish</a>
  <a href="#oklch">OKLCH</a>
  <a href="#hsl">HSL</a>
  <a href="#fluid">Fluid Type</a>
  <a href="#compare">Taqqoslash</a>
  <a href="#test">Test</a>
 </nav>
 <div class="header-actions">
  <button class="btn-light" onclick="theme()">◐</button>
  <button class="btn-light menu" onclick="document.getElementById('nav').classList.toggle('open')">☰</button>
 </div>
</header>

<section class="hero">
 <div class="hero-content">
  <div class="eyebrow">MODERN CSS • DESIGN SYSTEMS</div>
  <h1>Ranglar va tipografiyaning yangi avlodi</h1>
  <p>OKLCH va HSL rang modellari hamda CSS clamp() yordamida Fluid Typography texnologiyasining nazariy, amaliy va qiyosiy tahlili.</p>
  <a class="hero-btn" href="#intro">Tadqiqotni boshlash →</a>
 </div>
</section>

<section class="container" id="intro">
 <div class="heading">
  <small>01 — KIRISH</small>
  <h2>Rang modellari va moslashuvchan tipografiya</h2>
  <p>Zamonaviy veb-dizaynda ranglar va shrift o‘lchamlari interfeysning estetikasi, o‘qilishi, foydalanish qulayligi va turli ekranlarga moslashishida muhim ahamiyatga ega.</p>
 </div>
 <div class="grid">
  <div class="card">
   <h3>OKLCH va HSL nima?</h3>
   <p>OKLCH va HSL — ranglarni matematik parametrlar yordamida ifodalash modellari. HSL rangni tus, to‘yinganlik va yorug‘lik asosida, OKLCH esa perceptual lightness, chroma va hue asosida ifodalaydi.</p>
   <span class="label">CSS COLOR MODELS</span>
  </div>
  <div class="card">
   <h3>Fluid Typography nima?</h3>
   <p>Fluid Typography — ekran kengligi o‘zgarganda shrift o‘lchamining ham muayyan chegaralarda avtomatik o‘zgarishi. CSS clamp() funksiyasi bu jarayonni boshqarishga yordam beradi.</p>
   <span class="label">RESPONSIVE TYPOGRAPHY</span>
  </div>
 </div>
 <div class="note"><strong>Tadqiqot maqsadi:</strong> OKLCH va HSL rang modellarining imkoniyatlarini solishtirish, clamp() funksiyasining moslashuvchan tipografiyadagi o‘rnini tahlil qilish va ularning UI/UX dizayndagi amaliy samaradorligini ko‘rsatish.</div>
</section>

<section class="container" id="oklch">
 <div class="heading">
  <small>02 — OKLCH COLOR MODEL</small>
  <h2>OKLCH rang modeli</h2>
  <p>OKLCH — ranglarni inson ko‘zining idrokiga yaqinroq tarzda boshqarish uchun ishlab chiqilgan perceptual rang modeli. U OKLab rang fazosining silindrik ko‘rinishidir.</p>
 </div>
 <div class="card">
  <h3>OKLCH sintaksisi</h3>
  <div class="formula">oklch(L C H)</div>
  <p><b>L — Lightness:</b> rangning idrok etiladigan yorqinligi. Odatda 0 dan 1 gacha yoki 0% dan 100% gacha ifodalanadi.</p>
  <p><b>C — Chroma:</b> rangning to‘yinganlik darajasi. Qiymat ortishi bilan rang yanada to‘yingan ko‘rinadi.</p>
  <p><b>H — Hue:</b> rang tusi, odatda 0°–360° burchak bilan ifodalanadi.</p>
  <div class="demo-color" id="okPreview"></div>
  <h3>Interaktiv OKLCH laboratoriyasi</h3>
  <div class="field">
   <label>Lightness (L) <span id="lval">65%</span></label>
   <input id="light" type="range" min="0" max="100" value="65">
  </div>
  <div class="field">
   <label>Chroma (C) <span id="cval">0.18</span></label>
   <input id="chroma" type="range" min="0" max="0.4" step="0.01" value="0.18">
  </div>
  <div class="field">
   <label>Hue (H) <span id="hval">280°</span></label>
   <input id="hue" type="range" min="0" max="360" value="280">
  </div>
  <div class="output" id="okCode">oklch(65% 0.18 280)</div>
  <button class="action" style="margin-top:13px" onclick="copyCode('okCode')">CSS kodini nusxalash</button>
 </div>
 <div class="grid" style="margin-top:20px">
  <div class="card">
   <h3>OKLCH afzalliklari</h3>
   <p>• Yorqinlikni idrokka mos boshqarish.</p>
   <p>• Rang palitralarini izchil yaratish.</p>
   <p>• Bir xil Lightness qiymatida ranglarni muvozanatliroq ko‘rsatish.</p>
   <p>• Keng rang diapazonini ifodalash imkoniyati.</p>
  </div>
  <div class="card">
   <h3>Cheklovlari</h3>
   <p>• Ba'zi rang qiymatlari ayrim ekran yoki rang diapazonlarida mavjud bo‘lmasligi mumkin.</p>
   <p>• Katta Chroma qiymatlari gamut chegarasidan chiqishi mumkin.</p>
   <p>• Eski brauzerlar uchun fallback ranglar kerak bo‘lishi mumkin.</p>
  </div>
 </div>
</section>

<section class="container" id="hsl">
 <div class="heading">
  <small>03 — HSL COLOR MODEL</small>
  <h2>HSL rang modeli</h2>
  <p>HSL modeli rangni Hue, Saturation va Lightness parametrlariga ajratadi. U dizaynerlar uchun tushunarli va ranglarni tez tanlashda qulay model hisoblanadi.</p>
 </div>
 <div class="card">
  <h3>HSL sintaksisi</h3>
  <div class="formula">hsl(H S L)</div>
  <p><b>H — Hue:</b> rang tusi, 0°–360°.</p>
  <p><b>S — Saturation:</b> rang to‘yinganligi, 0%–100%.</p>
  <p><b>L — Lightness:</b> yorug‘lik darajasi, 0%–100%.</p>
  <div class="demo-color" id="hslPreview" style="background:hsl(260 75% 60%)"></div>
  <h3>Interaktiv HSL laboratoriyasi</h3>
  <div class="field">
   <label>Hue <span id="hh">260°</span></label>
   <input id="hueH" type="range" min="0" max="360" value="260">
  </div>
  <div class="field">
   <label>Saturation <span id="ss">75%</span></label>
   <input id="sat" type="range" min="0" max="100" value="75">
  </div>
  <div class="field">
   <label>Lightness <span id="ll">60%</span></label>
   <input id="lit" type="range" min="0" max="100" value="60">
  </div>
  <div class="output" id="hslCode">hsl(260 75% 60%)</div>
  <button class="action" style="margin-top:13px" onclick="copyCode('hslCode')">CSS kodini nusxalash</button>
 </div>
 <div class="grid" style="margin-top:20px">
  <div class="card">
   <h3>HSL afzalliklari</h3>
   <p>• Sintaksisi sodda va tushunarli.</p>
   <p>• Rang tusini alohida o‘zgartirish mumkin.</p>
   <p>• CSS gradient va animatsiyalarda qulay.</p>
   <p>• Ko‘plab zamonaviy brauzerlarda qo‘llab-quvvatlanadi.</p>
  </div>
  <div class="card">
   <h3>HSL cheklovlari</h3>
   <p>• Bir xil Lightness har doim bir xil idrok etiladigan yorqinlikni bermaydi.</p>
   <p>• Turli ranglar vizual jihatdan notekis ko‘rinishi mumkin.</p>
   <p>• Palitralarni muvozanatli tuzish qo‘shimcha sozlashni talab qiladi.</p>
  </div>
 </div>
</section>

<section class="container" id="fluid">
 <div class="heading">
  <small>04 — FLUID TYPOGRAPHY</small>
  <h2>Fluid Typography va clamp() funksiyasi</h2>
  <p>Fluid Typography — matn o‘lchamining ekran kengligiga qarab moslashuvchan o‘zgarishidir. Bu usul mobil telefon, planshet va kompyuterda bir xil dizayn tizimini saqlashga yordam beradi.</p>
 </div>
 <div class="card">
  <h3>CSS clamp() funksiyasi</h3>
  <div class="formula">clamp(minimum, preferred, maximum)</div>
  <p><b>Minimum:</b> shriftning eng kichik ruxsat etilgan o‘lchami.</p>
  <p><b>Preferred:</b> viewport kengligiga bog‘liq moslashuvchan qiymat.</p>
  <p><b>Maximum:</b> shriftning eng katta ruxsat etilgan o‘lchami.</p>
  <div class="note"><strong>Misol:</strong> clamp(24px, 5vw, 60px) — shrift 24px dan kichik, 60px dan katta bo‘lmaydi, oraliqda esa 5vw qiymatiga moslashadi.</div>
 </div>
 <div class="grid" style="margin-top:20px">
  <div class="card">
   <h3>Interaktiv Fluid Typography</h3>
   <p>Ekran kengligini o‘zgartirib, sarlavhaning o‘zgarishini kuzating.</p>
   <div class="field">
    <label>Viewport kengligi <span id="vwLabel">900 px</span></label>
    <input id="viewport" type="range" min="320" max="1600" value="900">
   </div>
   <div class="viewport" id="viewportText">900 px</div>
   <div class="preview" id="typePreview">
    <div class="preview-title" id="fluidTitle"
    style="font-size:clamp(24px,5vw,60px)">
    Zamonaviy dizayn va tipografiya
    </div>
    <p>Bu matn Fluid Typography texnologiyasi yordamida turli ekran o‘lchamlariga moslashadi.</p>
   </div>
   <div class="output" id="fluidCode">font-size: clamp(24px, 5vw, 60px);</div>
  </div>
  <div class="card">
   <h3>clamp() ning afzalliklari</h3>
   <p>• Media querylar sonini kamaytiradi.</p>
   <p>• Turli ekranlarda shrift o‘lchamini moslashtiradi.</p>
   <p>• Matnning haddan tashqari kichik yoki katta bo‘lishini cheklaydi.</p>
   <p>• Responsive dizaynni soddalashtiradi.</p>
   <p>• Sarlavha va matnlar uchun yagona tipografik tizim yaratadi.</p>
   <span class="label">RESPONSIVE DESIGN</span>
  </div>
 </div>
</section>

<section class="container" id="compare">
 <div class="heading">
  <small>05 — COMPARATIVE ANALYSIS</small>
  <h2>Qiyosiy jadval</h2>
  <p>OKLCH, HSL va Fluid Typography texnologiyalarining imkoniyatlari va vazifalari taqqoslanadi.</p>
 </div>
 <div class="table-wrap">
  <table>
   <thead>
    <tr><th>Mezon</th><th>OKLCH</th><th>HSL</th><th>clamp() / Fluid Type</th></tr>
   </thead>
   <tbody>
    <tr><td>Asosiy vazifa</td><td>Rangni perceptual boshqarish</td><td>Rangni HSL parametrlarida boshqarish</td><td>Shriftni moslashuvchan boshqarish</td></tr>
    <tr><td>Parametrlari</td><td>L, C, H</td><td>H, S, L</td><td>Min, preferred, max</td></tr>
    <tr><td>O‘lchov</td><td>Lightness, Chroma, Hue</td><td>Hue, Saturation, Lightness</td><td>CSS uzunlik va viewport birliklari</td></tr>
    <tr><td>Asosiy ustunlik</td><td>Idrokka yaqinroq rang nazorati</td><td>Soddalik va tushunarlilik</td><td>Avtomatik moslashuv</td></tr>
    <tr><td>Kamchiligi</td><td>Gamut va fallback masalalari</td><td>Idrok yorqinligi notekisligi</td><td>Qiymatlarni to‘g‘ri hisoblash zarurati</td></tr>
    <tr><td>UI/UX qo‘llanishi</td><td>Rang tizimi, tema, palitra</td><td>Oddiy rang sozlash</td><td>Responsive tipografiya</td></tr>
    <tr><td>Natija</td><td>Muvozanatli rang palitrasi</td><td>Boshqarish oson ranglar</td><td>Turli ekranlarda qulay matn</td></tr>
   </tbody>
  </table>
 </div>
 <div class="note"><strong>Qiyosiy xulosa:</strong> OKLCH ranglarning idrok etilishidagi muvozanatni yaxshiroq boshqarishga yordam beradi. HSL sodda va tushunarli rang tanlash modelidir. clamp() esa matn o‘lchamini moslashuvchan boshqaradi. Uchala texnologiya birgalikda zamonaviy va responsive dizayn tizimini yaratishda foydalidir.</div>
</section>

<section class="container">
 <div class="heading">
  <small>06 — ANALITIK SHARH</small>
  <h2>Nazariy va amaliy tahlil</h2>
 </div>
 <div class="card">
  <h3>1. OKLCH va HSL modellarining UI/UX ga ta'siri</h3>
  <p>Ranglar interfeysning vizual identifikatsiyasini shakllantiradi. HSL dizaynerga rang tusini, to‘yinganligini va yorug‘ligini boshqarish imkonini beradi. Biroq HSLdagi bir xil Lightness qiymatlari turli ranglarda inson ko‘ziga bir xil yorqinlikda ko‘rinmaydi. OKLCH esa perceptual rang fazosiga asoslanganligi sababli ranglar orasidagi yorqinlik va to‘yinganlik munosabatlarini izchilroq boshqarishga imkon beradi.</p>
  <h3>2. Fluid Typography ning ahamiyati</h3>
  <p>Bugungi kunda veb-saytlardan turli o‘lchamdagi ekranlarda foydalaniladi. Faqat qat'iy piksel qiymatlariga asoslangan tipografiya ayrim qurilmalarda noqulay ko‘rinishi mumkin. clamp() funksiyasi minimal, moslashuvchan va maksimal qiymatlarni belgilab, matnning ekran kengligiga mos ravishda o‘zgarishini ta'minlaydi.</p>
  <h3>3. Texnologiyalarni birgalikda qo‘llash</h3>
  <p>OKLCH yordamida rang palitrasini, HSL yordamida sodda rang o‘zgarishlarini, clamp() yordamida esa matn o‘lchamlarini boshqarish mumkin. Natijada foydalanuvchiga qulay, estetik va turli qurilmalarga moslashuvchan interfeys yaratiladi.</p>
 </div>
</section>

<section class="container">
 <div class="conclusion">
  <div class="eyebrow">YAKUNIY XULOSA</div>
  <h2 style="font-size:30px;margin-top:12px">Zamonaviy dizayn — aniqlik va moslashuvchanlik uyg‘unligi</h2>
  <p>O‘tkazilgan tahlil natijasida OKLCH va HSL rang modellarining har biri o‘ziga xos afzalliklarga ega ekanligi aniqlandi. HSL sodda rang boshqaruvi bilan ajralib tursa, OKLCH insonning vizual idrokiga yaqinroq ranglarni yaratishga imkon beradi. Fluid Typography esa clamp() funksiyasi orqali matn o‘lchamini ekran kengligiga moslashtiradi.</p>
  <p>Ushbu texnologiyalarni birgalikda qo‘llash orqali ranglar uyg‘unligi, matn o‘qilishi, vizual qulaylik va responsive dizayn sifatini oshirish mumkin.</p>
 </div>
</section>

<section class="container" id="test">
 <div class="heading">
  <small>07 — KNOWLEDGE CHECK</small>
  <h2>Bilimingizni sinab ko‘ring</h2>
  <p>5 ta savolga javob bering va natijangizni aniqlang.</p>
 </div>
 <div class="card">
  <form id="quiz">
   <div class="quiz-q">
    <h3>1. OKLCH modelida qaysi parametr yorqinlikni ifodalaydi?</h3>
    <label><input type="radio" name="q1" value="1"> Lightness</label>
    <label><input type="radio" name="q1" value="0"> Chroma</label>
    <label><input type="radio" name="q1" value="0"> Hue</label>
   </div>
   <div class="quiz-q">
    <h3>2. HSL modelida Saturation nimani bildiradi?</h3>
    <label><input type="radio" name="q2" value="0"> Rang tusi</label>
    <label><input type="radio" name="q2" value="1"> Rang to‘yinganligi</label>
    <label><input type="radio" name="q2" value="0"> Ekran kengligi</label>
   </div>
   <div class="quiz-q">
    <h3>3. clamp() funksiyasi nechta asosiy argument qabul qiladi?</h3>
    <label><input type="radio" name="q3" value="1"> 3 ta</label>
    <label><input type="radio" name="q3" value="0"> 2 ta</label>
    <label><input type="radio" name="q3" value="0"> 5 ta</label>
   </div>
   <div class="quiz-q">
    <h3>4. Fluid Typography nima uchun ishlatiladi?</h3>
    <label><input type="radio" name="q4" value="0"> Rasmlarni tahrirlash</label>
    <label><input type="radio" name="q4" value="1"> Shriftni ekran o‘lchamiga moslashtirish</label>
    <label><input type="radio" name="q4" value="0"> Rangni o‘zgartirish</label>
   </div>
   <div class="quiz-q">
    <h3>5. OKLCH qaysi rang fazosiga asoslangan?</h3>
    <label><input type="radio" name="q5" value="1"> OKLab</label>
    <label><input type="radio" name="q5" value="0"> RGB</label>
    <label><input type="radio" name="q5" value="0"> CMYK</label>
   </div>
   <button class="action" type="submit">Natijani hisoblash</button>
  </form>
  <div id="result"></div>
 </div>
</section>

<section class="container">
 <div class="card">
  <h3>Foydalanilgan ilmiy va texnik manbalar</h3>
  <ol style="padding-left:22px;color:var(--muted);font-size:14px">
   <li>CSS Color Module Level 4. W3C.</li>
   <li>CSS Color Module Level 5. W3C.</li>
   <li>CSS Values and Units Module Level 4. W3C.</li>
   <li>CSS Working Group. CSS Color 4: OKLab and OKLCH.</li>
   <li>MDN Web Docs. CSS color values: oklch(), hsl().</li>
   <li>MDN Web Docs. CSS clamp() function.</li>
   <li>Marcotte, E. (2011). Responsive Web Design. A Book Apart.</li>
  </ol>
 </div>
</section>

<footer>
 <div class="logo">COLOR<span>LAB.</span></div>
 <p>OKLCH • HSL • Fluid Typography</p>
 <p>Interaktiv o‘quv va analitik platforma | 2026</p>
</footer>

<script>
function theme(){
 document.body.classList.toggle('dark');
 localStorage.setItem('colorTheme',
 document.body.classList.contains('dark')?'dark':'light');
}
if(localStorage.getItem('colorTheme')==='dark')
 document.body.classList.add('dark');

window.addEventListener('scroll',()=>{
 let max=document.documentElement.scrollHeight-innerHeight;
 document.getElementById('progress').style.width=
 (max>0?scrollY/max*100:0)+'%';
});

function copyCode(id){
 let value=document.getElementById(id).textContent;
 if(navigator.clipboard && window.isSecureContext){
  navigator.clipboard.writeText(value).then(()=>alert('CSS kodi nusxalandi!'))
  .catch(()=>prompt('Kodni nusxalang:',value));
 }else{
  prompt('Kodni nusxalang:',value);
 }
}

// OKLCH
const light=document.getElementById('light');
const chroma=document.getElementById('chroma');
const hue=document.getElementById('hue');
function updateOK(){
 let l=light.value,c=Number(chroma.value),h=hue.value;
 let code=`oklch(${l}% ${c.toFixed(2)} ${h})`;
 document.getElementById('okPreview').style.background=code;
 document.getElementById('okCode').textContent=code;
 document.getElementById('lval').textContent=l+'%';
 document.getElementById('cval').textContent=c.toFixed(2);
 document.getElementById('hval').textContent=h+'°';
}
[light,chroma,hue].forEach(x=>x.addEventListener('input',updateOK));
updateOK();

// HSL
const hueH=document.getElementById('hueH');
const sat=document.getElementById('sat');
const lit=document.getElementById('lit');
function updateHSL(){
 let h=hueH.value,s=sat.value,l=lit.value;
 let code=`hsl(${h} ${s}% ${l}%)`;
 document.getElementById('hslPreview').style.background=code;
 document.getElementById('hslCode').textContent=code;
 document.getElementById('hh').textContent=h+'°';
 document.getElementById('ss').textContent=s+'%';
 document.getElementById('ll').textContent=l+'%';
}
[hueH,sat,lit].forEach(x=>x.addEventListener('input',updateHSL));
updateHSL();

// FLUID TYPOGRAPHY
const viewport=document.getElementById('viewport');
function updateFluid(){
 let w=Number(viewport.value);
 let vw=w/100*5;
 let size=Math.max(24,Math.min(60,vw));
 document.getElementById('vwLabel').textContent=w+' px';
 document.getElementById('viewportText').textContent=w+' px';
 document.getElementById('fluidTitle').style.fontSize=size+'px';
 document.getElementById('fluidCode').textContent=
 'font-size: clamp(24px, 5vw, 60px); /* hisoblangan: '+size.toFixed(1)+'px */';
}
viewport.addEventListener('input',updateFluid);
updateFluid();

// QUIZ
document.getElementById('quiz').addEventListener('submit',e=>{
 e.preventDefault();
 let score=0;
 for(let i=1;i<=5;i++){
  let a=document.querySelector('input[name="q'+i+'"]:checked');
  if(!a){alert('Barcha savollarga javob bering!');return}
  score+=Number(a.value);
 }
 let result=document.getElementById('result');
 result.style.display='block';
 result.innerHTML='<h3>Natijangiz: '+score+'/5</h3><p>'+
 (score===5?'Ajoyib! Barcha savollarga to‘g‘ri javob berdingiz!':
 score>=3?'Yaxshi! Mavzuni yaxshi tushungansiz.':
 'Mavzularni yana bir bor o‘rganib chiqing.')+'</p>';
 result.scrollIntoView({behavior:'smooth',block:'nearest'});
});
</script>
</body>
</html>
