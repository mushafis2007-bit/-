<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>تحقق</title>

<style>

body {
  margin: 0;
  font-family: Arial;
  background-color: #111;
  transition: background-color 0.4s ease;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  user-select: none;
  -webkit-user-select: none;
  position: relative;
  overflow: hidden;
}

/* انميشن اللمس البسيط الأنيق والمريح */
.simple-touch-pulse {
  position: fixed;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.4);
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.2);
  pointer-events: none !important;
  z-index: 999999 !important;
  transform: translate(-50%, -50%) scale(0);
  animation: simpleTouchAnim 0.35s cubic-bezier(0.25, 1, 0.5, 1) forwards;
}

@keyframes simpleTouchAnim {
  0% {
    width: 15px;
    height: 15px;
    opacity: 0.9;
    transform: translate(-50%, -50%) scale(0.5);
  }
  100% {
    width: 65px;
    height: 65px;
    opacity: 0;
    transform: translate(-50%, -50%) scale(1.2);
  }
}

/* درجات الألوان الثابتة */
body.male {
  background-color: #2b4570;
}

body.female {
  background-color: #7a2b43;
}

.container {
  width: 90%;
  max-width: 360px;
  background: rgba(0,0,0,0.5);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  padding: 25px;
  border-radius: 28px;
  text-align: center;
  position: relative;
}

/* زر دائرة الاستفهام في الجانب الأيمن العلوي فوق شريط التقدم بمسافة مناسبة */
.help-btn {
  position: absolute;
  top: 12px;
  right: 20px;
  width: 28px;
  height: 28px;
  background: rgba(255, 255, 255, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
  z-index: 10;
  backdrop-filter: blur(5px);
  transition: 0.2s;
}

.help-btn:active {
  transform: scale(0.9);
}

/* أنيميشن انبثاق رسالة مسنجر العفوي والاختفاء نحو دائرة الاستفهام */
@keyframes messengerPop {
  0% {
    opacity: 0;
    transform: scale(0) translate(110px, -40px);
  }
  60% {
    opacity: 1;
    transform: scale(1.03) translate(0, 0);
  }
  100% {
    opacity: 1;
    transform: scale(1) translate(0, 0);
  }
}

@keyframes messengerHide {
  0% {
    opacity: 1;
    transform: scale(1) translate(0, 0);
  }
  100% {
    opacity: 0;
    transform: scale(0.15) translate(110px, -40px);
  }
}

.help-popup {
  position: absolute;
  top: 48px;
  right: 15px;
  left: 15px;
  background: rgba(0, 0, 0, 0.85);
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 16px;
  padding: 16px;
  color: white;
  font-size: 13px;
  line-height: 1.6;
  text-align: right;
  z-index: 20;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
  transform-origin: top right;
  display: none;
}

.help-popup.show {
  display: block;
  animation: messengerPop 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
}

.help-popup.hide {
  animation: messengerHide 0.25s cubic-bezier(0.6, -0.28, 0.735, 0.045) forwards;
}

/* تأثير كتابة الحاسوب للنص */
.typing-text {
  display: inline-block;
  overflow: hidden;
  white-space: pre-wrap;
  word-break: break-word;
}

/* شريط التقدم بتصميم زجاجي متناسق ولون أخضر يتقدم من اليمين إلى اليسار */
.progress-container {
  width: 100%;
  height: 10px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border-radius: 20px;
  overflow: hidden;
  margin-top: 25px;
  margin-bottom: 20px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  direction: rtl;
}

.progress-bar {
  height: 100%;
  width: 0%;
  background: linear-gradient(-90deg, #28a745, #34ce57);
  border-radius: 20px;
  transition: width 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
  box-shadow: 0 0 10px rgba(40, 167, 69, 0.8);
}

/* أنيميشن انتقال الصفحات بأسلوب سلس وفخم */
@keyframes pageTransition {
  0% {
    opacity: 0;
    transform: translateY(16px) scale(0.98);
    filter: blur(6px);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
    filter: blur(0);
  }
}

.page-anim {
  animation: pageTransition 0.5s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}

/* الأزرار العادية بتأثير الزجاج */
button {
  width: 100%;
  padding: 14px;
  margin-top: 12px;
  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: 50px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s ease, transform 0.2s ease, opacity 0.4s ease;
  position: relative;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  color: white;
}

button:active {
  transform: scale(0.96);
}

.primary {
  background: rgba(34, 158, 217, 0.65);
  border: 1px solid rgba(255, 255, 255, 0.35);
  color: white;
}

/* تصميم زر السحب للتالي */
.swipe-container {
  width: 100%;
  height: 52px;
  margin-top: 12px;
  border: 1px solid rgba(255, 255, 255, 0.35);
  border-radius: 50px;
  position: relative;
  overflow: hidden;
  direction: rtl;
  background: rgba(34, 158, 217, 0.65);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  touch-action: none;
}

.swipe-fill {
  position: absolute;
  top: 0;
  right: 0;
  height: 100%;
  width: 0%;
  background: rgba(40, 167, 69, 0.85);
  border-radius: 50px;
  pointer-events: none;
}

.swipe-text {
  position: absolute;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 16px;
  color: white;
  pointer-events: none;
  z-index: 1;
}

.swipe-handle {
  position: absolute;
  top: 3px;
  right: 3px;
  width: 44px;
  height: 44px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  color: #229ED9;
  font-weight: bold;
  font-size: 18px;
  cursor: pointer;
  z-index: 2;
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
  transition: transform 0.05s ease-out;
}

.swipe-hint-text {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.8);
  margin-top: 8px;
}

.footer-info-text {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.85);
  margin-top: 15px;
  line-height: 1.5;
}

/* زر القوانين الأصفر المتوهج مع أنيميشن الجاذبية */
@keyframes yellowPulseGlow {
  0% {
    box-shadow: 0 0 10px rgba(255, 215, 0, 0.5), 0 0 20px rgba(255, 215, 0, 0.3);
    transform: translateY(0);
  }
  50% {
    box-shadow: 0 0 22px rgba(255, 215, 0, 0.85), 0 0 35px rgba(255, 215, 0, 0.5);
    transform: translateY(-3px);
  }
  100% {
    box-shadow: 0 0 10px rgba(255, 215, 0, 0.5), 0 0 20px rgba(255, 215, 0, 0.3);
    transform: translateY(0);
  }
}

.rules-btn {
  background: rgba(255, 193, 7, 0.75);
  border: 1px solid rgba(255, 255, 255, 0.45);
  color: #fff;
  font-weight: bold;
  animation: yellowPulseGlow 2.5s ease-in-out infinite;
}

.choice {
  background: rgba(255, 255, 255, 0.85);
  color: black;
  border: 1px solid rgba(255, 255, 255, 0.5);
}

@keyframes shake {
  0% {transform: translateX(0);}
  25% {transform: translateX(-6px);}
  50% {transform: translateX(6px);}
  75% {transform: translateX(-6px);}
  100% {transform: translateX(0);}
}

.shake {
  animation: shake 0.4s;
}

/* اهتزاز قوي ولون أحمر لزر السحب عند عدم الاختيار */
@keyframes hardShake {
  0% { transform: translateX(0); }
  15% { transform: translateX(-12px); }
  30% { transform: translateX(12px); }
  45% { transform: translateX(-12px); }
  60% { transform: translateX(12px); }
  75% { transform: translateX(-8px); }
  90% { transform: translateX(8px); }
  100% { transform: translateX(0); }
}

.btn-error-shake {
  background-color: rgba(229, 57, 53, 0.85) !important;
  border-color: rgba(255, 255, 255, 0.5) !important;
  animation: hardShake 0.4s ease-in-out !important;
}

/* تأثيرات النار لصفحة سكاي */
@keyframes fireStrongAnim {
  0% { box-shadow: 0 0 10px #ff3300, 0 0 20px #ff6600, 0 0 30px #ffcc00; }
  50% { box-shadow: 0 0 25px #ff0000, 0 0 45px #ff6600, 0 0 65px #ffff00; }
  100% { box-shadow: 0 0 10px #ff3300, 0 0 20px #ff6600, 0 0 30px #ffcc00; }
}

@keyframes fireWeakAnim {
  0% { box-shadow: 0 0 5px #ff8800, 0 0 10px #ffaa00; }
  50% { box-shadow: 0 0 12px #ff6600, 0 0 18px #ffcc00; }
  100% { box-shadow: 0 0 5px #ff8800, 0 0 10px #ffaa00; }
}

.fire-strong {
  animation: fireStrongAnim 0.6s infinite alternate, shake 0.4s;
  border: 1px solid #ffcc00 !important;
}

.fire-weak {
  animation: fireWeakAnim 0.8s infinite alternate, shake 0.4s;
  border: 1px solid #ffaa00 !important;
}

/* علامة التحقق الزرقاء */
.verified-badge {
  display: inline-block;
  vertical-align: middle;
  width: 22px;
  height: 22px;
  margin-right: 5px;
  fill: #1DA1F2;
}

.choice.selected.male {
  background: rgba(34, 158, 217, 0.85);
  color: white;
}
.choice.selected.female {
  background: rgba(255, 77, 166, 0.85);
  color: white;
}

/* شريط العمر بتأثير زجاجي */
.slider {
  width: 100%;
  margin-top: 15px;
  accent-color: #229ED9;
  transition: transform 0.2s ease, filter 0.2s ease;
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border-radius: 10px;
  height: 8px;
  outline: none;
}

.slider:active {
  transform: scaleY(1.15);
  filter: drop-shadow(0 0 6px rgba(34, 158, 217, 0.6));
}

#ageValue {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 45px;
  margin: 10px 0;
  font-weight: bold;
  transition: font-size 0.1s ease-out;
}

/* أنيميشن القلوب المتطورة السلسة والمتناثرة */
.floating-heart {
  position: fixed;
  font-size: 20px;
  pointer-events: none;
  user-select: none;
  animation: floatHeart 1.6s cubic-bezier(0.25, 1, 0.5, 1) forwards;
  z-index: 999;
  transition: opacity 0.5s ease-out;
}

@keyframes floatHeart {
  0% {
    opacity: 0;
    transform: translate(0, 0) scale(0.3) rotate(0deg);
  }
  20% {
    opacity: 0.9;
    transform: translate(calc(var(--hx) * 0.3), -30px) scale(1.1) rotate(calc(var(--hr) * 0.5));
  }
  80% {
    opacity: 0.8;
  }
  100% {
    opacity: 0;
    transform: translate(var(--hx), -120px) scale(0.7) rotate(var(--hr));
  }
}

.flags {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  margin-top: 15px;
  justify-items: center;
}

.flag-box {
  text-align: center;
  font-size: 12px;
  opacity: 0;
  transform: scale(0.5) translateY(15px);
  animation: flagReveal 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
}

@keyframes flagReveal {
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.flag {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  overflow: hidden;
  cursor: pointer;
  transition: 0.25s;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 38px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.flag.active {
  transform: scale(1.2);
  box-shadow: 0 0 15px #229ED9;
}

.confetti {
  position: fixed;
  width: 10px;
  height: 10px;
  pointer-events: none;
  animation: explode 0.7s forwards;
  z-index: 9999;
}

@keyframes explode {
  to {
    transform: translate(var(--x), var(--y));
    opacity: 0;
  }
}

/* انميشن سقوط الخيارات غير المختارة بأسلوب ممتع وأنيق */
@keyframes fallAndFade {
  0% {
    opacity: 1;
    transform: translateY(0) rotate(0deg);
  }
  100% {
    opacity: 0;
    transform: translateY(180px) rotate(calc(var(--fall-rot, 15deg))) scale(0.85);
    pointer-events: none;
  }
}

.option-fall {
  animation: fallAndFade 0.65s cubic-bezier(0.55, 0.085, 0.68, 0.53) forwards !important;
  pointer-events: none !important;
}

</style>
</head>

<body>

<div class="container" id="app">
  <div class="help-btn" onclick="toggleHelpPopup()">?</div>
  <div class="help-popup" id="helpPopup">
    <span class="typing-text" id="typingText"></span>
  </div>
</div>

<script>

/* دالة إنشاء انميشن اللمس المحدثة */
function createSimpleTouch(e) {
  let x, y;
  
  if (e.touches && e.touches.length > 0) {
    x = e.touches[0].clientX;
    y = e.touches[0].clientY;
  } else if (e.changedTouches && e.changedTouches.length > 0) {
    x = e.changedTouches[0].clientX;
    y = e.changedTouches[0].clientY;
  } else if (e.clientX !== undefined) {
    x = e.clientX;
    y = e.clientY;
  }

  if (x === undefined || y === undefined) return;

  const touchEffect = document.createElement("div");
  touchEffect.className = "simple-touch-pulse";
  touchEffect.style.left = x + "px";
  touchEffect.style.top = y + "px";
  
  document.body.appendChild(touchEffect);
  
  setTimeout(() => {
    touchEffect.remove();
  }, 350);
}

window.addEventListener("pointerdown", createSimpleTouch, { capture: true, passive: true });
window.addEventListener("touchstart", createSimpleTouch, { capture: true, passive: true });
window.addEventListener("mousedown", createSimpleTouch, { capture: true, passive: true });

let gender=null;
let age=18;
let country=null;
let level=null;
let source=null;

let helpTimeout = null;
let typingInterval = null;

let heartInterval = null;

function stopHeartsSmoothly() {
  if (heartInterval) {
    clearInterval(heartInterval);
    heartInterval = null;
  }
  document.querySelectorAll(".floating-heart").forEach(h => {
    h.style.opacity = "0";
    setTimeout(() => h.remove(), 500);
  });
}

function startContinuousHearts(btnElement, colorIcon) {
  stopHeartsSmoothly();

  heartInterval = setInterval(() => {
    let heart = document.createElement("div");
    heart.className = "floating-heart";
    heart.innerText = colorIcon;

    let startX, startY;

    if (Math.random() > 0.4 && btnElement) {
      const rect = btnElement.getBoundingClientRect();
      startX = rect.left + Math.random() * rect.width;
      startY = rect.top + Math.random() * rect.height;
    } else {
      startX = Math.random() * window.innerWidth;
      startY = (Math.random() * 0.6 + 0.2) * window.innerHeight;
    }

    heart.style.left = startX + "px";
    heart.style.top = startY + "px";
    heart.style.setProperty("--hx", (Math.random() * 140 - 70) + "px");
    heart.style.setProperty("--hr", (Math.random() * 60 - 30) + "deg");

    document.body.appendChild(heart);

    setTimeout(() => {
      heart.remove();
    }, 1600);
  }, 220);
}

function toggleHelpPopup() {
  const popup = document.getElementById("helpPopup");
  const typingSpan = document.getElementById("typingText");
  
  if (!popup || !typingSpan) return;

  if (helpTimeout) clearTimeout(helpTimeout);
  if (typingInterval) clearInterval(typingInterval);

  if (popup.classList.contains("show") && !popup.classList.contains("hide")) {
    popup.classList.remove("show");
    popup.classList.add("hide");
    return;
  }

  typingSpan.innerText = "";
  popup.classList.remove("hide");
  popup.classList.add("show");

  const fullText = "تم تصميم هذا الاختبار لتفادي البوتات و الحسبات الوهمية، و كذلك لمعرفة احصائيات اعضاء المجموعة بشكل جيد";
  let charIndex = 0;

  typingInterval = setInterval(() => {
    if (charIndex < fullText.length) {
      typingSpan.innerText += fullText.charAt(charIndex);
      charIndex++;
    } else {
      clearInterval(typingInterval);
    }
  }, 25);

  helpTimeout = setTimeout(() => {
    if (popup.classList.contains("show")) {
      popup.classList.remove("show");
      popup.classList.add("hide");
    }
  }, 5000);
}

function triggerPageAnim() {
  app.classList.remove("page-anim");
  void app.offsetWidth;
  app.classList.add("page-anim");
}

function updateProgress(step) {
  const totalSteps = 7;
  const percentage = (step / totalSteps) * 100;
  const progressBar = document.getElementById("progressBar");
  if (progressBar) {
    progressBar.style.width = percentage + "%";
  }
}

function confetti(x,y){
  for(let i=0;i<16;i++){
    let el=document.createElement("div");
    el.className="confetti";
    el.style.left=x+"px";
    el.style.top=y+"px";
    el.style.setProperty("--x",(Math.random()*240-120)+"px");
    el.style.setProperty("--y",(Math.random()*240-120)+"px");
    el.style.background=["#229ED9","#ff4da6","#fff","#ffcc00","#28a745"][Math.floor(Math.random()*5)];
    document.body.appendChild(el);
    setTimeout(()=>el.remove(),700);
  }
}

function getSwipeButtonHTML(condition = true, successCallbackStr = "") {
  return `
    <div class="swipe-container" id="swipeContainer" data-condition="${condition ? '1' : '0'}" data-callback="${successCallbackStr}">
      <div class="swipe-fill" id="swipeFill"></div>
      <div class="swipe-text">اسحب التالي ◄</div>
      <div class="swipe-handle" id="swipeHandle">◄</div>
    </div>
  `;
}

function initSwipeButton() {
  const container = document.getElementById("swipeContainer");
  if (!container) return;

  const handle = document.getElementById("swipeHandle");
  const fill = document.getElementById("swipeFill");
  
  let isDragging = false;
  let startX = 0;
  let currentX = 0;
  let maxSwipe = 0;

  function onStart(e) {
    const condition = container.getAttribute("data-condition") === "1";
    if (!condition) {
      container.classList.add("btn-error-shake");
      setTimeout(() => container.classList.remove("btn-error-shake"), 400);
      return;
    }

    isDragging = true;
    startX = e.touches ? e.touches[0].clientX : e.clientX;
    currentX = startX;
    maxSwipe = container.clientWidth - handle.clientWidth - 6;
    handle.style.transition = "none";
    fill.style.transition = "none";
  }

  function onMove(e) {
    if (!isDragging) return;
    currentX = e.touches ? e.touches[0].clientX : e.clientX;
    let diff = startX - currentX;
    
    if (diff < 0) diff = 0;
    if (diff > maxSwipe) diff = maxSwipe;

    handle.style.transform = `translateX(-${diff}px)`;
    let percentage = (diff / maxSwipe) * 100;
    fill.style.width = percentage + "%";
  }

  function onEnd() {
    if (!isDragging) return;
    isDragging = false;

    let diff = startX - currentX;
    
    handle.style.transition = "transform 0.25s ease-out";
    fill.style.transition = "width 0.25s ease-out";

    if (diff >= maxSwipe * 0.85) {
      handle.style.transform = `translateX(-${maxSwipe}px)`;
      fill.style.width = "100%";
      const callbackStr = container.getAttribute("data-callback");
      setTimeout(() => {
        if (callbackStr && typeof window[callbackStr] === "function") {
          window[callbackStr]();
        }
      }, 150);
    } else {
      handle.style.transform = "translateX(0px)";
      fill.style.width = "0%";
    }
  }

  handle.addEventListener("touchstart", onStart, {passive: true});
  window.addEventListener("touchmove", onMove, {passive: true});
  window.addEventListener("touchend", onEnd);

  handle.addEventListener("mousedown", onStart);
  window.addEventListener("mousemove", onMove);
  window.addEventListener("mouseup", onEnd);
}

function renderContainerContent(innerHtmlContent) {
  app.innerHTML = `
    <div class="help-btn" onclick="toggleHelpPopup()">?</div>
    <div class="help-popup" id="helpPopup">
      <span class="typing-text" id="typingText"></span>
    </div>
    ${innerHtmlContent}
  `;
}

/* الصفحة 1 */
function page1(){
  stopHeartsSmoothly();
  document.body.classList.remove("male","female");
  triggerPageAnim();
  renderContainerContent(`
    <div class="progress-container">
      <div class="progress-bar" id="progressBar"></div>
    </div>
    <h3>مرحبا 👋</h3>
    <p>هذا اختبار تحقق بسيط 
      <svg class="verified-badge" viewBox="0 0 24 24">
        <path d="M22.5 12.5c0-1.58-.875-2.95-2.148-3.6.154-.435.238-.905.238-1.4 0-2.21-1.79-4-4-4-.495 0-.965.084-1.4.238C14.55 2.475 13.18 1.6 11.6 1.6c-1.58 0-2.95.875-3.6 2.148-.435-.154-.905-.238-1.4-.238-2.21 0-4 1.79-4 4 0 .495.084.965.238 1.4C1.575 9.55.7 10.92.7 12.5c0 1.58.875 2.95 2.148 3.6-.154.435-.238.905-.238 1.4 0 2.21 1.79 4 4 4 .495 0 .965-.084 1.4-.238 1.25 1.273 2.62 2.148 4.2 2.148 1.58 0 2.95-.875 3.6-2.148.435.154.905.238 1.4.238 2.21 0 4-1.79 4-4 0-.495-.084-.965-.238-1.4 1.273-.65 2.148-2.02 2.148-3.6zm-12.207 4.293l-4.293-4.293 1.414-1.414 2.879 2.879 6.879-6.879 1.414 1.414-8.293 8.293z"/>
      </svg>
    </p>
    ${getSwipeButtonHTML(true, "page2")}
    <div class="swipe-hint-text">للتقدم قم بسحب الزر من اليمين لليسار بإصبعك!</div>
    <div class="footer-info-text">تم تصميم هذا الاختبار من قبل مجموعة سكاي وذلك لتفادي البوتات و الحسبات الوهمية</div>
  `);
  updateProgress(1);
  initSwipeButton();
}

/* الصفحة 2 */
function page2(){
  triggerPageAnim();
  renderContainerContent(`
    <div class="progress-container">
      <div class="progress-bar" id="progressBar"></div>
    </div>
    <h3>اختر جنسك</h3>

    <button id="male" class="choice" onclick="selectGender('male', event)">ولد</button>
    <button id="female" class="choice" onclick="selectGender('female', event)">بنت</button>

    ${getSwipeButtonHTML(gender !== null, "page3")}
  `);
  updateProgress(2);
  initSwipeButton();

  if (gender === "male") {
    const maleBtn = document.getElementById("male");
    if (maleBtn) maleBtn.classList.add("selected", "male");
    startContinuousHearts(maleBtn, "💙");
  } else if (gender === "female") {
    const femaleBtn = document.getElementById("female");
    if (femaleBtn) femaleBtn.classList.add("selected", "female");
    startContinuousHearts(femaleBtn, "🩷");
  }
}

function selectGender(g, event){
  gender=g;
  document.body.classList.remove("male","female");
  document.body.classList.add(g);

  const maleBtn = document.getElementById("male");
  const femaleBtn = document.getElementById("female");
  
  if(maleBtn) maleBtn.classList.remove("selected","male");
  if(femaleBtn) femaleBtn.classList.remove("selected","female");

  if(g==="male"){
    if(maleBtn) maleBtn.classList.add("selected","male");
    startContinuousHearts(maleBtn, "💙");
  } else {
    if(femaleBtn) femaleBtn.classList.add("selected","female");
    startContinuousHearts(femaleBtn, "🩷");
  }

  const container = document.getElementById("swipeContainer");
  if (container) {
    container.setAttribute("data-condition", "1");
  }
}

/* الصفحة 3 */
function page3(){
  stopHeartsSmoothly();
  triggerPageAnim();
  renderContainerContent(`
    <div class="progress-container">
      <div class="progress-bar" id="progressBar"></div>
    </div>
    <h3>كم عمرك؟</h3>
    <div id="ageValue">${age}</div>

    <input type="range" min="0" max="100" value="${age}"
    class="slider" oninput="updateAge(this.value)">

    ${getSwipeButtonHTML(true, "page4")}
  `);
  updateProgress(3);
  initSwipeButton();
  updateAge(age);
}

function updateAge(val){
  age = val;
  let ageElem = document.getElementById("ageValue");
  if(ageElem){
    ageElem.innerText = val;
    // الحجم الأدنى 18px لضمان الوضوح التام والحجم الأقصى 38px لمنع التداخل والتعدي على الشاشة
    let calculatedSize = 18 + (val / 100) * 20;
    ageElem.style.fontSize = calculatedSize + "px";
  }
}

/* الصفحة 4 */
function page4(){
  stopHeartsSmoothly();
  triggerPageAnim();
  renderContainerContent(`
    <div class="progress-container">
      <div class="progress-bar" id="progressBar"></div>
    </div>
    <h3>اختر دولتك</h3>

    <div class="flags">
      ${flag("🇸🇦","السعودية", 0)}
      ${flag("🇦🇪","الإمارات", 1)}
      ${flag("🇪🇬","مصر", 2)}
      ${flag("🇩🇿","الجزائر", 3)}
      ${flag("🇲🇦","المغرب", 4)}
      ${flag("🇮🇶","العراق", 5)}
      ${flag("🇸🇾","سوريا", 6)}
      ${flag("🇯🇴","الأردن", 7)}
      ${flag("🇱🇧","لبنان", 8)}
      ${flag("🇰🇼","الكويت", 9)}
      ${flag("🇶🇦","قطر", 10)}
      ${flag("🇧🇭","البحرين", 11)}
      ${flag("🇴🇲","عُمان", 12)}
      ${flag("🇾🇪","اليمن", 13)}
      ${flag("🇸🇩","السودان", 14)}
      ${flag("🇹🇳","تونس", 15)}
      ${flag("🇱🇾","ليبيا", 16)}
      ${flag("🇲🇷","موريتانيا", 17)}
      ${flag("🇵🇸","فلسطين", 18)}
      ${flag("🇸🇴","الصومال", 19)}
      ${flag("🇩🇯","جيبوتي", 20)}
      ${flag("🇰🇲","جزر القمر", 21)}
    </div>

    ${getSwipeButtonHTML(country !== null, "page5")}
  `);
  updateProgress(4);
  initSwipeButton();
}

function flag(emoji, name, index){
  const delay = index * 0.035;
  return `
  <div class="flag-box" style="animation-delay: ${delay}s;">
    <div class="flag" onclick="selectCountry(this,'${name}')">
      <span>${emoji}</span>
    </div>
    <div>${name}</div>
  </div>`;
}

function selectCountry(el,name){
  country=name;
  document.querySelectorAll(".flag").forEach(f=>f.classList.remove("active"));
  el.classList.add("active");

  const container = document.getElementById("swipeContainer");
  if (container) {
    container.setAttribute("data-condition", "1");
  }
}

/* الصفحة 5 */
function page5(){
  stopHeartsSmoothly();
  triggerPageAnim();
  renderContainerContent(`
    <div class="progress-container">
      <div class="progress-bar" id="progressBar"></div>
    </div>
    <h3>هل أنت مبتدئ او محترف في سكاي؟</h3>

    <button id="pro" class="choice" onclick="selectLevel(this,'pro')">محترف</button>
    <button id="new" class="choice" onclick="selectLevel(this,'new')">مبتدئ</button>

    ${getSwipeButtonHTML(level !== null, "page6")}
  `);
  updateProgress(5);
  initSwipeButton();
}

function selectLevel(el,type){
  level=type;

  let proBtn = document.getElementById("pro");
  let newBtn = document.getElementById("new");

  if(proBtn) {
    proBtn.style.background="rgba(255, 255, 255, 0.85)";
    proBtn.className = "choice";
  }
  if(newBtn) {
    newBtn.style.background="rgba(255, 255, 255, 0.85)";
    newBtn.className = "choice";
  }

  if(type==="pro"){
    el.style.background="orange";
    el.classList.add("fire-strong");
  } else {
    el.style.background="yellow";
    el.classList.add("fire-weak");
  }

  setTimeout(()=>{
    el.classList.remove("shake");
  },400);

  const container = document.getElementById("swipeContainer");
  if (container) {
    container.setAttribute("data-condition", "1");
  }
}

/* الصفحة 6 */
function page6(){
  stopHeartsSmoothly();
  triggerPageAnim();
  renderContainerContent(`
    <div class="progress-container">
      <div class="progress-bar" id="progressBar"></div>
    </div>
    <h3>كيف تعرفت علينا</h3>

    <button class="choice source-btn" style="color:black" onclick="selectSource(this, event)">تيك توك</button>
    <button class="choice source-btn" style="color:black" onclick="selectSource(this, event)">انستغرام</button>
    <button class="choice source-btn" style="color:black" onclick="selectSource(this, event)">البحث</button>
    <button class="choice source-btn" style="color:black" onclick="selectSource(this, event)">الأصدقاء</button>
    <button class="choice source-btn" style="color:black" onclick="selectSource(this, event)">طرق اخرى</button>

    ${getSwipeButtonHTML(source !== null, "finish")}
  `);
  updateProgress(6);
  initSwipeButton();
}

function selectSource(el, event){
  const allBtns = document.querySelectorAll(".source-btn");
  
  allBtns.forEach((b, idx) => {
    if (b === el) {
      b.style.background = "#28a745";
      b.style.color = "white";
      b.classList.remove("option-fall");
    } else {
      b.style.background = "rgba(255, 255, 255, 0.85)";
      b.style.color = "black";
      
      const rotDeg = (idx % 2 === 0 ? 1 : -1) * (12 + Math.random() * 18);
      b.style.setProperty("--fall-rot", rotDeg + "deg");
      
      b.classList.remove("option-fall");
      void b.offsetWidth;
      b.classList.add("option-fall");
    }
  });

  const rect = el.getBoundingClientRect();
  const centerX = rect.left + rect.width / 2;
  const centerY = rect.top + rect.height / 2;
  
  confetti(centerX, centerY);

  source = true;

  const container = document.getElementById("swipeContainer");
  if (container) {
    container.setAttribute("data-condition", "1");
  }
}

/* النهاية */
function finish(){
  stopHeartsSmoothly();
  triggerPageAnim();
  renderContainerContent(`
    <div class="progress-container">
      <div class="progress-bar" id="progressBar"></div>
    </div>
    <h3>تم التحقق 
      <svg class="verified-badge" viewBox="0 0 24 24" style="width:28px; height:28px;">
        <path d="M22.5 12.5c0-1.58-.875-2.95-2.148-3.6.154-.435.238-.905.238-1.4 0-2.21-1.79-4-4-4-.495 0-.965.084-1.4.238C14.55 2.475 13.18 1.6 11.6 1.6c-1.58 0-2.95.875-3.6 2.148-.435-.154-.905-.238-1.4-.238-2.21 0-4 1.79-4 4 0-.495.084.965.238 1.4C1.575 9.55.7 10.92.7 12.5c0 1.58.875 2.95 2.148 3.6-.154.435-.238.905-.238 1.4 0 2.21 1.79 4 4 4 .495 0 .965-.084 1.4-.238 1.25 1.273 2.62 2.148 4.2 2.148 1.58 0 2.95-.875 3.6-2.148.435.154.905.238 1.4.238 2.21 0 4-1.79 4-4 0-.495-.084-.965-.238-1.4 1.273-.65 2.148-2.02 2.148-3.6zm-12.207 4.293l-4.293-4.293 1.414-1.414 2.879 2.879 6.879-6.879 1.414 1.414-8.293 8.293z"/>
      </svg>
    </h3>
    <button class="primary" onclick="go(event)">
      إذهب الى المجموعة
    </button>
    <button class="rules-btn" onclick="openRules(event)">
      قوانين المجموعة
    </button>
    <div class="footer-info-text">شكرا على اجتيازك هذا الاختبار، يمكنك الان الانضمام الى المجموعة و الدردشة معنا😊</div>
  `);
  updateProgress(7);
  let count=0;
  const interval=setInterval(()=>{
    confetti(Math.random()*window.innerWidth,Math.random()*window.innerHeight*0.6);
    if(++count>=18) clearInterval(interval);
  },180);
}

function go(e){
  confetti(e.clientX,e.clientY);
  window.open("https://t.me/Skychldren2026","_blank");
}

function openRules(e){
  confetti(e.clientX,e.clientY);
  window.open("https://telegra.ph/%D9%82%D9%88%D8%A7%D9%86%D9%8A%D9%86-%D9%85%D8%AC%D9%85%D9%88%D8%B9%D8%A9%D8%B9%E0%A2%AF%D8%A8-sky-07-19","_blank");
}

const app=document.getElementById("app");
page1();

</script>

</body>
</html>

