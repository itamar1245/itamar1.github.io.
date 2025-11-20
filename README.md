# itamar1.github.io.
יוצר מבחנים מטקסט
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>מערכת מבחנים חכמה</title>

<!-- ספריות חיצוניות -->
<script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-firestore-compat.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/emailjs-com@3.2.0/dist/email.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; padding: 20px; color:#111; }
.container { max-width: 1200px; margin: 0 auto; }
.header { display:flex; justify-content:space-between; align-items:center; margin-bottom:24px; gap:12px; }
h1 { color:white; font-size:2rem; text-shadow: 1px 1px 3px rgba(0,0,0,0.2); }
.mode-toggle { background:white; border-radius:24px; padding:6px; display:flex; gap:6px; box-shadow:0 6px 18px rgba(0,0,0,0.12); }
.mode-btn { background:transparent; border:none; padding:8px 14px; border-radius:20px; font-weight:700; color:#667eea; cursor:pointer; }
.mode-btn.active { background: linear-gradient(135deg,#667eea,#764ba2); color:#fff; }
.card { background:#fff; border-radius:12px; padding:20px; box-shadow:0 10px 28px rgba(0,0,0,0.12); margin-bottom:18px; }
.controls { display:flex; gap:12px; flex-wrap:wrap; }
.label { display:block; margin-bottom:8px; font-weight:700; color:#333; }
textarea, input, select { width:100%; padding:10px; border:2px solid #eee; border-radius:8px; font-size:15px; }
textarea { min-height:160px; resize:vertical; }
.file-upload-area { border:2px dashed #667eea; padding:18px; border-radius:10px; text-align:center; cursor:pointer; background:#fbfdff; }
.file-upload-area.has-file { background:#eef7ff; border-color:#764ba2; }
.quiz-question { background:#fbfbff; padding:12px; margin:12px 0; border-radius:10px; border-right:4px solid #667eea; }
.context-box { background:#fff; padding:12px; border-radius:8px; border-right:3px solid #4caf50; margin-top:10px; }
.options label { display:flex; align-items:flex-start; padding:10px; margin:8px 0; border-radius:8px; border:2px solid #eee; cursor:pointer; background:#fff; }
button.primary { background:linear-gradient(135deg,#667eea,#764ba2); color:#fff; border:none; padding:10px 16px; border-radius:8px; cursor:pointer; font-weight:700; }
.small { font-size:0.9rem; color:#666; }
.result { padding:14px; border-radius:10px; font-weight:800; text-align:center; margin-top:12px; }
.result.good { background:#c8e6c9; color:#2e7d32; }
.result.medium { background:#fff9c4; color:#f57f17; }
.result.poor { background:#ffcdd2; color:#c62828; }
@media(max-width:780px){ .header{flex-direction:column;align-items:flex-start;} .controls{flex-direction:column;} }
</style>
</head>
<body>
<div class="container">
  <div class="header">
    <h1>🎓 מערכת מבחנים חכמה</h1>
    <div class="mode-toggle">
      <button class="mode-btn active" id="btnCreate">יצירת מבחן</button>
      <button class="mode-btn" id="btnTake">ביצוע מבחן</button>
    </div>
  </div>

  <!-- Create -->
  <div id="createSection" class="card">
    <h2>צור מבחן חדש</h2>

    <div style="display:flex;gap:10px;align-items:center;margin-bottom:12px;flex-wrap:wrap">
      <div class="controls">
        <button class="primary" id="btnGenerateAI">✨ הפקת שאלות (AI)</button>
        <button class="primary" id="btnSaveCloud">☁️ שמירה לענן</button>
        <button class="primary" id="btnExportPDF">⬇️ ייצוא ל-PDF</button>
      </div>
      <div style="margin-left:auto;display:flex;gap:8px;align-items:center">
        <label class="small">טיימר (דקות)</label>
        <input type="number" id="quizTimerMinutes" value="0" min="0" style="width:90px" />
      </div>
    </div>

    <div style="display:flex;gap:12px;flex-wrap:wrap">
      <div style="flex:1;min-width:300px">
        <label class="label">מקור הטקסט</label>
        <div style="display:flex;gap:8px;margin-bottom:8px">
          <button id="tabPaste" class="mode-btn active">📝 הדבק טקסט</button>
          <button id="tabFile" class="mode-btn">📁 העלאה</button>
        </div>
        <div id="pasteTab">
          <textarea id="textInput" placeholder="הדבק כאן טקסט מפורט - מומלץ לפחות כמה פסקאות כדי לייצר שאלות טובות..."></textarea>
        </div>
        <div id="fileTab" style="display:none">
          <div class="file-upload-area" id="fileUploadArea">לחץ/גרור קובץ (TXT, PDF)</div>
          <input type="file" id="fileInput" accept=".txt,application/pdf" style="display:none" />
          <div id="fileStatus" class="small" style="margin-top:8px">לא הועלה קובץ</div>
        </div>
      </div>

      <div style="width:260px">
        <label class="label">גיל הנבחנים</label>
        <select id="ageSelect">
          <option value="5-9">5-9</option>
          <option value="10-15">10-15</option>
          <option value="16-20" selected>16-20</option>
          <option value="21+">21+</option>
        </select>

        <label class="label" style="margin-top:12px">מספר שאלות</label>
        <input type="number" id="numQuestions" value="8" min="3" max="30" />

        <label class="label" style="margin-top:12px">כותרת המבחן</label>
        <input id="quizTitle" placeholder="כותרת המבחן" />
      </div>
    </div>

    <div style="margin-top:14px;display:flex;gap:8px;flex-wrap:wrap">
      <button class="primary" id="btnCreateQuiz">✨ צור מבחן</button>
      <button id="btnClear" style="padding:10px 14px">נקה</button>
    </div>

    <div id="quizPreview" style="margin-top:18px"></div>
  </div>

  <!-- Take -->
  <div id="takeSection" class="card" style="display:none">
    <h2>ביצוע מבחן</h2>

    <div style="display:flex;gap:10px;align-items:center">
      <label class="label">הזן קוד מבחן</label>
      <input type="text" id="quizCode" placeholder="קוד מבחן" />
      <button class="primary" id="btnLoadQuiz">📥 טען</button>
    </div>

    <div id="emailInput" class="card" style="display:none;margin-top:12px">
      <h3>הזן את כתובת המייל שלך</h3>
      <p class="small">התוצאות יישלחו אוטומטית בסיום המבחן</p>
      <input type="email" id="emailAddress" placeholder="you@example.com" />
      <div style="margin-top:10px">
        <button class="primary" id="btnStart">▶️ התחל</button>
      </div>
    </div>

    <div id="quizContent" style="display:none;margin-top:12px"></div>
    <div id="resultsSection" style="display:none;margin-top:12px"></div>
  </div>
</div>

<script>
// ---------- גלובל ----------
let currentQuiz = [];
let quizId = '';
let uploadedText = '';
let timerInterval = null;
let timeLeftSec = 0;
let db = null;

// ---------- CONFIG - מלא לפני פריסה ----------
const FIREBASE_CONFIG = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID"
};
const EMAILJS_USER_ID = "YOUR_EMAILJS_USER_ID";
const EMAILJS_SERVICE_ID = "YOUR_EMAILJS_SERVICE_ID";
const EMAILJS_TEMPLATE_ID = "YOUR_EMAILJS_TEMPLATE_ID";
const AI_ENDPOINT = "/api/generate-questions"; // אופציונלי, אם יש שרת

// ---------- אתחול Firebase & EmailJS (אם הוגדרו) ----------
function initServices(){
  try {
    if(window.firebase && FIREBASE_CONFIG.apiKey){
      firebase.initializeApp(FIREBASE_CONFIG);
      db = firebase.firestore();
      console.log('Firebase initialized');
    }
  } catch(e){ console.warn('Firebase init failed or not configured', e); }
  try {
    if(window.emailjs && EMAILJS_USER_ID) emailjs.init(EMAILJS_USER_ID);
  } catch(e){ console.warn('EmailJS init failed or not configured', e); }
}
initServices();

// ---------- עזרי טקסט ----------
function cleanText(t){ return String(t||'').replace(/\r\n/g,'\n').trim(); }
function splitParagraphs(t){ return t.split(/\n\n+/).map(p=>p.trim()).filter(p=>p.length>80); }
function splitSentences(t){ return t.split(/[.!?]\s+/).map(s=>s.trim()).filter(s=>s.length>20); }
function shuffle(a){ for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; } }
function escapeHtml(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

// ---------- UI: מצבים וטאבים ----------
document.getElementById('btnCreate').addEventListener('click', ()=> { document.querySelectorAll('.mode-btn').forEach(b=>b.classList.remove('active')); document.getElementById('btnCreate').classList.add('active'); document.getElementById('createSection').style.display='block'; document.getElementById('takeSection').style.display='none'; });
document.getElementById('btnTake').addEventListener('click', ()=> { document.querySelectorAll('.mode-btn').forEach(b=>b.classList.remove('active')); document.getElementById('btnTake').classList.add('active'); document.getElementById('createSection').style.display='none'; document.getElementById('takeSection').style.display='block'; });

document.getElementById('tabPaste').addEventListener('click', ()=> { document.getElementById('tabPaste').classList.add('active'); document.getElementById('tabFile').classList.remove('active'); document.getElementById('pasteTab').style.display='block'; document.getElementById('fileTab').style.display='none'; });
document.getElementById('tabFile').addEventListener('click', ()=> { document.getElementById('tabFile').classList.add('active'); document.getElementById('tabPaste').classList.remove('active'); document.getElementById('pasteTab').style.display='none'; document.getElementById('fileTab').style.display='block'; });

// ---------- קלט קבצים (PDF/TXT) ----------
const fileUploadArea = document.getElementById('fileUploadArea');
const fileInput = document.getElementById('fileInput');
fileUploadArea.addEventListener('click', ()=> fileInput.click());
fileInput.addEventListener('change', handleFileUpload);
fileUploadArea.addEventListener('dragover', e=>{ e.preventDefault(); fileUploadArea.style.opacity=0.8; });
fileUploadArea.addEventListener('dragleave', ()=> fileUploadArea.style.opacity=1);
fileUploadArea.addEventListener('drop', e=>{ e.preventDefault(); fileUploadArea.style.opacity=1; if(e.dataTransfer.files && e.dataTransfer.files[0]) readFile(e.dataTransfer.files[0]); });

function handleFileUpload(e){ if(!e.target.files || !e.target.files[0]) return; readFile(e.target.files[0]); }

async function readFile(file){
  const status = document.getElementById('fileStatus');
  status.innerText = `נטען: ${file.name}`;
  if(file.type === 'application/pdf' || file.name.toLowerCase().endsWith('.pdf')){
    try {
      const arrayBuffer = await file.arrayBuffer();
      const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
      let fullText = '';
      for(let i=1;i<=pdf.numPages;i++){
        const page = await pdf.getPage(i);
        const txt = await page.getTextContent();
        const pageText = txt.items.map(it=>it.str).join(' ');
        fullText += '\n\n' + pageText;
      }
      uploadedText = fullText;
      status.innerText += ' ✓ נקרא PDF';
      fileUploadArea.classList.add('has-file');
    } catch(err){
      console.error(err);
      status.innerText += ' ✖ קריאת PDF נכשלה';
    }
  } else {
    const text = await file.text();
    uploadedText = text;
    status.innerText += ' ✓ נקרא טקסט';
    fileUploadArea.classList.add('has-file');
  }
}

// ---------- יצירת שאלות בסיסית ----------
function generateAnswerFromText(para, sents){
  if(!sents || sents.length===0) return para.substring(0,80);
  const main = sents[Math.floor(sents.length/2)] || sents[0];
  return main.length>120? main.substring(0,100)+'...' : main;
}
function generateWrongAnswers(paras, currentPara, count){
  const other = paras.filter(p=>p!==currentPara);
  const wrong = [];
  for(let i=0;i<count;i++){
    const p = other[i % other.length] || '';
    const s = splitSentences(p)[0] || 'מידע שלא מופיע בטקסט';
    wrong.push(s.length>100? s.substring(0,90)+'...' : s);
  }
  return wrong;
}
function generateComprehensionQuestions(text, paras, sents, count){
  const questions = [];
  for(let i=0;i<Math.min(count, paras.length); i++){
    const para = paras[i];
    const paraSents = sents.filter(s => para.includes(s));
    const correct = generateAnswerFromText(para, paraSents);
    const wrong = generateWrongAnswers(paras, para, 3);
    const options = [correct, ...wrong];
    shuffle(options);
    questions.push({ type:'comprehension', question:'מה ניתן להבין מהקטע הבא?', context: para.substring(0,400)+(para.length>400?'...':''), options, answer:correct, correctParagraph:para });
  }
  return questions;
}

// ---------- כפתורים: יצירה, AI, שמירה, ייצוא ----------
document.getElementById('btnCreateQuiz').addEventListener('click', ()=>{
  let text = document.getElementById('pasteTab').style.display === 'block' ? document.getElementById('textInput').value : uploadedText;
  text = cleanText(text||'');
  const num = Number(document.getElementById('numQuestions').value) || 8;
  if(!text || text.length < 300){ alert('נא להזין טקסט ארוך יותר (לפחות 300 תווים) כדי ליצור מבחן איכותי'); return; }
  const paras = splitParagraphs(text);
  const sents = splitSentences(text);
  if(paras.length < 2 && !confirm('הטקסט קצר — להמשיך בכל זאת?')) return;
  currentQuiz = generateComprehensionQuestions(text, paras, sents, num);
  quizId = 'QUIZ_' + Math.random().toString(36).substr(2,9).toUpperCase();
  displayQuizPreview(currentQuiz);
});

function displayQuizPreview(quiz){
  const container = document.getElementById('quizPreview');
  let html = `<h3 style="color:#667eea">תצוגה מקדימה — ${quiz.length} שאלות</h3>`;
  quiz.slice(0,3).forEach((q,i)=>{
    html += `<div class="quiz-question"><h3>${i+1}. ${q.question}</h3><div class="context-box"><strong style="color:#4caf50">📖 קטע:</strong><br><br>${q.context}</div><div class="small">${q.options.length} אפשרויות</div></div>`;
  });
  if(quiz.length>3) html += `<p class="small">ועוד ${quiz.length-3} שאלות...</p>`;
  html += `<div style="margin-top:12px"><label class="small">קוד מבחן: <strong>${quizId}</strong></label></div>`;
  container.innerHTML = html;
}

// AI (נקודת קצה) - אם אין שירות ישתמש בגיבוי מקומי
document.getElementById('btnGenerateAI').addEventListener('click', async ()=>{
  const text = document.getElementById('pasteTab').style.display === 'block' ? document.getElementById('textInput').value : uploadedText;
  if(!text || text.length < 200){ alert('הטקסט קצר מדי להפקת שאלות AI'); return; }
  try {
    const res = await fetch(AI_ENDPOINT, { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify({ text, num: Number(document.getElementById('numQuestions').value) }) });
    if(res.ok){
      const data = await res.json();
      if(data.questions && data.questions.length){
        currentQuiz = data.questions;
        quizId = data.id || quizId;
        displayQuizPreview(currentQuiz);
        alert('שאלות AI נטענו');
        return;
      }
    }
  } catch(e){ console.warn('AI endpoint לא זמין — שימוש בגיבוי מקומי', e); }
  const paras = splitParagraphs(text);
  const sents = splitSentences(text);
  currentQuiz = generateComprehensionQuestions(text, paras, sents, Number(document.getElementById('numQuestions').value));
  quizId = 'QUIZ_' + Math.random().toString(36).substr(2,9).toUpperCase();
  displayQuizPreview(currentQuiz);
});

// שמירה בענן (Firestore)
document.getElementById('btnSaveCloud').addEventListener('click', async ()=>{
  if(!db){ alert('Firebase לא מאותחל — מלא את FIREBASE_CONFIG אם רוצים שמירה בענן'); return; }
  if(!currentQuiz || currentQuiz.length === 0){ alert('אין מבחן לשמירה'); return; }
  const title = document.getElementById('quizTitle').value || 'מבחן ללא כותרת';
  const timer = Number(document.getElementById('quizTimerMinutes').value) || 0;
  try {
    const docRef = await db.collection('quizzes').add({ title, quizId, timer, questions: currentQuiz, createdAt: firebase.firestore.FieldValue.serverTimestamp() });
    alert('המבחן נשמר. מזהה לשיתוף: ' + docRef.id);
  } catch(e){ console.error(e); alert('שגיאה בשמירה בענן: ' + (e.message||e)); }
});

// ---------- טעינת מבחן (לביצוע) ----------
document.getElementById('btnLoadQuiz').addEventListener('click', async ()=>{
  const code = document.getElementById('quizCode').value.trim();
  if(!code){ alert('נא להזין קוד מבחן'); return; }
  if(!db){ alert('אין חיבור ל־Firebase — לא ניתן לטעון מבחן מהענן'); return; }
  try {
    const doc = await db.collection('quizzes').doc(code).get();
    if(!doc.exists){ alert('מבחן לא נמצא'); return; }
    const data = doc.data();
    currentQuiz = data.questions || [];
    quizId = data.quizId || code;
    document.getElementById('emailInput').style.display = 'block';
    document.getElementById('quizContent').style.display = 'none';
    document.getElementById('resultsSection').style.display = 'none';
    alert('מבחן נטען — הזן מייל והתחל');
  } catch(e){ console.error(e); alert('שגיאה בטעינת מבחן: ' + (e.message||e)); }
});

// ---------- התחלת מבחן וטייימר ----------
document.getElementById('btnStart').addEventListener('click', ()=>{
  const em = document.getElementById('emailAddress').value.trim();
  if(!em || !em.includes('@')){ alert('הזן כתובת מייל תקינה'); return; }
  userEmail = em;
  startQuiz();
});

function startQuiz(){
  document.getElementById('emailInput').style.display = 'none';
  document.getElementById('quizContent').style.display = 'block';
  renderQuizForTaking();
  const minutes = Number(document.getElementById('quizTimerMinutes').value) || 0;
  if(minutes > 0){
    timeLeftSec = minutes * 60;
    startTimer();
  }
}

function startTimer(){
  stopTimer();
  updateTimerUI();
  timerInterval = setInterval(()=>{
    timeLeftSec--;
    if(timeLeftSec <= 0){ stopTimer(); alert('הטיימר הסתיים — המבחן יוגש'); submitQuiz(); }
    updateTimerUI();
  }, 1000);
}
function stopTimer(){ if(timerInterval) clearInterval(timerInterval); timerInterval = null; }
function updateTimerUI(){ const el = document.getElementById('quizContent'); if(!el) return; const bar = el.querySelector('#timerBar'); if(!bar) return; const mm = Math.floor(timeLeftSec/60); const ss = timeLeftSec % 60; bar.innerText = `זמן נותר: ${mm}:${String(ss).padStart(2,'0')}`; }

// ---------- הצגת המבחן למשתתף ----------
function renderQuizForTaking(){
  const container = document.getElementById('quizContent');
  let html = '<div style="display:flex;justify-content:space-between;align-items:center"><h3 style="color:#667eea">📝 המבחן</h3><div id="timerBar" class="small"></div></div>';
  currentQuiz.forEach((q,i)=>{
    html += `<div class="quiz-question"><h3>שאלה ${i+1}: ${q.question}</h3><div class="context-box"><strong>📖 קטע לקריאה:</strong><br><br>${q.context}</div><div style="margin-top:10px;font-weight:600;color:#555">בחר את התשובה הנכונה:</div><div class="options">`;
    q.options.forEach((opt,j)=>{
      html += `<label><input type="radio" name="q${i}" value="${escapeHtml(opt)}"> <span>${opt}</span></label>`;
    });
    html += `</div></div>`;
  });
  html += '<div style="margin-top:12px"><button class="primary" onclick="submitQuiz()">✅ סיים והגש</button></div>';
  container.innerHTML = html;
  updateTimerUI();
}

// ---------- שליחה והצגת תוצאות ----------
function submitQuiz(){
  stopTimer();
  let unanswered = 0;
  currentQuiz.forEach((q,i)=>{
    const selected = document.querySelector(`input[name="q${i}"]:checked`);
    q.userAnswer = selected ? selected.value : '';
    if(!q.userAnswer) unanswered++;
  });
  if(unanswered > 0 && !confirm(`יש ${unanswered} שאלות ללא תשובה. לשלוח בכל זאת?`)) return;

  let score = 0; const incorrect = [];
  currentQuiz.forEach((q,i)=>{
    const given = (q.userAnswer || '').trim();
    const ans = (q.answer || '').trim();
    if(given === ans) score++; else incorrect.push({ num:i+1, question:q.question, correct:q.answer, given:q.userAnswer || 'לא נענה' });
  });

  showResults(score, incorrect);
}

function showResults(score, incorrect){
  document.getElementById('quizContent').style.display = 'none';
  const rs = document.getElementById('resultsSection');
  rs.style.display = 'block';
  const percent = Math.round((score / currentQuiz.length) * 100);
  let cls='poor', emoji='😔';
  if(percent >= 80){ cls='good'; emoji='🎉'; } else if(percent >= 60){ cls='medium'; emoji='😊'; }
  rs.innerHTML = `<div class="result ${cls}"><div style="font-size:2rem">${emoji}</div><div style="margin-top:8px;font-size:1.1rem">ציון סופי: ${score} / ${currentQuiz.length} — ${percent}%</div></div>`;
  let html = '<div class="card" style="margin-top:12px"><h3>ניתוח תשובות</h3>';
  if(incorrect.length===0) html += '<p>כל התשובות נכונות — כל הכבוד!</p>'; else incorrect.forEach(it=>{
    html += `<div style="padding:10px;margin:8px 0;background:#fff;border-radius:8px;border-right:4px solid #667eea"><strong>שאלה ${it.num}:</strong> ${it.question}<br><strong>נכון:</strong> ${it.correct}<br><strong>נבחר:</strong> ${it.given}</div>`;
  });
  html += `<div style="margin-top:12px"><button class="primary" onclick="sendResultsByEmail()">📧 שלח תוצאות למייל שלי</button></div></div>`;
  rs.innerHTML += html;
}

// ---------- EmailJS שליחת תוצאות ----------
async function sendResultsByEmail(){
  if(!window.emailjs || !EMAILJS_SERVICE_ID || !EMAILJS_TEMPLATE_ID){ alert('EmailJS לא מאותחל — מלא את ההגדרות בקוד'); return; }
  const payload = { to_email: document.getElementById('emailAddress').value || '', subject: `תוצאות מבחן ${document.getElementById('quizTitle').value || quizId}`, body: generateResultsText() };
  try {
    await emailjs.send(EMAILJS_SERVICE_ID, EMAILJS_TEMPLATE_ID, payload);
    alert('תוצאות נשלחו במייל');
  } catch(e){
    console.error(e);
    alert('שליחת המייל נכשלה — בדוק את ההגדרות');
  }
}
function generateResultsText(){ let s = `מבחן: ${document.getElementById('quizTitle').value || quizId}\n\n`; currentQuiz.forEach((q,i)=>{ s += `שאלה ${i+1}: ${q.question}\nנבחר: ${q.userAnswer || 'לא נענה'}\nנכון: ${q.answer}\n\n`; }); return s; }

// ---------- ייצוא PDF (jsPDF) ----------
document.getElementById('btnExportPDF').addEventListener('click', ()=>{
  if(!currentQuiz || currentQuiz.length===0){ alert('אין מבחן לייצא'); return; }
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF({ unit:'pt', format:'a4' });
  const title = document.getElementById('quizTitle').value || 'מבחן';
  doc.setFontSize(18); doc.text(title, 40, 60);
  let y = 90; doc.setFontSize(12);
  currentQuiz.forEach((q,i)=>{
    const pageHeight = doc.internal.pageSize.height;
    if(y + 140 > pageHeight){ doc.addPage(); y = 40; }
    doc.text(`${i+1}. ${q.question}`, 40, y); y += 16;
    const lines = doc.splitTextToSize(q.context || '', 500);
    doc.setFontSize(10); doc.text(lines, 40, y); y += lines.length * 12 + 6;
    q.options.forEach((opt,j)=>{ doc.text(`${String.fromCharCode(65+j)}. ${opt}`, 60, y); y += 12; });
    y += 10; doc.setFontSize(12);
  });
  doc.save(`${title}.pdf`);
});

// ---------- LocalStorage גיבוי ----------
function saveQuizToLocal(){
  if(!currentQuiz || !currentQuiz.length) return;
  const payload = { quizId, title: document.getElementById('quizTitle').value || '', questions: currentQuiz, savedAt: Date.now() };
  localStorage.setItem('lastQuiz', JSON.stringify(payload));
}
function loadQuizFromLocal(){ const raw = localStorage.getItem('lastQuiz'); return raw ? JSON.parse(raw) : null; }

// ---------- כפתור נקה & טיוטה אוטומטית ----------
document.getElementById('btnClear').addEventListener('click', ()=>{ if(confirm('לנקות את כל השדות?')){ document.getElementById('textInput').value=''; uploadedText=''; document.getElementById('fileStatus').innerText='לא הועלה קובץ'; document.getElementById('quizPreview').innerHTML=''; currentQuiz=[]; quizId=''; } });
setInterval(()=>{ if(document.getElementById('textInput').value.trim().length > 20) saveQuizToLocal(); }, 10000);

window.addEventListener('load', ()=>{
  const draft = loadQuizFromLocal();
  if(draft && confirm('טיוטה מקומית נמצאה. לטעון?')){
    document.getElementById('textInput').value = draft.questions && draft.questions.length ? draft.questions.map(q=>q.context).join('\\n\\n') : '';
    currentQuiz = draft.questions || [];
    quizId = draft.quizId || '';
    displayQuizPreview(currentQuiz);
  }
});
</script>
</body>
</html>
