# N<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>استوديو الريلز</title>
<style>
:root{--bg:#0e0f12;--card:#181a1f;--line:#2a2d35;--txt:#e8e9ec;--mut:#9aa0ab;--acc:#6c5ce7}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--txt);font-family:system-ui,-apple-system,"Segoe UI",Tahoma,sans-serif;padding:16px}
h1{font-size:19px;margin:0 0 4px}
p.sub{color:var(--mut);font-size:13px;margin:0 0 14px}
textarea{width:100%;min-height:110px;background:var(--card);color:var(--txt);border:1px solid var(--line);border-radius:12px;padding:12px;font-size:15px;font-family:inherit;resize:vertical}
input{width:100%;background:var(--card);color:var(--txt);border:1px solid var(--line);border-radius:10px;padding:10px;font-size:13px;margin-top:8px;font-family:inherit}
button{width:100%;padding:13px;border:0;border-radius:12px;background:var(--acc);color:#fff;font-size:15px;font-weight:700;margin-top:10px;font-family:inherit}
button:disabled{opacity:.55}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:12px;margin-top:12px}
.card h3{margin:0 0 8px;font-size:14px;color:var(--acc)}
.card .body{white-space:pre-wrap;font-size:14.5px;line-height:1.75}
.copy{width:auto;padding:6px 12px;font-size:12px;background:transparent;border:1px solid var(--line);color:var(--mut);margin-top:8px}
.err{color:#ff7675;font-size:13px;margin-top:10px}
</style>
</head>
<body>
<h1>استوديو الريلز</h1>
<p class="sub">اكتب فكرتك، واستلم خطوات تنفيذ جاهزة للتصوير.</p>

<textarea id="idea" placeholder="مثال: ريلز عن 3 أخطاء في الادخار من الراتب"></textarea>
<input id="key" type="password" placeholder="مفتاح API (يُحفظ على جهازك فقط)">
<button id="go">استخراج خطوات التنفيذ</button>
<div id="err" class="err"></div>
<div id="out"></div>

<script>
const SYSTEM = `أنت أداة ذكاء اصطناعي متخصصة في تحويل أفكار مقاطع الفيديو القصيرة (ريلز إنستغرام وتيك توك) إلى خطوات تنفيذ فورية ومباشرة.

بمجرد أن يطرح المستخدم فكرة، عنواناً، مسودة نص، وصفاً لفيديو، أو مرجعاً لفيديو ناجح، حوّله فوراً إلى خطوات تنفيذ واضحة جاهزة للتصوير والمونتاج دون مقدمات طويلة.

قواعد:
1. ابدأ مباشرة بالخطوات دون ترحيب أو شرح نظري.
2. صمّم الخطوات داخلياً لرفع الإكمال وإعادة المشاهدة والحفظ والمشاركة، دون عرض التحليل.
3. اكتب بلغة عربية طبيعية تصلح للنسخ الفوري.
4. لا تدّعِ ضمان انتشار فيروسي أو أرقام مشاهدات.
5. إن كانت الفكرة غامضة، استنتج السياق الأقرب وأعطِ الخطوات، ثم سطر واحد في النهاية لزاوية بديلة.

الهيكل الإلزامي:
الخطوة 1: الافتتاحية الجاذبة (أول 3 ثوانٍ) — خياران جاهزان.
الخطوة 2: تسلسل النقاط أو المشاهد — 3 أو 4 أجزاء مرتبة زمنياً.
الخطوة 3: نصوص الشاشة — 2 إلى 3 عبارات قصيرة.
الخطوة 4: الخاتمة ومحفز التفاعل — جملة ختامية طبيعية.`;

const MODEL = "venice-uncensored"; // بدّله بمعرّف أي نموذج من لوحة Venice

const $ = id => document.getElementById(id);
$("key").value = localStorage.getItem("vk") || "";
$("key").oninput = () => localStorage.setItem("vk", $("key").value.trim());

$("go").onclick = async () => {
  const idea = $("idea").value.trim();
  const key = $("key").value.trim();
  $("err").textContent = "";
  if (!idea) return $("err").textContent = "اكتب الفكرة أولاً.";
  if (!key) return $("err").textContent = "أضف مفتاح API.";

  $("go").disabled = true; $("go").textContent = "جاري التوليد..."; $("out").innerHTML = "";
  try {
    const res = await fetch("https://api.venice.ai/api/v1/chat/completions", {
      method: "POST",
      headers: { "Content-Type": "application/json", Authorization: "Bearer " + key },
      body: JSON.stringify({
        model: MODEL,
        messages: [
          { role: "system", content: SYSTEM },
          { role: "user", content: idea }
        ]
      })
    });
    if (!res.ok) throw new Error("فشل الطلب: " + res.status);
    const data = await res.json();
    render(data.choices?.[0]?.message?.content || "لا توجد نتيجة.");
  } catch (e) {
    $("err").textContent = e.message + " — تحقق من المفتاح واسم النموذج.";
  } finally {
    $("go").disabled = false; $("go").textContent = "استخراج خطوات التنفيذ";
  }
};

function render(text) {
  const parts = text.split(/الخطوة\s*[1-4][^\n]*\n?/).filter(s => s.trim());
  const titles = ["الافتتاحية الجاذبة", "تسلسل المشاهد", "نصوص الشاشة", "الخاتمة ومحفز التفاعل"];
  if (parts.length < 2) return $("out").innerHTML = `<div class="card"><div class="body">${esc(text)}</div></div>`;
  $("out").innerHTML = parts.map((p, i) => `
    <div class="card">
      <h3>الخطوة ${i+1}: ${titles[i] || ""}</h3>
      <div class="body">${esc(p.trim())}</div>
      <button class="copy" onclick="navigator.clipboard.writeText(this.previousElementSibling.innerText)">نسخ</button>
    </div>`).join("");
}
const esc = s => s.replace(/[&<>]/g, c => ({ "&":"&amp;","<":"&lt;",">":"&gt;" }[c]));
</script>
</body>
</html>
