---
marp: true
theme: default
size: 16:9
paginate: true
header: 'MicroLED MIP 技術平台戰略計畫'
footer: '© 2025 Business Plan - One Person Studio'
style: |
  /* 載入字體與圖標 */
  @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700;900&family=Orbitron:wght@500;700;900&display=swap');
  @import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css');

  /* 修正 Marp 預設邊距 */
  section {
    padding: 0 !important;
    background-color: #05010a;
    color: #e2e8f0;
    font-family: 'Noto Sans TC', sans-serif;
    overflow: hidden;
  }

  /* 貼入你的原始核心 CSS */
  .slide-container {
    width: 1280px;
    height: 720px;
    background: linear-gradient(135deg, #0f0518 0%, #0f172a 100%);
    position: relative;
    display: flex;
    flex-direction: column;
    padding: 60px;
    border: 1px solid rgba(139, 92, 246, 0.2);
    box-sizing: border-box;
  }

  .slide-container::before {
    content: '';
    position: absolute;
    top: -50%; left: -50%; width: 200%; height: 200%;
    background: 
      linear-gradient(transparent 95%, rgba(56, 189, 248, 0.03) 95%),
      linear-gradient(90deg, transparent 95%, rgba(139, 92, 246, 0.03) 95%);
    background-size: 40px 40px;
    transform: perspective(500px) rotateX(60deg);
    z-index: 0;
    animation: gridMove 20s linear infinite;
    pointer-events: none;
  }

  @keyframes gridMove {
    0% { transform: perspective(500px) rotateX(60deg) translateY(0); }
    100% { transform: perspective(500px) rotateX(60deg) translateY(40px); }
  }

  /* 字體與排版樣式 */
  h1, h2, h3 { font-weight: 900; margin: 0; color: #ffffff; position: relative; z-index: 2; text-shadow: 0 0 20px rgba(139, 92, 246, 0.6); }
  h1 { font-size: 58px; line-height: 1.2; margin-bottom: 20px; }
  h2.slide-title { font-size: 40px; margin-bottom: 40px; border-left: 6px solid #d946ef; padding-left: 20px; background: linear-gradient(90deg, rgba(217, 70, 239, 0.15), transparent); }
  h3 { font-size: 24px; color: #38bdf8; margin-bottom: 12px; font-family: 'Orbitron', sans-serif;}
  p, li { font-size: 20px; line-height: 1.6; color: #cbd5e1; margin-bottom: 15px; position: relative; z-index: 2; font-weight: 300; }
  
  /* 佈局容器 */
  .content-area { display: flex; flex-direction: column; flex-grow: 1; justify-content: center; width: 100%; z-index: 2; }
  .two-column { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; height: 100%; align-items: center; }
  .tiled-content { display: flex; gap: 30px; width: 100%; height: 100%; align-items: stretch; }
  .tile { flex: 1; background: rgba(30, 41, 59, 0.6); padding: 30px; border-radius: 12px; border: 1px solid rgba(139, 92, 246, 0.3); text-align: center; }
  .visual-box { width: 100%; height: 100%; display: flex; justify-content: center; align-items: center; background: rgba(15, 23, 42, 0.6); border-radius: 12px; border: 1px solid rgba(56, 189, 248, 0.3); position: relative; overflow: hidden; }

  /* SVG 與 圖表 */
  .node-core { fill: #d946ef; filter: drop-shadow(0 0 5px #d946ef); }
  .link { stroke: rgba(56, 189, 248, 0.4); stroke-width: 1; }
  .pulse { animation: pulse 2s infinite; }
  @keyframes pulse { 0% { r: 4; opacity: 1; } 100% { r: 12; opacity: 0; } }
  .highlight { color: #d946ef; font-weight: 700; }
  .highlight-blue { color: #38bdf8; font-weight: 700; }

  /* 修正標題頁特定樣式 */
  .title-layout { text-align: left; z-index: 2; max-width: 900px; background: rgba(19, 6, 35, 0.8); padding: 50px; border-radius: 16px; border: 1px solid rgba(139, 92, 246, 0.4); backdrop-filter: blur(10px); }
  
  /* 圖表高度修正 */
  .chart-container { width: 100%; height: 350px; background: rgba(0, 0, 0, 0.3); border-radius: 12px; }
  .bar-chart { display: flex; justify-content: space-around; align-items: flex-end; height: 100%; gap: 20px; padding: 20px; }
  .bar { background: linear-gradient(to top, #7c3aed, #d946ef); border-radius: 8px 8px 0 0; }
---

<div class="slide-container">
    <div class="content-area">
        <div class="title-layout">
            <h3 style="color: #38bdf8; letter-spacing: 3px;">BUSINESS PLAN 2025</h3>
            <h1 style="margin-bottom: 30px;">MicroLED MIP<br>技術平台戰略計畫</h1>
            <p style="font-size: 26px; border-left: 4px solid #d946ef; padding-left: 20px;">掌握下一世代顯示產業的「材料定義權」與「規格制定權」。</p>
        </div>
    </div>
</div>

---

<div class="slide-container">
    <h2 class="slide-title">願景：從製造商轉型為平台擁有者</h2>
    <div class="content-area">
        <div class="two-column">
            <div>
                <h3>拒絕紅海競爭</h3>
                <p>我們拒絕傳統 LED 產業「拚產能、殺價格」的重資產擴張模式。</p>
                <br>
                <h3>技術平台戰略</h3>
                <p>目標成為 <span class="highlight">MIP 核心技術平台商</span>。透過掌握設計與 IP，對品牌廠擁有實質定價權。</p>
            </div>
            <div class="visual-box">
                <svg viewBox="0 0 400 300">
                    <line x1="200" y1="150" x2="100" y2="80" class="link" />
                    <line x1="200" y1="150" x2="300" y2="80" class="link" />
                    <circle cx="200" cy="150" r="10" class="node-core" />
                    <circle cx="200" cy="150" r="10" fill="none" stroke="#d946ef" class="pulse" />
                    <text x="200" y="200" text-anchor="middle" fill="#fff" font-size="12" font-family="Orbitron">Core Platform</text>
                </svg>
            </div>
        </div>
    </div>
</div>

---

<div class="slide-container">
    <h2 class="slide-title">戰略核心：四大生死控制點</h2>
    <div class="content-area">
        <div class="tiled-content">
            <div class="tile">
                <i class="fa-solid fa-layer-group" style="font-size: 40px; color: #38bdf8;"></i>
                <h3>結構設計權</h3>
                <p>掌握 RDL 線路設計，決定組裝標準。</p>
            </div>
            <div class="tile">
                <i class="fa-solid fa-vial" style="font-size: 40px; color: #d946ef;"></i>
                <h3>關鍵材料體系</h3>
                <p>獨佔規格定義權，指定 COC 膠材與轉移膜。</p>
            </div>
            <div class="tile">
                <i class="fa-solid fa-chart-line" style="font-size: 40px; color: #38bdf8;"></i>
                <h3>良率模型</h3>
                <p>掌握雷射巨量轉移 Know-how。</p>
            </div>
        </div>
    </div>
</div>

---

<div class="slide-container">
    <h2 class="slide-title">資本支出戰略 (2026-2028)</h2>
    <div class="content-area">
        <div class="bar-chart">
            <div style="display:flex; flex-direction:column; align-items:center; width:20%;">
                <span style="color:#38bdf8">2.63億</span>
                <div class="bar" style="height: 60px; width:100%"></div>
                <span>2026</span>
            </div>
            <div style="display:flex; flex-direction:column; align-items:center; width:20%;">
                <span style="color:#38bdf8">7.01億</span>
                <div class="bar" style="height: 150px; width:100%"></div>
                <span>2027</span>
            </div>
            <div style="display:flex; flex-direction:column; align-items:center; width:20%;">
                <span style="color:#d946ef; font-weight:bold">19.57億</span>
                <div class="bar" style="height: 300px; width:100%"></div>
                <span>2028</span>
            </div>
        </div>
        <p style="text-align: center; margin-top: 20px;">2028 年為量產爆發期，換取未來十年的材料定義權。</p>
    </div>
</div>

---

<div class="slide-container">
    <div class="content-area" style="text-align:center;">
        <h1 style="font-size: 70px;">唯一的答案</h1>
        <p style="font-size: 30px;">2026: 最好的規格 | 2027: 合理的選擇</p>
        <h2 style="color: #d946ef; font-size: 50px; text-shadow: 0 0 30px #d946ef;">2028: 唯一的答案</h2>
        <br>
        <div style="border-top: 1px solid #38bdf8; width: 300px; margin: 0 auto; padding-top: 20px;">
            <p>掌握顯示產業戰略機會</p>
        </div>
    </div>
</div>