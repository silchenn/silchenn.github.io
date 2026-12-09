---
title: "MUSUBI 计划：用 AIGC 重建主观真实"
excerpt: "一项生成式媒体试点（DreamX Factory），用 Midjourney 把转瞬即逝的梦境与童年记忆，转化为安全保存的数字遗产。"
collection: portfolio_zh
order: 5
---

<style>
  /* -------------------------------------------------- */
  /* Immersive Pitch-Black Cinema Theme Overrides      */
  /* -------------------------------------------------- */
  body, 
  #main, 
  .page, 
  .page__content, 
  .archive, 
  .wrapper, 
  footer, 
  .masthead, 
  .breadcrumbs, 
  .greedy-nav,
  .navigation-wrapper {
    background-color: #000000 !important;
    background: #000000 !important;
    color: #eeeeee !important;
    border-color: rgba(255, 255, 255, 0.08) !important;
  }
  
  /* Sidebar adjustments */
  .sidebar, 
  .author__profile, 
  .nav__list,
  .sidebar.sticky {
    background-color: #000000 !important;
    background: #000000 !important;
    border-color: rgba(255, 255, 255, 0.08) !important;
    color: #dddddd !important;
  }
  
  /* Link adjustments to make them white/light on black */
  .sidebar a, 
  .author__urls a,
  .greedy-nav a,
  .masthead__menu-item a,
  .breadcrumbs a {
    color: #bbbbbb !important;
    text-shadow: none !important;
  }
  .sidebar a:hover, 
  .author__urls a:hover,
  .greedy-nav a:hover,
  .masthead__menu-item a:hover,
  .breadcrumbs a:hover {
    color: #ffffff !important;
  }
  
  /* Typographic hierarchy light-up */
  h1, h2, h3, h4, h5, h6, 
  .page__title, 
  .archive__item-title,
  .author__name,
  .author__bio {
    color: #ffffff !important;
  }
  
  /* Subtle styling for rules, buttons, and blocks */
  hr {
    border-color: rgba(255, 255, 255, 0.08) !important;
  }
  
  .page__content blockquote {
    border-left: 4px solid rgba(255, 255, 255, 0.25) !important;
    background: rgba(255, 255, 255, 0.03) !important;
    color: #cccccc !important;
  }

  .musubi-section-title {
    border-bottom: 2px solid rgba(255, 255, 255, 0.1);
    padding-bottom: 8px;
    margin-top: 40px;
    font-size: 1.5rem;
    font-weight: 600;
  }
  
  /* Infinite Wall Marquee Section */
  .musubi-marquee-section {
    width: 100vw;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
    overflow: hidden;
    padding: 30px 0;
    display: flex;
    flex-direction: column;
    gap: 25px;
    background: rgba(10, 10, 10, 0.25);
    backdrop-filter: blur(8px);
  }
  
  .musubi-marquee-track {
    display: flex;
    overflow: hidden;
    user-select: none;
    gap: 20px;
    width: 100%;
  }
  
  .musubi-marquee-group {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: space-around;
    gap: 20px;
    min-width: 100%;
  }
  
  /* Track movements */
  .scroll-left .musubi-marquee-group {
    animation: scroll-l 32s linear infinite;
  }
  .scroll-right .musubi-marquee-group {
    animation: scroll-r 35s linear infinite;
  }
  
  /* Pause entire track on hover so visitors can select any card easily */
  .musubi-marquee-track:hover .musubi-marquee-group {
    animation-play-state: paused;
  }
  
  @keyframes scroll-l {
    0% { transform: translateX(0); }
    100% { transform: translateX(-100%); }
  }
  @keyframes scroll-r {
    0% { transform: translateX(-100%); }
    100% { transform: translateX(0); }
  }
  
  /* Hover Marquee Cards (Vertical Poster Style) */
  .musubi-card {
    position: relative;
    width: 320px; /* Fixed width for uniform scrolling wall */
    height: 460px; /* Fixed vertical poster height */
    background: rgba(255, 255, 255, 0.02);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 16px;
    overflow: hidden;
    transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
    backdrop-filter: blur(12px);
    flex-shrink: 0;
  }
  
  .musubi-card:hover {
    transform: scale(1.04);
    border-color: rgba(255, 255, 255, 0.35);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.45);
    z-index: 10; /* Stack on top when hovered */
  }
  
  .musubi-media-container {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    z-index: 1;
    overflow: hidden;
    background: #000;
  }
  
  .musubi-media-container img {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    object-fit: cover;
    z-index: 2;
    opacity: 1;
    transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1), filter 0.6s ease;
  }
  
  .musubi-media-container video {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    object-fit: cover;
    z-index: 1;
    opacity: 0; /* Hidden by default when image cover exists */
    transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.6s ease, filter 0.6s ease;
  }
  
  /* Zoom & darken background on hover to make text extremely legible */
  .musubi-card:hover .musubi-media-container img {
    transform: scale(1.08);
    filter: brightness(0.35) blur(2px);
  }
  .musubi-card:hover .musubi-media-container video {
    opacity: 1;
    z-index: 4;
    transform: scale(1.08);
    filter: brightness(0.35) blur(2px);
  }
  
  /* For video-only cards (no static image) */
  .musubi-media-container.video-only-container video {
    opacity: 1;
    z-index: 2;
    filter: brightness(0.8) contrast(0.95);
  }
  .musubi-card:hover .musubi-media-container.video-only-container video {
    filter: brightness(0.35) blur(2px);
  }
  
  /* Sliding Overlay Information Block */
  .musubi-info {
    position: absolute;
    bottom: 0; left: 0;
    width: 100%; height: 100%;
    padding: 24px;
    z-index: 6;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    box-sizing: border-box;
    background: linear-gradient(to top, rgba(0, 0, 0, 0.85) 0%, rgba(0, 0, 0, 0.4) 60%, transparent 100%);
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.4s cubic-bezier(0.16, 1, 0.3, 1), transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
    pointer-events: none;
  }
  
  .musubi-card:hover .musubi-info {
    opacity: 1;
    transform: translateY(0);
  }
  
  .musubi-title {
    font-size: 1.2rem;
    font-weight: 700;
    color: #fff;
    margin: 0 0 8px 0;
    border-bottom: none;
    padding-bottom: 0;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
  }
  
  .musubi-desc {
    font-size: 0.82rem;
    color: rgba(255, 255, 255, 0.85);
    line-height: 1.5;
    margin: 0;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
  }
  
  .musubi-tag {
    align-self: flex-start;
    padding: 3px 8px;
    background: rgba(255, 255, 255, 0.12);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 4px;
    font-size: 0.68rem;
    color: #fff;
    margin-top: 14px;
    font-family: monospace;
    backdrop-filter: blur(4px);
  }
</style>

**目标：** 展示 AI 作为“灵魂容器”的力量——把无形的、主观的记忆，转化为有形的、高保真的媒介，得以世代保存。

### “媒介”的切入点：情感共鸣
MUSUBI 计划聚焦于 **“DreamX Factory”** 试点。我与表妹合作，捕捉她童年记忆中的“光线与温度”——那是传统摄影无法触及的领域。借助 AIGC，我们从“客观记录”走向了**“主观重建”**。

### AI 编排：方法论
这个项目不是“一键生成”，而是一次严谨的 **AI 编排** 实践：
*   **叙事采集：** 梳理记忆中的情感细节与视觉碎片。
*   **迭代式提示词工程：** 在 Midjourney 中使用自定义描述词，还原 1990 / 2000 年代童年审美特有的“朦胧感”与“怀旧感”。
*   **验证：** 一个反馈闭环——由当事人对生成画面的“情感准确度”给出反馈，反复调整，直到还原出主观的真实。

<h3 class="musubi-section-title">视觉画廊：MUSUBI 完整作品集</h3>
*以下是我们名为《怀旧的几何》的试点研究完整策展，以一面无限滚动的数字艺术墙呈现。我们通过迭代式 AI 编排，重建了反复出现的梦境碎片。将鼠标悬停在墙面上可暂停滚动；悬停在任意作品上可查看其细节、提示与动态图层。*

<div class="musubi-marquee-section">
  <!-- Track 1: Scrolls Left -->
  <div class="musubi-marquee-track scroll-left">
    <div class="musubi-marquee-group">

      <!-- Card 2 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-1.png" alt="守望者">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">守望者</h4>
          <p class="musubi-desc">描绘一座巨大纪念碑高耸于寂静城市之上的压迫感，捕捉童年噩梦中的脆弱与无助。</p>
          <span class="musubi-tag">美学：低调光 / 尺度感</span>
        </div>
      </div>
      <!-- Card 3 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-4.png" alt="车站的回声">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">车站的回声</h4>
          <p class="musubi-desc">捕捉雨中被遗忘的车站里，一块孤零零发着光的广告牌，着重表现湿漉漉的柏油路质感、柔焦与环境漏光。</p>
          <span class="musubi-tag">美学：雨夜 / 弱光</span>
        </div>
      </div>
      <!-- Card 8 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/犬女.jpg" alt="犬女">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">犬女</h4>
          <p class="musubi-desc">重建关于一位忠诚童年伙伴的记忆。画面融合东方传统氛围绘画与柔和光线，描绘小女孩与守护她的犬之间无声而心灵相通的对话。</p>
          <span class="musubi-tag">美学：传统朦胧 / 情感</span>
        </div>
      </div>
      <!-- Card 10 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/大慈大悲麻将厅.png" alt="大慈大悲麻将厅">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">大慈大悲麻将厅</h4>
          <p class="musubi-desc">重建长辈们打牌的老街坊麻将馆里那份热闹的朦胧，在明亮的日光灯管下，把慈悲的宗教符号与噼啪作响的牌声融为一体。</p>
          <span class="musubi-tag">美学：怀旧牌馆 / 灵性写实</span>
        </div>
      </div>
      <!-- Card 12 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/放生.png" alt="放生">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">放生</h4>
          <p class="musubi-desc">一幅梦境：把被困的金鱼放生到雾气缭绕、微微发光的山间湖泊，寄托放下与自我超越的主题。</p>
          <span class="musubi-tag">美学：神秘雾气 / 仪式</span>
        </div>
      </div>
      <!-- Card 14 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/游戏人生.png" alt="游戏人生">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">游戏人生</h4>
          <p class="musubi-desc">描绘童年时在复古游戏厅度过的午后，发光的 CRT 屏幕在稚嫩的脸上投下斑斓的光影，虚拟游戏与现实交融。</p>
          <span class="musubi-tag">美学：复古街机 / 赛博朋克暖调</span>
        </div>
      </div>
      <!-- Card 16 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/离别.jpeg" alt="离别">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">离别</h4>
          <p class="musubi-desc">捕捉长途汽车站安静而伤感的落日，象征童年离别的沉重与漫漫长路。</p>
          <span class="musubi-tag">美学：黄金时刻 / 忧郁</span>
        </div>
      </div>
      <!-- Card 18 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/阴影.png" alt="阴影">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">阴影</h4>
          <p class="musubi-desc">探索童年恐惧的心理图景——月光下，一道高大而沉默的影子横亘在狭窄卧室的墙上。</p>
          <span class="musubi-tag">美学：高对比明暗 / 尺度感</span>
        </div>
      </div>
    </div>
    
    <!-- Cloned Group for Seamless Loop -->
    <div class="musubi-marquee-group" aria-hidden="true">

      <!-- Card 2 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-1.png" alt="守望者">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">守望者</h4>
          <p class="musubi-desc">描绘一座巨大纪念碑高耸于寂静城市之上的压迫感，捕捉童年噩梦中的脆弱与无助。</p>
          <span class="musubi-tag">美学：低调光 / 尺度感</span>
        </div>
      </div>
      <!-- Card 3 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-4.png" alt="车站的回声">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">车站的回声</h4>
          <p class="musubi-desc">捕捉雨中被遗忘的车站里，一块孤零零发着光的广告牌，着重表现湿漉漉的柏油路质感、柔焦与环境漏光。</p>
          <span class="musubi-tag">美学：雨夜 / 弱光</span>
        </div>
      </div>
      <!-- Card 8 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/犬女.jpg" alt="犬女">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">犬女</h4>
          <p class="musubi-desc">重建关于一位忠诚童年伙伴的记忆。画面融合东方传统氛围绘画与柔和光线，描绘小女孩与守护她的犬之间无声而心灵相通的对话。</p>
          <span class="musubi-tag">美学：传统朦胧 / 情感</span>
        </div>
      </div>
      <!-- Card 10 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/大慈大悲麻将厅.png" alt="大慈大悲麻将厅">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">大慈大悲麻将厅</h4>
          <p class="musubi-desc">重建长辈们打牌的老街坊麻将馆里那份热闹的朦胧，在明亮的日光灯管下，把慈悲的宗教符号与噼啪作响的牌声融为一体。</p>
          <span class="musubi-tag">美学：怀旧牌馆 / 灵性写实</span>
        </div>
      </div>
      <!-- Card 12 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/放生.png" alt="放生">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">放生</h4>
          <p class="musubi-desc">一幅梦境：把被困的金鱼放生到雾气缭绕、微微发光的山间湖泊，寄托放下与自我超越的主题。</p>
          <span class="musubi-tag">美学：神秘雾气 / 仪式</span>
        </div>
      </div>
      <!-- Card 14 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/游戏人生.png" alt="游戏人生">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">游戏人生</h4>
          <p class="musubi-desc">描绘童年时在复古游戏厅度过的午后，发光的 CRT 屏幕在稚嫩的脸上投下斑斓的光影，虚拟游戏与现实交融。</p>
          <span class="musubi-tag">美学：复古街机 / 赛博朋克暖调</span>
        </div>
      </div>
      <!-- Card 16 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/离别.jpeg" alt="离别">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">离别</h4>
          <p class="musubi-desc">捕捉长途汽车站安静而伤感的落日，象征童年离别的沉重与漫漫长路。</p>
          <span class="musubi-tag">美学：黄金时刻 / 忧郁</span>
        </div>
      </div>
      <!-- Card 18 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/阴影.png" alt="阴影">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">阴影</h4>
          <p class="musubi-desc">探索童年恐惧的心理图景——月光下，一道高大而沉默的影子横亘在狭窄卧室的墙上。</p>
          <span class="musubi-tag">美学：高对比明暗 / 尺度感</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Track 2: Scrolls Right -->
  <div class="musubi-marquee-track scroll-right">
    <div class="musubi-marquee-group">
      <!-- Card 4 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-5.jpg" alt="院子里的金鱼（封面）">
          <video autoplay loop muted playsinline>
            <source src="/images/musubi/musubi-5.mp4" type="video/mp4">
          </video>
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">院子里的金鱼（动态）</h4>
          <p class="musubi-desc">一个巨大的塑料金鱼袋漂浮在居民院子里晾衣绳的上方。悬停即可播放动态循环，在炎热的夏日天空下，水波摇曳，橙色的金鱼熠熠发光。</p>
          <span class="musubi-tag">美学：VHS 循环 / 夏日</span>
        </div>
      </div>
      <!-- Card 5 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-2.png" alt="忧郁的独奏会">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">忧郁的独奏会</h4>
          <p class="musubi-desc">一幅超现实主义梦境，自然与过时的科技交融：一位电视机头的钢琴家，在一朵“流血”的天界之花下演奏。</p>
          <span class="musubi-tag">美学：超现实 / 隐喻</span>
        </div>
      </div>
      <!-- Card 9 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/銀翼.png" alt="银翼">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">银翼</h4>
          <p class="musubi-desc">一幅富有感染力的科幻梦境，机械之翼在高空捕捉清冷的光。重现童年对飞行和宏伟机械结构的着迷。</p>
          <span class="musubi-tag">美学：赛博机械 / 高对比金属</span>
        </div>
      </div>
      <!-- Card 6 -->
      <div class="musubi-card">
        <div class="musubi-media-container video-only-container">
          <video autoplay loop muted playsinline class="video-only">
            <source src="/images/musubi/musubi-6.mp4" type="video/mp4">
          </video>
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">河岸仪式（动态）</h4>
          <p class="musubi-desc">黄昏时分，传统折扇排成完美的圆形，漂浮在幽暗静谧的河边石阶之上。重现一段旧日记忆中潮湿的空气与碧玉般的色调。</p>
          <span class="musubi-tag">美学：玉金 / 河岸</span>
        </div>
      </div>
      <!-- Card 7 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-7.png" alt="月下庭院">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">月下庭院</h4>
          <p class="musubi-desc">清冷月光下的古老庭院，纸灯笼投下微弱的暖光。灵感来自古典志怪故事（《聊斋》），捕捉一种宁静却诡异的空寂。</p>
          <span class="musubi-tag">美学：聊斋 / 单色</span>
        </div>
      </div>
      <!-- Card 11 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/大鱼.png" alt="大鱼">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">大鱼</h4>
          <p class="musubi-desc">重现一个反复出现的童年梦境：夏日骤雨中，一条古老而巨大的天界之鱼，静静游过街巷民居的瓦片屋顶。</p>
          <span class="musubi-tag">美学：天界巨兽 / 梦境</span>
        </div>
      </div>
      <!-- Card 13 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/梦中人.png" alt="梦中人">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">梦中人</h4>
          <p class="musubi-desc">描绘一个在雾气弥漫的站台上静静等待、周身发光的身影，象征着那些只在睡梦中才能相遇的记忆的化身。</p>
          <span class="musubi-tag">美学：空灵肖像 / 弱光</span>
        </div>
      </div>
      <!-- Card 15 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/游戏人生2.png" alt="游戏人生（二）">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">游戏人生（二）</h4>
          <p class="musubi-desc">虚拟旅程的延续，聚焦于模拟摇杆的机械之美，以及孩子对像素梦境世界的深深沉浸。</p>
          <span class="musubi-tag">美学：CRT 怀旧 / 模拟科技</span>
        </div>
      </div>
      <!-- Card 17 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/自渡.png" alt="自渡">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">自渡</h4>
          <p class="musubi-desc">一个深沉而内省的场景：一个人独自划船，穿过幽暗的星海，驶向远方的灯塔，探讨成长与自我渡越的主题。</p>
          <span class="musubi-tag">美学：星空虚境 / 内省</span>
        </div>
      </div>
      <!-- Card 19 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/鱼怪.png" alt="鱼怪">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">鱼怪</h4>
          <p class="musubi-desc">重建受民间传说启发的噩梦：一只温和的多眼河灵从幽暗的水中升起，童年的好奇与古老的神话交织在一起。</p>
          <span class="musubi-tag">美学：民俗恐怖 / 暗玉</span>
        </div>
      </div>
    </div>
    
    <!-- Cloned Group for Seamless Loop -->
    <div class="musubi-marquee-group" aria-hidden="true">
      <!-- Card 4 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-5.jpg" alt="院子里的金鱼（封面）">
          <video autoplay loop muted playsinline>
            <source src="/images/musubi/musubi-5.mp4" type="video/mp4">
          </video>
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">院子里的金鱼（动态）</h4>
          <p class="musubi-desc">一个巨大的塑料金鱼袋漂浮在居民院子里晾衣绳的上方。悬停即可播放动态循环，在炎热的夏日天空下，水波摇曳，橙色的金鱼熠熠发光。</p>
          <span class="musubi-tag">美学：VHS 循环 / 夏日</span>
        </div>
      </div>
      <!-- Card 5 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-2.png" alt="忧郁的独奏会">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">忧郁的独奏会</h4>
          <p class="musubi-desc">一幅超现实主义梦境，自然与过时的科技交融：一位电视机头的钢琴家，在一朵“流血”的天界之花下演奏。</p>
          <span class="musubi-tag">美学：超现实 / 隐喻</span>
        </div>
      </div>
      <!-- Card 9 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/銀翼.png" alt="银翼">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">银翼</h4>
          <p class="musubi-desc">一幅富有感染力的科幻梦境，机械之翼在高空捕捉清冷的光。重现童年对飞行和宏伟机械结构的着迷。</p>
          <span class="musubi-tag">美学：赛博机械 / 高对比金属</span>
        </div>
      </div>
      <!-- Card 6 -->
      <div class="musubi-card">
        <div class="musubi-media-container video-only-container">
          <video autoplay loop muted playsinline class="video-only">
            <source src="/images/musubi/musubi-6.mp4" type="video/mp4">
          </video>
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">河岸仪式（动态）</h4>
          <p class="musubi-desc">黄昏时分，传统折扇排成完美的圆形，漂浮在幽暗静谧的河边石阶之上。重现一段旧日记忆中潮湿的空气与碧玉般的色调。</p>
          <span class="musubi-tag">美学：玉金 / 河岸</span>
        </div>
      </div>
      <!-- Card 7 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/musubi-7.png" alt="月下庭院">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">月下庭院</h4>
          <p class="musubi-desc">清冷月光下的古老庭院，纸灯笼投下微弱的暖光。灵感来自古典志怪故事（《聊斋》），捕捉一种宁静却诡异的空寂。</p>
          <span class="musubi-tag">美学：聊斋 / 单色</span>
        </div>
      </div>
      <!-- Card 11 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/大鱼.png" alt="大鱼">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">大鱼</h4>
          <p class="musubi-desc">重现一个反复出现的童年梦境：夏日骤雨中，一条古老而巨大的天界之鱼，静静游过街巷民居的瓦片屋顶。</p>
          <span class="musubi-tag">美学：天界巨兽 / 梦境</span>
        </div>
      </div>
      <!-- Card 13 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/梦中人.png" alt="梦中人">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">梦中人</h4>
          <p class="musubi-desc">描绘一个在雾气弥漫的站台上静静等待、周身发光的身影，象征着那些只在睡梦中才能相遇的记忆的化身。</p>
          <span class="musubi-tag">美学：空灵肖像 / 弱光</span>
        </div>
      </div>
      <!-- Card 15 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/游戏人生2.png" alt="游戏人生（二）">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">游戏人生（二）</h4>
          <p class="musubi-desc">虚拟旅程的延续，聚焦于模拟摇杆的机械之美，以及孩子对像素梦境世界的深深沉浸。</p>
          <span class="musubi-tag">美学：CRT 怀旧 / 模拟科技</span>
        </div>
      </div>
      <!-- Card 17 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/自渡.png" alt="自渡">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">自渡</h4>
          <p class="musubi-desc">一个深沉而内省的场景：一个人独自划船，穿过幽暗的星海，驶向远方的灯塔，探讨成长与自我渡越的主题。</p>
          <span class="musubi-tag">美学：星空虚境 / 内省</span>
        </div>
      </div>
      <!-- Card 19 -->
      <div class="musubi-card">
        <div class="musubi-media-container">
          <img src="/images/musubi/鱼怪.png" alt="鱼怪">
        </div>
        <div class="musubi-info">
          <h4 class="musubi-title">鱼怪</h4>
          <p class="musubi-desc">重建受民间传说启发的噩梦：一只温和的多眼河灵从幽暗的水中升起，童年的好奇与古老的神话交织在一起。</p>
          <span class="musubi-tag">美学：民俗恐怖 / 暗玉</span>
        </div>
      </div>
    </div>
  </div>
</div>

### 未来：从艺术到资产
MUSUBI 计划是一个 2060 愿景的基石：在那个未来，这些记忆由**不可篡改人格协议（IPP）**保护，并在**数字遗产信托**中进行管理。它证明了技术能够理解和抚慰人心，同时创造长期的文化价值。

---
**技术 / 工具：** Midjourney（v6）、Runway Gen-2（用于动态循环）、提示词工程、Adobe Photoshop（后期处理）、安全数据存储逻辑。

