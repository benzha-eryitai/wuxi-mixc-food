<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>无锡万象城 · 全区域美食攻略</title>
<style>
  :root{
    --ink:#1b1f23; --ink2:#4a5259; --line:#e2ddd5; --paper:#fbf9f5;
    --lake:#2f6f73; --lake-l:#e3efef; --terra:#b4552f;
    --sand:#efe7d8; --gold:#a8813c; --white:#fff;
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  body{
    margin:0;background:var(--paper);color:var(--ink);
    font-family:-apple-system,"PingFang SC","Microsoft YaHei","Hiragino Sans GB","Source Han Sans SC",sans-serif;
    line-height:1.6;font-size:15px;
  }
  .wrap{max-width:1080px;margin:0 auto;padding:0 18px 64px}
  /* header */
  header{padding:38px 0 18px;border-bottom:1px solid var(--line)}
  .kicker{font-size:12px;letter-spacing:.22em;color:var(--gold);text-transform:uppercase}
  h1{margin:8px 0 6px;font-size:32px;line-height:1.25;letter-spacing:-.5px;font-weight:800}
  h1 span{color:var(--lake)}
  .sub{color:#4a5259;font-size:14px}
  .chips-top{margin-top:14px;display:flex;flex-wrap:wrap;gap:8px}
  .pill{background:var(--white);border:1px solid var(--line);border-radius:999px;padding:5px 12px;font-size:12.5px;color:var(--ink2)}
  .pill b{color:var(--ink);font-weight:700}
  /* section */
  section{margin-top:34px}
  .h2{display:flex;align-items:baseline;gap:10px;margin-bottom:14px}
  .h2 h2{margin:0;font-size:19px;font-weight:800;letter-spacing:-.2px}
  .h2 small{color:var(--ink2);font-size:12.5px}
  /* map */
  .mapcard{background:var(--white);border:1px solid var(--line);border-radius:16px;padding:8px 8px 4px;overflow:hidden}
  svg{display:block;width:100%;height:auto}
  .zone{cursor:pointer}
  .zone rect.zbody{transition:fill .18s,stroke .18s}
  .zone:hover rect.zbody{fill:#f2ece1}
  .zone.on rect.zbody{fill:var(--lake-l);stroke:var(--lake);stroke-width:2}
  .zt{font-size:13px;font-weight:700;fill:var(--ink)}
  .zs{font-size:11px;fill:var(--ink2)}
  .cnt{font-size:11px;font-weight:700;fill:var(--lake)}
  .water{fill:#d9e8e9}
  .wlabel{fill:#4e8f93;font-size:12px;letter-spacing:.3em}
  .legend{display:flex;gap:16px;flex-wrap:wrap;padding:8px 12px 10px;font-size:12px;color:var(--ink2)}
  .dot{display:inline-block;width:9px;height:9px;border-radius:2px;margin-right:6px;vertical-align:1px}
  /* filters */
  .bar{position:sticky;top:0;z-index:9;background:rgba(251,249,245,.95);backdrop-filter:blur(8px);padding:12px 0;border-bottom:1px solid var(--line);margin-top:22px}
  .searchrow{display:flex;gap:10px}
  input[type=search]{
    flex:1;border:1px solid var(--line);background:var(--white);border-radius:10px;
    padding:11px 14px;font-size:14.5px;color:var(--ink);outline:none;font-family:inherit
  }
  input[type=search]:focus{border-color:var(--lake);box-shadow:0 0 0 3px rgba(47,111,115,.12)}
  .frow{display:flex;gap:7px;flex-wrap:wrap;margin-top:9px;align-items:center}
  .frow .lab{font-size:12px;color:var(--ink2);margin-right:2px}
  button.chip{
    border:1px solid var(--line);background:var(--white);color:var(--ink2);
    border-radius:999px;padding:6px 13px;font-size:13px;cursor:pointer;font-family:inherit;transition:.15s
  }
  button.chip:hover{border-color:#c9c0b2}
  button.chip.on{background:var(--ink);border-color:var(--ink);color:#fff}
  /* cards */
  .meta{display:flex;justify-content:space-between;align-items:baseline;margin:18px 0 4px;font-size:12.5px;color:var(--ink2)}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(268px,1fr));gap:12px;margin-top:10px;align-items:stretch}
  .card{background:var(--white);border:1px solid var(--line);border-radius:13px;padding:15px 15px 14px;display:flex;flex-direction:column;gap:7px}
  .cname{font-size:15.5px;font-weight:750;letter-spacing:-.2px;display:flex;align-items:baseline;gap:7px;flex-wrap:wrap}
  .rank{font-size:11px;color:#b9ae9c;font-weight:600;font-variant-numeric:tabular-nums}
  .loc{font-size:12.5px;color:#3f474c}
  .loc em{font-style:normal;color:var(--lake);font-weight:600}
  .dish{font-size:13px;color:#2f363b}
  .dish span{color:#9a917f}
  .tags{display:flex;gap:6px;flex-wrap:wrap;margin-top:2px}
  .tag{font-size:11.5px;padding:2px 8px;border-radius:6px;background:#f4efe6;color:#7d7159}
  .tag.lake{background:var(--lake-l);color:#255c60}
  .tag.gold{background:#f7efdd;color:#8a6a24}
  .per{font-size:12px;color:#4a5259;border-top:1px dashed var(--line);padding-top:7px;margin-top:auto}
  .per b{color:var(--ink);font-size:14px}
  .empty{padding:40px 0;text-align:center;color:var(--ink2);font-size:14px;display:none}
  /* routes */
  .routes{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:12px}
  .route{background:var(--white);border:1px solid var(--line);border-radius:13px;padding:16px}
  .route h3{margin:0 0 6px;font-size:15px}
  .route .t{font-size:12px;color:var(--gold);letter-spacing:.06em;margin-bottom:6px}
  .route p{margin:0;font-size:13.5px;color:#3d4449}
  .route p+p{margin-top:6px}
  /* notes */
  .note{background:#f6f2ea;border-left:3px solid var(--gold);border-radius:0 10px 10px 0;padding:14px 16px;font-size:13px;color:#4d4638}
  .note b{color:#3a3427}
  .note ul{margin:6px 0 0;padding-left:18px}
  .note li{margin:3px 0}
  footer{margin-top:40px;padding-top:16px;border-top:1px solid var(--line);font-size:12px;color:#756e5f}
  details{background:var(--white);border:1px solid var(--line);border-radius:12px;padding:0 14px;margin-top:12px}
  summary{cursor:pointer;padding:12px 0;font-size:14px;font-weight:700}
  details ol{margin:0 0 14px;padding-left:20px;font-size:13.5px;color:#3d4449}
  details li{margin:6px 0}
  code{background:#f2ede3;border-radius:4px;padding:1px 5px;font-size:12.5px}
  @media (max-width:640px){
    h1{font-size:25px}
    .wrap{padding:0 14px 48px}
    .bar{padding:10px 0}
    .grid{grid-template-columns:1fr}
  }
</style>
</head>
<body>
<div class="wrap">

<header>
  <div class="kicker">Wuxi MixC · Food Map</div>
  <h1>无锡万象城 <span>全区域美食攻略</span></h1>
  <div class="sub">东区 · 沿湖街区 · 西区，三片区域一次查清；点分布图任意一片即可筛选。</div>
  <div class="chips-top">
    <span class="pill">收录 <b id="topN">0</b> 家</span>
    <span class="pill">湖景位 <b id="topL">0</b> 家</span>
    <span class="pill">人均 ≤60 元 <b id="topC">0</b> 家</span>
    <span class="pill">数据截至 <b>2026-12-01</b></span>
  </div>
</header>

<section>
  <div class="h2"><h2>区域分布</h2><small>东区（金石路88号）与西区（金石路188号）地面隔一条路，B1 经地铁通道连通</small></div>
  <div class="mapcard">
    <svg viewBox="0 0 960 440" role="img" aria-label="无锡万象城东区、沿湖街区、西区分布示意">
      <defs>
        <pattern id="hatch" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
          <line x1="0" y1="0" x2="0" y2="6" stroke="#e6dfd2" stroke-width="2"/>
        </pattern>
      </defs>

      <!-- water -->
      <path class="water" d="M0,386 C180,372 300,404 470,392 C650,379 780,404 960,390 L960,440 L0,440 Z"/>
      <text class="wlabel" x="806" y="424">蠡 湖</text>

      <!-- west block -->
      <g class="zone" data-zone="西区" id="z-west">
        <rect class="zbody" x="34" y="54" width="286" height="300" rx="14" fill="#fff" stroke="#ded7ca" stroke-width="1.4"/>
        <text class="zt" x="54" y="82">西区</text>
        <text class="zs" x="54" y="101">金石路188号 · 2026年6月开业</text>
        <rect x="54" y="116" width="112" height="212" rx="9" fill="#faf7f1" stroke="#e6dfd2"/>
        <text class="zt" x="66" y="140">室内 B1–L4</text>
        <text class="zs" x="66" y="158">B1 轻餐·零食·盒马</text>
        <text class="zs" x="66" y="176">L2 烤鸭·自助</text>
        <text class="zs" x="66" y="194">L3 中东·南洋·泰式</text>
        <text class="zs" x="66" y="212">L4 火锅·韩法</text>
        <rect x="178" y="116" width="122" height="120" rx="9" fill="#faf7f1" stroke="#e6dfd2"/>
        <text class="zt" x="190" y="140">漫巷 · 街区</text>
        <text class="zs" x="190" y="158">西餐·酒馆·茶饮</text>
        <text class="zs" x="190" y="176">街区二楼：蒸汽海鲜</text>
        <rect x="178" y="248" width="122" height="80" rx="9" fill="url(#hatch)" stroke="#e6dfd2"/>
        <text class="zt" x="190" y="272">微丘广场</text>
        <text class="zs" x="190" y="290">下沉广场·湖景座位</text>
        <text class="cnt" x="54" y="344" id="c-west">— 家</text>
      </g>

      <!-- metro link -->
      <g>
        <line x1="326" y1="200" x2="612" y2="200" stroke="#c3b9a6" stroke-width="2" stroke-dasharray="7 6"/>
        <circle cx="469" cy="200" r="5" fill="#fff" stroke="#a8813c" stroke-width="2"/>
        <text class="zs" x="469" y="186" text-anchor="middle" style="font-weight:700;fill:#8a6a24">地铁4号线 · 大剧院站</text>
        <text class="zs" x="469" y="220" text-anchor="middle">B1 通道串联东西区</text>
      </g>

      <!-- east block -->
      <g class="zone" data-zone="东区" id="z-east">
        <rect class="zbody" x="648" y="40" width="278" height="212" rx="14" fill="#fff" stroke="#ded7ca" stroke-width="1.4"/>
        <text class="zt" x="666" y="68">东区</text>
        <text class="zs" x="666" y="87">金石路88号 · 开业12年</text>
        <rect x="666" y="100" width="118" height="132" rx="9" fill="#faf7f1" stroke="#e6dfd2"/>
        <text class="zt" x="678" y="122">室内 B1–L4</text>
        <text class="zs" x="678" y="140">B1 快餐·茶饮</text>
        <text class="zs" x="678" y="158">L1–L2 正餐·日料</text>
        <text class="zs" x="678" y="176">L3–L4 火锅·自助</text>
        <rect x="792" y="100" width="116" height="132" rx="9" fill="#faf7f1" stroke="#e6dfd2"/>
        <text class="zt" x="804" y="122">外场 1–6 号楼</text>
        <text class="zs" x="804" y="140">临湖独栋</text>
        <text class="zs" x="804" y="158">川菜·粤式火锅</text>
        <text class="cnt" x="666" y="240" id="c-east">— 家</text>
      </g>

      <!-- lakefront strip -->
      <g class="zone" data-zone="沿湖" id="z-lake">
        <rect class="zbody" x="648" y="272" width="278" height="96" rx="14" fill="#fff" stroke="#ded7ca" stroke-width="1.4"/>
        <text class="zt" x="666" y="298">沿湖街区 L15x–L19x</text>
        <text class="zs" x="666" y="316">日料·湖景宴请·本帮·茶饮</text>
        <text class="zs" x="666" y="334">二楼临窗位是看日落的最佳机位</text>
        <text class="cnt" x="666" y="356" id="c-lake">— 家</text>
      </g>
    </svg>
    <div class="legend">
      <span><i class="dot" style="background:#faf7f1;border:1px solid #ded7ca"></i>室内主楼</span>
      <span><i class="dot" style="background:#d9e8e9"></i>蠡湖水面</span>
      <span><i class="dot" style="background:#e3efef;border:1px solid #2f6f73"></i>当前筛选</span>
      <span>示意图按区域位置绘制，不代表精确铺位坐标</span>
    </div>
  </div>
</section>

<div class="bar">
  <div class="searchrow">
    <input type="search" id="q" placeholder="搜店名或招牌菜，如：鹅肝饭 / 烤鸭 / 寿司">
  </div>
  <div class="frow" id="zonebar">
    <span class="lab">区域</span>
    <button class="chip on" data-zone="all">全部</button>
    <button class="chip" data-zone="东区">东区</button>
    <button class="chip" data-zone="沿湖">沿湖街区</button>
    <button class="chip" data-zone="西区">西区</button>
  </div>
  <div class="frow" id="catbar"><span class="lab">品类</span></div>
</div>

<section style="margin-top:14px">
  <div class="meta"><span id="count">共 0 家</span><span id="hint">按人均从低到高排列 · 人均为空表示平台未标</span></div>
  <div class="grid" id="grid"></div>
  <div class="empty" id="empty">没有匹配的店，换个关键词试试（如「火锅」「湖景」「寿司」）。</div>
</section>

<section>
  <div class="h2"><h2>三条现成吃法</h2><small>按人均和动线配好的组合，直接照着走</small></div>
  <div class="routes">
    <div class="route">
      <div class="t">约会 / 看日落</div>
      <h3>沿湖街区一顿饭</h3>
      <p>先到 <b>米桃·蠡湖山房</b> 或 <b>溪荟·无锡宴</b> 订靠窗位，点一条松鼠桂鱼，日落前 40 分钟入座最稳。</p>
      <p>饭后顺沿湖步道走 10 分钟到大剧院，人均 120–170 元。</p>
    </div>
    <div class="route">
      <div class="t">朋友 / 吃肉</div>
      <h3>西区吃完再逛</h3>
      <p><b>松蒸 Chill Steam</b>（街区二楼）蒸海鲜，最后那锅海鲜粥是重点，人均约 200 元。</p>
      <p>不想吃海鲜换 <b>小大董烤鸭</b> 或 <b>三出山火锅</b>，饭后街区看湖景。</p>
    </div>
    <div class="route">
      <div class="t">工作日 / 赶时间</div>
      <h3>B1 二十分钟解决</h3>
      <p>东区 B1：<b>马记永</b>牛肉面、<b>池奈</b>咖喱蛋包饭、<b>米村拌饭</b>，人均 30–45 元。</p>
      <p>西区 B1：<b>椿芽拌川</b>、<b>堡治汉堡</b>，地铁通道直达，不用出站。</p>
    </div>
  </div>
</section>

<section>
  <div class="h2"><h2>使用与数据说明</h2></div>
  <div class="note">
    <b>怎么看这份攻略</b>
    <ul>
      <li>楼层与铺位能查到具体编号的已逐条标出（如 L1-93、L172N、B1-5），查不到的写「铺位待核」，不臆造。</li>
      <li>人均取自平台公开快照，商圈调价频繁，到店前建议再确认一次；自助、海鲜按时价浮动较大。</li>
      <li>湖景位不是每桌都有，热门店靠窗桌通常要提前订，节假日建议 1–2 天前订位。</li>
      <li>本页离线可用：下载后双击即可打开，不需要联网，也不依赖任何外部图片和字体。</li>
    </ul>
  </div>

  <details>
    <summary>放到 GitHub 上做成一个链接（3 步，约 2 分钟）</summary>
    <ol>
      <li>登录 GitHub，点右上角 <b>+ → New repository</b>，名字填 <code>wuxi-mixc-food</code>，选 <b>Public</b>，点 <b>Create repository</b>。</li>
      <li>进入仓库，点 <b>Add file → Upload files</b>，把这个 <code>index.html</code> 拖进去，点 <b>Commit changes</b>。</li>
      <li>仓库顶部 <b>Settings → Pages</b>，Source 选 <b>Deploy from a branch</b>，Branch 选 <b>main</b>、目录选 <b>/(root)</b>，点 <b>Save</b>。等约 1 分钟，访问 <code>https://你的用户名.github.io/wuxi-mixc-food/</code>。</li>
    </ol>
    <p style="font-size:13px;color:#4d4638">手机打开这个链接同样能搜索、筛选；想改内容，直接在 GitHub 网页里编辑 index.html 里的数据段即可。</p>
  </details>
</section>

<footer>
  无锡万象城全区域美食攻略 · 编制 2026-12-01 · 门店信息以商场现场与商户公告为准
</footer>
</div>

<script>
const DATA = [
/* ===== 东区 · 沿湖街区 ===== */
{n:"米桃·蠡湖山房",z:"沿湖",loc:"沿湖餐饮 2 楼",c:"江浙本帮",p:121,d:"松鼠桂鱼、海鲜乌米泡饭、桃花烤鸡",t:["湖景","4.8分"],no:"订位时说靠窗，日落位最抢手"},
{n:"溪荟·无锡宴",z:"东区",loc:"东区 2 楼（大剧院东侧）",c:"江浙本帮",p:167,d:"梁溪脆鳝、三虾面筋煲、花雕熟醉大虾",t:["湖景","4.8分"],no:"民国风湖景餐厅，适合带长辈"},
{n:"雀蓝川菜",z:"东区",loc:"外场 6 号楼 2 层",c:"川湘",p:99,d:"德胜枣木烤鸭、澄湖蟹炒年糕、藤椒鲟龙鱼",t:["湖景"],no:"晚餐要湖景座位，日落配烤鸭"},
{n:"隐松海鲜火锅·粤菜",z:"东区",loc:"临湖 6 号楼 1 楼 / L1-96",c:"粤港",p:702,d:"金牌花胶鸡、脆皮乳鸽、椒盐鱼骨",t:["宴请"],no:"人均高，适合商务请客，包间建议先问低消"},
{n:"翌日食鱼·HoF buranchi",z:"沿湖",loc:"沿湖街区 L182 铺",c:"日料",p:123,d:"花艺寿喜锅、金枪鱼布拉塔沙拉",t:["湖景"],no:"日式 brunch，出片率高"},
{n:"Moon向北日式料理",z:"沿湖",loc:"L172N（金泰兰斜对面）",c:"日料",p:108,d:"鹅肝饭、蛋包饭、地狱拉面、烧鸟",t:["热门"],no:"11:00–14:00、16:30–21:00"},
{n:"金泰兰 KINGTHAIA",z:"沿湖",loc:"L189N / L190N",c:"异国",p:null,d:"泰式咖喱、冬阴功",t:[],no:"沿湖铺位，泰餐里较稳的一家"},
{n:"之外 Cheeway",z:"沿湖",loc:"沿湖街区（铺位待核）",c:"西餐",p:null,d:"澳和直火牛肋条、砂锅洋芋油焖鸡",t:["湖景","热门"],no:"暖调湖景小馆，周末有驻唱"},
{n:"有山不远",z:"西区",loc:"西区 L4（无锡首店）",c:"西餐",p:null,d:"金头鲷两吃、烧椒牛肉鹅肝饭",t:["森系"],no:"满屋绿植，夜晚落地窗看城市灯火"},
{n:"王品台塑牛排",z:"东区",loc:"L1 层",c:"西餐",p:null,d:"台塑牛排套餐",t:["宴请"],no:"老牌牛排，套餐制"},
{n:"牛排家 5US'PRIME",z:"东区",loc:"L1-93",c:"西餐",p:null,d:"干式熟成牛排",t:[],no:"东区湖岸餐饮改造后进驻"},
{n:"彼德西餐厅",z:"东区",loc:"L1-48",c:"西餐",p:null,d:"意面、披萨",t:[],no:"开业多年，家庭客多"},
{n:"Wagas 沃歌斯",z:"东区",loc:"L1-48",c:"西餐",p:null,d:"沙拉、三明治、轻食",t:["轻食"],no:"工作日中午快，适合减脂"},
{n:"龙吟大江户",z:"东区",loc:"L2-24",c:"日料",p:null,d:"刺身、寿司、天妇罗",t:[],no:"日式正餐，包间可订"},
{n:"寿司郎",z:"东区",loc:"东区（铺位待核）",c:"日料",p:null,d:"回转寿司、厚切三文鱼",t:["无锡首店"],no:"无锡首家，饭点排队久"},
{n:"NEED 创意韩国料理",z:"东区",loc:"L1-78",c:"韩餐",p:103,d:"马苏里拉芝士辣炒鸡、蜂蜜无花果雪冰",t:["热门"],no:"17:00 开餐，甜品出片"},
{n:"西塔老太太泥炉烤肉",z:"东区",loc:"4 层",c:"烧肉烧烤",p:100,d:"老太太特色瘦牛、特味牛五花",t:[],no:"韩式泥炉，肉量足"},
{n:"炭围日式烧肉",z:"东区",loc:"F1",c:"烧肉烧烤",p:null,d:"和牛、厚切牛舌",t:[],no:"日式烧肉，可代烤"},
{n:"藏の炎烤·荷尔蒙烧肉酒场",z:"东区",loc:"L1-61、62（喜茶对面）",c:"烧肉烧烤",p:null,d:"内脏串、烧肉拼盘",t:["夜宵"],no:"营业到晚，配酒合适"},
{n:"山川小町烤肉",z:"东区",loc:"L1 层（铺位待核）",c:"烧肉烧烤",p:null,d:"烧肉拼盘、冷面",t:[],no:"性价比烤肉"},
{n:"山葵炙·鲜葵烤肉",z:"东区",loc:"（铺位待核）",c:"烧肉烧烤",p:97,d:"炙烤 WASABI 鳗鱼、浇汁肥牛",t:[],no:"现烤现吃"},
{n:"左庭右院鲜牛肉火锅",z:"东区",loc:"L4-5",c:"火锅",p:null,d:"鲜切吊龙、手打牛肉丸",t:[],no:"潮汕牛肉锅，涮 8 秒"},
{n:"捞王锅物料理",z:"东区",loc:"L1-93 / 95",c:"火锅",p:null,d:"胡椒猪肚鸡",t:[],no:"汤底是主角，适合带娃"},
{n:"云野菌夫松茸火锅",z:"东区",loc:"L1-59 / 60",c:"火锅",p:null,d:"松茸菌汤、野生菌拼盘",t:[],no:"清淡口，菌菇季最好吃"},
{n:"山缓缓火锅",z:"东区",loc:"（铺位待核）",c:"火锅",p:140,d:"奶香牛胸肉",t:[],no:"新派火锅，锅底偏奶香"},
{n:"South 上青闽南火锅",z:"东区",loc:"（铺位待核）",c:"火锅",p:138,d:"鲜切吊龙、胡椒黄鱼锅",t:[],no:"闽南风味锅底"},
{n:"七欣天",z:"东区",loc:"（铺位待核）",c:"火锅",p:null,d:"香辣蟹、海鲜锅",t:[],no:"吃蟹为主，可加配菜涮锅"},
{n:"太二酸菜鱼",z:"东区",loc:"L3-33-2",c:"川湘",p:81,d:"老坛子酸菜鱼、脆椒小皮蛋",t:[],no:"两人份一锅刚好"},
{n:"探鱼·鲜青椒爽麻烤鱼",z:"东区",loc:"L3-31",c:"川湘",p:90,d:"鲜青椒烤鱼",t:[],no:"可加配菜，适合聚餐"},
{n:"西贝莜面村",z:"东区",loc:"东区（大剧院侧）",c:"江浙本帮",p:90,d:"莜面、牛大骨、烤羊排",t:["带娃"],no:"上菜有沙漏，带孩子省心"},
{n:"绿茶餐厅",z:"东区",loc:"L2-25",c:"江浙本帮",p:58,d:"面包诱惑、绿茶饼、烤鸡",t:["性价比"],no:"人均低，适合学生党"},
{n:"拾味烹鲜·台州小网海鲜",z:"沿湖",loc:"沿湖 L2-23",c:"江浙本帮",p:129,d:"沙蒜绿豆面、家烧大白鲳、蜜汁红薯",t:["湖景"],no:"家宴型，人多更划算"},
{n:"上井精致料理",z:"东区",loc:"1-83 / 84",c:"日料",p:null,d:"刺身、铁板烧自助",t:["自助"],no:"点单式自助，适合大胃王"},
{n:"多伦多海鲜自助",z:"东区",loc:"2 楼（东园小馆旁）",c:"自助",p:null,d:"海鲜、烤肉自助",t:["自助"],no:"老牌自助，家庭聚餐多"},
{n:"星伦多自助料理·涮烤一体",z:"东区",loc:"（铺位待核）",c:"自助",p:98,d:"刺身、生蚝、涮烤",t:["自助"],no:"涮烤一体，17:00 开餐"},
{n:"合兴发茶冰室",z:"东区",loc:"L3 层（太二隔壁）",c:"粤港",p:null,d:"菠萝油、丝袜奶茶、碟头饭",t:["性价比"],no:"港式茶餐厅，下午茶合适"},
{n:"太兴餐厅",z:"东区",loc:"外场 1 层",c:"粤港",p:null,d:"烧味双拼、奶茶",t:[],no:"外场临街，进出方便"},
{n:"茴悦",z:"东区",loc:"（铺位待核）",c:"西餐",p:102,d:"经典谷饲牛排饭、蒜香安格斯牛肉",t:[],no:"简餐西式，工作日午市快"},
{n:"HABA 亲子西餐厅",z:"东区",loc:"2 楼",c:"西餐",p:null,d:"儿童套餐、意面",t:["带娃"],no:"有儿童游乐区，周末需等位"},
{n:"食其家",z:"东区",loc:"B1-5",c:"面饭快餐",p:null,d:"牛丼、咖喱饭",t:["快"],no:"出餐 3 分钟，赶时间首选"},
{n:"池奈日式咖喱蛋包饭",z:"东区",loc:"B1-7",c:"面饭快餐",p:null,d:"炸猪排咖喱蛋包饭",t:["快"],no:"蛋包饭现做，稍等 5 分钟"},
{n:"米村拌饭",z:"东区",loc:"B1 层",c:"面饭快餐",p:null,d:"石锅拌饭、部队锅",t:["快","性价比"],no:"免费小菜可续"},
{n:"马记永兰州牛肉面",z:"东区",loc:"LG1-54-1",c:"面饭快餐",p:null,d:"牛肉面、手抓羊肉",t:["快"],no:"面现拉，可免费加面"},
{n:"无夕",z:"东区",loc:"B1-3（肯德基往里走到底）",c:"面饭快餐",p:null,d:"简餐、面食",t:["快"],no:"位置偏里，人少"},
{n:"和合淳",z:"东区",loc:"B1-58",c:"面饭快餐",p:null,d:"家常简餐",t:["快"],no:"B1 快餐区"},
{n:"老韩煸鸡",z:"东区",loc:"B1 D9",c:"面饭快餐",p:null,d:"煸鸡、米饭套餐",t:["快"],no:"重口下饭"},
{n:"新石器烤肉",z:"东区",loc:"B1 层",c:"烧肉烧烤",p:null,d:"烤肉套餐",t:["性价比"],no:"B1 人均低，学生多"},
{n:"豪客来牛排",z:"东区",loc:"LG1-45",c:"西餐",p:null,d:"沙朗牛排、自助沙拉吧",t:["性价比","带娃"],no:"沙拉吧不限量"},
{n:"必胜客",z:"东区",loc:"L1-86",c:"西餐",p:57,d:"超级至尊比萨、榴莲比萨",t:["带娃"],no:"有儿童餐，出餐稳定"},
{n:"面包新语",z:"东区",loc:"（铺位待核）",c:"烘焙甜品",p:22,d:"香奶黑方、红豆包",t:["快"],no:"早高峰面包出炉最全"},
{n:"DQ 冰淇淋",z:"东区",loc:"（铺位待核）",c:"烘焙甜品",p:19,d:"奥利奥暴风雪",t:["快"],no:"饭后甜点顺手买"},
{n:"满记甜品",z:"东区",loc:"东区（铺位待核）",c:"烘焙甜品",p:null,d:"杨枝甘露、芒果班戟",t:[],no:"港式糖水"},
{n:"Grid Coffee",z:"东区",loc:"（铺位待核）",c:"茶饮咖啡",p:33,d:"咸奶萃、白脱拿铁",t:["咖啡"],no:"豆子偏浅烘，适合外带"},
{n:"茉莉奶白",z:"东区",loc:"L152A（三期 W-B128）",c:"茶饮咖啡",p:null,d:"招牌茉莉奶白、伯爵饼干系列",t:["茶饮"],no:"线条小狗联名已下线，可问是否回归"},
{n:"CHARLIETOWN 红茶公司",z:"东区",loc:"L153N",c:"茶饮咖啡",p:null,d:"缤纷饼干伯爵、锡兰奶茶",t:["茶饮","排队"],no:"无锡首店，取号后再逛"},
{n:"茶百道",z:"东区",loc:"B1 层",c:"茶饮咖啡",p:null,d:"焦糖饼干奶茶、杨枝甘露",t:["茶饮","快"],no:"B1 地铁口顺路"},
{n:"阿嬷手作",z:"东区",loc:"东区（铺位待核）",c:"茶饮咖啡",p:null,d:"手作奶茶、芋泥系列",t:["茶饮","排队"],no:"现煮现摇，等 15 分钟起"},

/* ===== 西区 ===== */
{n:"松蒸 Chill Steam·蒸汽料理",z:"西区",loc:"西区街区 2 楼（星巴克对面扶梯）",c:"粤港",p:200,d:"斑节虾、老虎斑、生蚝、海鲜粥",t:["热门"],no:"最后那锅海鲜粥别跳过，按时价"},
{n:"小大董烤鸭",z:"西区",loc:"L2（江苏首店）",c:"江浙本帮",p:null,d:"酥不腻烤鸭、鸭汤",t:["宴请"],no:"西区人气正餐，饭点取号"},
{n:"三出山火锅",z:"西区",loc:"L4（无锡首店）",c:"火锅",p:null,d:"牛油锅底、鲜切牛肉",t:["热门"],no:"新店排队，建议错峰"},
{n:"东盛炭烤自助料理",z:"西区",loc:"L2（无锡首店）",c:"自助",p:null,d:"炭烤自助、海鲜",t:["自助"],no:"西区人气最高的自助"},
{n:"黑明厦门菜",z:"西区",loc:"3–4 层「城市之眼」跨层",c:"异国",p:null,d:"沙茶面、海蛎煎",t:["湖景"],no:"跨层玻璃幕墙，视野好"},
{n:"阿萨中东料理",z:"西区",loc:"L3（无锡首店）",c:"异国",p:null,d:"烤肉拼盘、鹰嘴豆泥",t:["异国"],no:"装修讲究，适合尝鲜"},
{n:"裕笼新南洋料理",z:"西区",loc:"3–4 层跨层区",c:"异国",p:null,d:"南洋咖喱、海南鸡",t:["异国"],no:"口味偏温和"},
{n:"Nick&Nicky's Family 妮琪泰式家庭料理",z:"西区",loc:"L3（江苏首店）",c:"异国",p:null,d:"冬阴功、泰式炒河粉",t:["异国","带娃"],no:"家庭客友好"},
{n:"大白俄",z:"西区",loc:"街区",c:"异国",p:null,d:"红菜汤、俄式烤肉",t:["异国"],no:"西区少见品类，适合换口味"},
{n:"金匠寿司",z:"西区",loc:"街区",c:"日料",p:null,d:"手握寿司、刺身",t:[],no:"街区店，位置好找"},
{n:"欧记大排档",z:"西区",loc:"街区",c:"粤港",p:null,d:"啫啫煲、烧腊",t:["夜宵"],no:"宵夜属性强，营业到较晚"},
{n:"水天堂 Aqua Oasis",z:"西区",loc:"L3（区域首店）",c:"江浙本帮",p:null,d:"湖鲜、江南菜",t:[],no:"本地老牌新店型"},
{n:"O'eat",z:"西区",loc:"街区（无锡首店）",c:"西餐",p:null,d:"轻食、早午餐",t:["轻食"],no:"白天咖啡晚上酒"},
{n:"sova 韩法餐桌",z:"西区",loc:"街区（江苏首店）",c:"韩餐",p:null,d:"韩法融合套餐",t:["约会"],no:"灯光暗，适合约会"},
{n:"FRULI 芙力西餐厅",z:"西区",loc:"街区（无锡首店）",c:"西餐",p:null,d:"牛排、意面",t:[],no:"街区临窗位"},
{n:"下酒",z:"西区",loc:"街区（无锡首店）",c:"西餐",p:null,d:"下酒菜、精酿",t:["夜宵"],no:"小酒馆，晚 8 点后热闹"},
{n:"茶芭蕾",z:"西区",loc:"街区（旗舰店）",c:"茶饮咖啡",p:null,d:"鲜果茶、奶盖",t:["茶饮"],no:"旗舰店座位多"},
{n:"椿芽鲜牛肉杭州拌川",z:"西区",loc:"B1（区域首店）",c:"面饭快餐",p:null,d:"牛肉拌川、片儿川",t:["快"],no:"B1 排队王，出餐快"},
{n:"堡治汉堡",z:"西区",loc:"B1（区域首店）",c:"面饭快餐",p:null,d:"牛肉堡、薯条",t:["快"],no:"现煎肉饼，等 8 分钟"},
{n:"De Coltelli 塔夏冰淇淋",z:"西区",loc:"B1（无锡首店）",c:"烘焙甜品",p:null,d:"意式冰淇淋",t:["甜品"],no:"口味每日轮换"},
{n:"SOPU 颂璞料理面包厨房",z:"西区",loc:"B1（无锡首店）",c:"烘焙甜品",p:null,d:"欧包、可颂",t:["甜品"],no:"下午出炉最全"},
{n:"入口天物",z:"西区",loc:"B1（无锡首店）",c:"烘焙甜品",p:null,d:"烘焙、轻食",t:["甜品"],no:"开业即排队"},
{n:"@AIT COFFEE",z:"西区",loc:"B1（区域首店）",c:"茶饮咖啡",p:null,d:"手冲、拿铁",t:["咖啡"],no:"B1 咖啡角"},
{n:"盒马鲜生",z:"西区",loc:"B1",c:"自助",p:null,d:"现制熟食、海鲜加工",t:["超市"],no:"可代加工海鲜，B1 通道直达地铁"},
{n:"金粒门",z:"西区",loc:"B1",c:"烘焙甜品",p:null,d:"现烤点心、零食",t:["排队"],no:"西区人流最猛的一家"},
{n:"一栗",z:"西区",loc:"B1",c:"烘焙甜品",p:null,d:"栗子、干果",t:["零食"],no:"买伴手礼顺手"}
];

const CATS = ["江浙本帮","日料","韩餐","火锅","烧肉烧烤","川湘","西餐","粤港","异国","面饭快餐","烘焙甜品","茶饮咖啡","自助"];
const state = {q:"", zone:"all", cat:"all"};

/* 分类归并：标签型品类 */
const CATMAP = {"异国":"异国","自助":"自助","烘焙甜品":"烘焙甜品","茶饮咖啡":"茶饮咖啡","面饭快餐":"面饭快餐","烧肉烧烤":"烧肉烧烤"};

function perText(p){ return p? '<b>¥'+p+'</b> 起 / 人均' : '人均未标'; }
function zoneName(z){ return z; }

function render(){
  const q = state.q.trim().toLowerCase();
  let list = DATA.filter(d=>{
    if(state.zone!=="all" && d.z!==state.zone) return false;
    if(state.cat!=="all" && d.c!==state.cat) return false;
    if(!q) return true;
    return (d.n+" "+d.d+" "+d.c+" "+d.loc+" "+(d.no||"")).toLowerCase().includes(q);
  });
  list.sort((a,b)=>{
    if(a.p===null && b.p===null) return 0;
    if(a.p===null) return 1;
    if(b.p===null) return -1;
    return a.p-b.p;
  });
  const g = document.getElementById("grid");
  g.innerHTML = list.map((d,i)=>`
    <article class="card">
      <div class="cname"><span class="rank">${String(i+1).padStart(2,"0")}</span>${d.n}</div>
      <div class="loc"><em>${d.z}</em> · ${d.loc}</div>
      <div class="dish"><span>招牌：</span>${d.d}</div>
      <div class="tags">
        ${d.t.map(t=>`<span class="tag ${t==="湖景"?"lake":(t==="热门"||t==="排队"?"gold":"")}">${t}</span>`).join("")}
        <span class="tag">${d.c}</span>
      </div>
      ${d.no?`<div class="loc" style="font-size:12px;color:#6f6757">${d.no}</div>`:""}
      <div class="per">${perText(d.p)}</div>
    </article>`).join("");
  document.getElementById("empty").style.display = list.length? "none":"block";
  document.getElementById("count").textContent = "共 "+list.length+" 家";
  // zone counts（不受筛选影响，始终显示总盘）
  const cw = DATA.filter(d=>d.z==="西区").length, ce = DATA.filter(d=>d.z==="东区").length, cl = DATA.filter(d=>d.z==="沿湖").length;
  document.getElementById("c-west").textContent = cw+" 家";
  document.getElementById("c-east").textContent = ce+" 家";
  document.getElementById("c-lake").textContent = cl+" 家";
  document.getElementById("topN").textContent = DATA.length;
  document.getElementById("topL").textContent = DATA.filter(d=>d.t.includes("湖景")).length;
  document.getElementById("topC").textContent = DATA.filter(d=>d.p && d.p<=60).length;
  document.getElementById("z-lake").classList.toggle("on", state.zone==="沿湖");
  document.getElementById("z-east").classList.toggle("on", state.zone==="东区");
  document.getElementById("z-west").classList.toggle("on", state.zone==="西区");
}

/* 品类 chips */
const catbar = document.getElementById("catbar");
const allBtn = document.createElement("button");
allBtn.className="chip on"; allBtn.textContent="全部"; allBtn.dataset.cat="all";
catbar.appendChild(allBtn);
CATS.forEach(c=>{
  const b=document.createElement("button");
  b.className="chip"; b.textContent=c; b.dataset.cat=c;
  catbar.appendChild(b);
});
catbar.addEventListener("click",e=>{
  const b=e.target.closest("button"); if(!b) return;
  state.cat=b.dataset.cat;
  [...catbar.querySelectorAll("button")].forEach(x=>x.classList.toggle("on",x===b));
  render();
});

/* 区域 chips + 地图点击 */
function setZone(z){
  state.zone = z;
  [...document.querySelectorAll("#zonebar button")].forEach(x=>x.classList.toggle("on", x.dataset.zone===z));
  render();
}
document.getElementById("zonebar").addEventListener("click",e=>{
  const b=e.target.closest("button"); if(b) setZone(b.dataset.zone);
});
[["z-west","西区"],["z-east","东区"],["z-lake","沿湖"]].forEach(([id,z])=>{
  document.getElementById(id).addEventListener("click",()=>{
    setZone(state.zone===z?"all":z);
  });
});

document.getElementById("q").addEventListener("input",e=>{
  state.q=e.target.value; render();
});

render();
</script>
</body>
</html>
