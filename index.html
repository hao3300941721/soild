# soild
12.28
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>土壤肥料学题库刷题</title>
<style>
  * { box-sizing: border-box; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif;
    background: linear-gradient(180deg, #f5f7ff 0%, #eef0ff 100%);
    margin: 0; padding: 16px; color: #222;
  }
  .wrap { max-width: 560px; margin: 0 auto; }
  h1 { color: #2563eb; font-size: 21px; margin: 8px 0 14px; display: flex; align-items: center; gap: 8px; }
  h1::before { content: "●"; color: #a855f7; font-size: 16px; }

  .tabs {
    display: flex; gap: 4px; background: #fff; padding: 5px;
    border-radius: 999px; margin-bottom: 14px; box-shadow: 0 2px 8px rgba(0,0,0,0.04);
    overflow-x: auto;
  }
  .tabs button {
    flex: 1; border: 0; background: transparent; padding: 8px 4px;
    border-radius: 999px; font-size: 12px; color: #555; cursor: pointer; white-space: nowrap;
  }
  .tabs button.active {
    background: linear-gradient(90deg, #ec4899, #6366f1); color: #fff; font-weight: 600;
  }

  .stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
  .card {
    background: #fff; border-radius: 14px; padding: 12px 4px; text-align: center;
    box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  }
  .num { font-size: 20px; font-weight: 800; color: #7c3aed; }
  .label { color: #777; font-size: 11px; margin-top: 2px; }

  .actions { display: flex; gap: 10px; margin: 12px 0; }
  .actions button {
    flex: 1; padding: 10px; border-radius: 999px; border: 1px solid #e5e7eb;
    background: #fff; font-size: 13px; cursor: pointer; color: #333;
  }
  .actions button.wrong-btn { border-color: #fbcfe8; color: #be185d; background: #fff5f9; }
  .actions button.reset-btn { border-color: #bfdbfe; color: #1d4ed8; background: #eff6ff; }

  .progress { height: 8px; background: #e5e7eb; border-radius: 99px; overflow: hidden; margin-bottom: 14px; }
  .progress div { height: 100%; width: 0; background: linear-gradient(90deg, #ec4899, #3b82f6); transition: .3s; }

  .question {
    background: #fff; border-radius: 16px; padding: 16px;
    box-shadow: 0 2px 12px rgba(0,0,0,0.05);
  }
  .tags span {
    display: inline-block; background: #e0f2fe; color: #0369a1;
    padding: 3px 9px; border-radius: 99px; font-size: 11px; margin-right: 5px; margin-bottom: 5px;
  }
  .stem { font-size: 15px; line-height: 1.65; margin: 10px 0 14px; font-weight: 500; }
  .opt {
    display: block; width: 100%; text-align: left; padding: 11px 13px;
    margin: 8px 0; border-radius: 12px; border: 1px solid #e5e7eb;
    background: #fafafa; font-size: 14px; cursor: pointer; transition: .15s; line-height: 1.5;
  }
  .opt.selected { background: #ede9fe; border-color: #8b5cf6; color: #5b21b6; }
  .opt.correct { background: #dcfce7; border-color: #22c55e; color: #166534; font-weight: 600; }
  .opt.wrong { background: #fee2e2; border-color: #ef4444; color: #991b1b; }
  .opt:disabled { cursor: default; }
  .hint { font-size: 13px; color: #666; margin-top: 8px; min-height: 18px; }

  .submit-btn {
    display: none; width: 100%; margin-top: 10px; padding: 12px;
    border-radius: 12px; border: 0; background: linear-gradient(90deg,#ec4899,#6366f1);
    color: #fff; font-size: 15px; font-weight: 600; cursor: pointer;
  }
  .submit-btn.show { display: block; }

  .nav { display: flex; gap: 10px; margin-top: 14px; }
  .nav button {
    flex: 1; padding: 11px; border-radius: 12px; border: 1px solid #e5e7eb;
    background: #fff; font-size: 14px; color: #333; cursor: pointer;
  }
  .nav button:disabled { opacity: 0.4; cursor: not-allowed; }
</style>
</head>
<body>
<div class="wrap">
  <h1>土壤肥料学刷题</h1>

  <div class="tabs" id="tabs">
    <button class="active" data-mode="all">全部</button>
    <button data-mode="single">单选</button>
    <button data-mode="multi">多选</button>
    <button data-mode="match">配伍</button>
    <button data-mode="wrong">错题</button>
    <button data-mode="random">随机</button>
  </div>

  <div class="stats">
    <div class="card"><div class="num" id="total">0</div><div class="label">总题数</div></div>
    <div class="card"><div class="num" id="done">0</div><div class="label">已作答</div></div>
    <div class="card"><div class="num" id="right">0</div><div class="label">答对</div></div>
    <div class="card"><div class="num" id="wrong">0</div><div class="label">错题</div></div>
  </div>

  <div class="actions">
    <button class="wrong-btn" onclick="setMode('wrong')">📕 只做错题</button>
    <button class="reset-btn" onclick="resetAll()">↻ 清零重做</button>
  </div>

  <div class="progress"><div id="bar"></div></div>

  <div class="question">
    <div class="tags">
      <span id="unit">单选题</span>
      <span id="index">第 1 / 1 题</span>
    </div>
    <div class="stem" id="stem"></div>
    <div id="options"></div>
    <div class="hint" id="hint"></div>
    <button class="submit-btn" id="submitBtn" onclick="submitMulti()">提交答案</button>

    <div class="nav">
      <button id="prevBtn" onclick="prevQ()">⬅️ 上一题</button>
      <button id="nextBtn" onclick="nextQ()">下一题 ➡️</button>
    </div>
  </div>
</div>

<script>
// ==================== 题库数据 ====================
const questions = [
  // ---------- 一、单选题 120题 ----------
  { type:"single", unit:"单选", stem:"1. 土壤的定义是陆地表面由矿物质、有机质、水、空气和（）组成，具有肥力，能够生长植物的未固结层。", options:["岩石","生物","母质","肥料"], answer:[1] },
  { type:"single", unit:"单选", stem:"2. 狭义土壤肥力主要是指土壤供给植物（）的能力。", options:["水分","空气","养分","热量"], answer:[2] },
  { type:"single", unit:"单选", stem:"3. 暂时不能被植物利用，在一定条件下可以转化为有效肥力的是（）", options:["有效肥力","潜在肥力","土壤生产力","自然肥力"], answer:[1] },
  { type:"single", unit:"单选", stem:"4. 下列不属于岩浆岩形成过程的是（）", options:["岩浆冷却","岩浆喷出地表","岩浆侵入地壳","沉积物压实胶结"], answer:[3] },
  { type:"single", unit:"单选", stem:"5. 沉积岩形成不需要经历的过程是（）", options:["风化搬运","沉积","高温变质","压实胶结硬化"], answer:[2] },
  { type:"single", unit:"单选", stem:"6. 变质岩是由岩浆岩或（）经高温高压改造形成。", options:["母质","沉积岩","残积物","风积物"], answer:[1] },
  { type:"single", unit:"单选", stem:"7. 物理风化作用的主要特点是（）", options:["产生新矿物","仅破碎岩石，不改变化学成分","水解溶解为主","生物分泌物参与分解"], answer:[1] },
  { type:"single", unit:"单选", stem:"8. 下列不属于化学风化方式的是（）", options:["溶解","水化","冻融崩解","水解"], answer:[2] },
  { type:"single", unit:"单选", stem:"9. 生物风化的动力来源是（）", options:["温度变化","水、二氧化碳","生物活动、分泌物、有机质分解产物","风力摩擦"], answer:[2] },
  { type:"single", unit:"单选", stem:"10. 残积母质是（）", options:["风力搬运沉积","岩石风化后就地残留","洪水搬运堆积","河流沉积"], answer:[1] },
  { type:"single", unit:"单选", stem:"11. 由河流搬运沉积形成的运积母质为（）", options:["坡积母质","洪积母质","冲积母质","风积母质"], answer:[2] },
  { type:"single", unit:"单选", stem:"12. 土粒分级的根本原因是（）", options:["土粒颜色不同","不同粒径土粒肥力、生产性能差异大","土粒来源不同","矿物成分完全不一样"], answer:[1] },
  { type:"single", unit:"单选", stem:"13. 土粒中比表面积最大，保水保肥能力最强，可塑性强的是（）", options:["石砾","砂粒","粉粒","粘粒"], answer:[3] },
  { type:"single", unit:"单选", stem:"14. 常以单粒形式存在，通透性好保肥差的粒级是（）", options:["石砾","砂粒","粉粒","粘粒"], answer:[1] },
  { type:"single", unit:"单选", stem:"15. 以下不属于国内常用土粒分级标准的是（）", options:["卡庆斯基制","美国农部制","联合国粮食署制","国际制"], answer:[2] },
  { type:"single", unit:"单选", stem:"16. 土壤有机质是指（）", options:["仅指土壤腐殖质","动植物残体不同分解阶段产物与合成产物总称","只有完全分解的黑色物质","仅指未腐烂植物残体"], answer:[1] },
  { type:"single", unit:"单选", stem:"17. 土壤腐殖质属于（）", options:["未分解植物残体","微生物合成的高分子暗色有机化合物","简单有机酸","土壤全部有机质"], answer:[1] },
  { type:"single", unit:"单选", stem:"18. 腐殖质组分中既溶于酸又溶于碱的是（）", options:["胡敏素","胡敏酸","富里酸","木质素"], answer:[2] },
  { type:"single", unit:"单选", stem:"19. 胡敏酸的溶解特点（）", options:["酸碱都溶","溶于碱，不溶于酸","酸碱水都不溶","只溶于纯水"], answer:[1] },
  { type:"single", unit:"单选", stem:"20. 胡敏素的溶解性质（）", options:["碱溶酸不溶","酸碱水均不溶","酸碱均可溶","只溶于热水"], answer:[1] },
  { type:"single", unit:"单选", stem:"21. 有机质矿化作用最终产物主要是（）", options:["腐殖质","CO₂、H₂O等简单无机物，释放能量","胡敏酸","富里酸"], answer:[1] },
  { type:"single", unit:"单选", stem:"22. 腐殖化作用是指（）", options:["有机质分解为无机物","有机质重新合成腐殖质","岩石矿物分解","胶体发生凝聚"], answer:[1] },
  { type:"single", unit:"单选", stem:"23. 分子量小，颜色呈淡黄色的腐殖质组分是（）", options:["胡敏素","胡敏酸","富里酸","以上都不是"], answer:[2] },
  { type:"single", unit:"单选", stem:"24. 一般农田土壤pH条件下，腐殖质胶体主要带（）", options:["正电荷","负电荷","不带电","时而正时而负"], answer:[1] },
  { type:"single", unit:"单选", stem:"25. 腐殖质胶体的吸水能力（）黏粒胶体。", options:["远高于","远低于","基本等于","无法比较"], answer:[0] },
  { type:"single", unit:"单选", stem:"26. 不属于土壤有机质肥力作用的是（）", options:["供给植物养分","促进团粒结构形成","完全消除土壤盐碱化","提高土壤保肥缓冲性能"], answer:[2] },
  { type:"single", unit:"单选", stem:"27. 土壤质量含水量计算公式，分母是（）", options:["水的质量","干土质量","土体总容积","孔隙容积"], answer:[1] },
  { type:"single", unit:"单选", stem:"28. 土壤容积含水量指（）", options:["水质量/干土质量","水分容积/土壤总容积","实际含水量/田间持水量","土层水层厚度"], answer:[1] },
  { type:"single", unit:"单选", stem:"29. 土壤相对含水量，分母是（），常用于灌溉参考。", options:["萎蔫系数","田间持水量","饱和含水量","最大吸湿水"], answer:[1] },
  { type:"single", unit:"单选", stem:"30. 植物发生永久萎蔫时的土壤含水量称为（）", options:["田间持水量","凋萎系数","最大分子持水量","饱和含水量"], answer:[1] },
  { type:"single", unit:"单选", stem:"31. 田间持水量代表（）", options:["地下水上升最大含水量","不受地下水影响，悬着毛管水最大含水量","重力水充满全部孔隙","土壤只保留吸湿水"], answer:[1] },
  { type:"single", unit:"单选", stem:"32. 土壤吸湿水是土粒吸附（）形成。", options:["液态自由水","气态水","重力水","毛管水"], answer:[1] },
  { type:"single", unit:"单选", stem:"33. 受毛管孔隙毛管力保持的水分是（）", options:["吸湿水","膜状水","毛管水","重力水"], answer:[2] },
  { type:"single", unit:"单选", stem:"34. 超过田间持水量，重力作用向下移动的水叫（）", options:["毛管水","重力水","膜状水","吸湿水"], answer:[1] },
  { type:"single", unit:"单选", stem:"35. 砂质土壤主要特点（）", options:["保水能力强，排水差","保水弱，排水通气好","黏重，可塑性大","有效水范围最大"], answer:[1] },
  { type:"single", unit:"单选", stem:"36. 黏质土壤水分特点（）", options:["通气孔隙多，透水快","毛管孔隙多，保水强，排水慢","土粒粗，大孔隙多","有效水极少"], answer:[1] },
  { type:"single", unit:"单选", stem:"37. 壤质土壤的水分性质（）", options:["保水通气协调，农业生产性质最优","完全不能保水","排水极差易积水","只有无效水"], answer:[0] },
  { type:"single", unit:"单选", stem:"38. 土壤空气中CO₂浓度与大气相比（）", options:["更低","高10‑100倍","完全相等","几乎没有CO₂"], answer:[1] },
  { type:"single", unit:"单选", stem:"39. 土壤空气氧气含量和大气相比（）", options:["高于大气","低于大气","完全一致","土壤没有氧气"], answer:[1] },
  { type:"single", unit:"单选", stem:"40. 土壤空气更新的主要机制是（）", options:["只有降水带入气体","气体扩散、整体交换","微生物直接制造空气","根系生产氧气"], answer:[1] },
  { type:"single", unit:"单选", stem:"41. 不属于土壤通气性评价指标的是（）", options:["土壤氧扩散率","土壤呼吸系数","土壤氧化还原电位","腐殖化系数"], answer:[3] },
  { type:"single", unit:"单选", stem:"42. 旱地耕层理想通气孔隙度范围（）", options:["<5%","10%‑20%","30‑40%",">50%"], answer:[1] },
  { type:"single", unit:"单选", stem:"43. 旱地土壤耕层理想孔隙度（）", options:["20‑30%","50‑56%","70‑80%",">90%"], answer:[1] },
  { type:"single", unit:"单选", stem:"44. 旱地理想土壤孔隙垂直分布模式（）", options:["上实下虚","上虚下实","上下全部大孔隙","上下全是小孔隙"], answer:[1] },
  { type:"single", unit:"单选", stem:"45. 调节土壤温度的措施不包括（）", options:["合理耕作施有机肥","以水调温","覆盖遮荫","大量施用浓硫酸"], answer:[3] },
  { type:"single", unit:"单选", stem:"46. 土壤氧化还原状况最主要影响因素（）", options:["土壤通气性","土壤颜色","土壤母质来源","岩石类型"], answer:[0] },
  { type:"single", unit:"单选", stem:"47. 不属于土壤氧化还原影响因素（）", options:["易分解有机质","根系代谢","土壤pH","种子品种"], answer:[3] },
  { type:"single", unit:"单选", stem:"48. 土壤胶体粒径范围，胶体颗粒至少一维在（）nm以内。", options:["1‑100","500‑1000","1000‑2000",">2000"], answer:[0] },
  { type:"single", unit:"单选", stem:"49. 土壤胶体凝聚，下面离子凝聚能力最强的是（）", options:["Na⁺一价","Ca²⁺二价","Al³⁺三价","Li⁺"], answer:[2] },
  { type:"single", unit:"单选", stem:"50. 土壤胶体呈溶胶状态会带来（）", options:["形成水稳团粒结构","土壤粘结性、可塑性上升，耕性变差","土壤孔隙增多","保肥能力下降为零"], answer:[1] },
  { type:"single", unit:"单选", stem:"51. 土壤缓冲作用，最主要来源（）", options:["土壤胶粒交换性阳离子","土壤砂粒","石砾","土壤空气"], answer:[0] },
  { type:"single", unit:"单选", stem:"52. 酸性土壤中，对酸碱起缓冲作用的离子是（）", options:["铝离子","钾离子","钠离子","铵根离子"], answer:[0] },
  { type:"single", unit:"单选", stem:"53. 植物被动吸收养分特点（）", options:["消耗能量，逆浓度梯度","不需要能量，顺电化学势梯度，无选择性","只能吸收有机大分子","只吸收金属离子"], answer:[1] },
  { type:"single", unit:"单选", stem:"54. 植物主动吸收养分特点（）", options:["顺浓度梯度，不耗能","逆电化学势梯度，消耗能量，有选择性","只吸收水分","不需要细胞膜参与"], answer:[1] },
  { type:"single", unit:"单选", stem:"55. 以下不属于植物17种必需营养元素的是（）", options:["C","O","Au金","Mo钼"], answer:[2] },
  { type:"single", unit:"单选", stem:"56. 属于维持细胞功能，主要以离子态存在的一组元素（）", options:["K、Ca、Mg、Mn、Cl","C、H、O","Fe、Cu、Zn","P、B"], answer:[0] },
  { type:"single", unit:"单选", stem:"57. 基肥施用时期（）", options:["播种前结合耕作施入","播种同时施种子旁边","作物生长期间追肥","收获之后"], answer:[0] },
  { type:"single", unit:"单选", stem:"58. 种肥的作用是（）", options:["长期改良土壤","供给种子萌发及苗期营养","作物旺盛生长中后期供肥","只用于叶面喷施"], answer:[1] },
  { type:"single", unit:"单选", stem:"59. 追肥施用时期（）", options:["播种前整地","播种时","作物生长发育期间","堆肥腐熟阶段"], answer:[2] },
  { type:"single", unit:"单选", stem:"60. 根外追肥是指（）", options:["沟施覆土","叶面喷施","随水滴灌","穴施"], answer:[1] },
  { type:"single", unit:"单选", stem:"61. 将肥料施入播种坑再播种覆土称为（）", options:["撒施","穴施","拌种","浸种"], answer:[1] },
  { type:"single", unit:"单选", stem:"62. 移栽时把植物根部蘸肥泥浆的施肥方式（）", options:["蘸秧根","拌种","浸种","盖种"], answer:[0] },
  { type:"single", unit:"单选", stem:"63. 土壤总氮中占比90%以上形态是（）", options:["无机态氮","有机态氮","铵态氮","硝态氮"], answer:[1] },
  { type:"single", unit:"单选", stem:"64. 有机氮转化为无机氮过程叫（）", options:["生物固持","矿化作用","氨挥发","反硝化"], answer:[1] },
  { type:"single", unit:"单选", stem:"65. 无机氮转化合成有机氮的过程（）", options:["矿化","生物固持（固定作用）","硝化","氨挥发"], answer:[1] },
  { type:"single", unit:"单选", stem:"66. 铵态氮转化为硝态氮的过程（）", options:["矿化","硝化作用","反硝化","固定"], answer:[1] },
  { type:"single", unit:"单选", stem:"67. 硝态氮还原成气态氮逸出土壤是（）", options:["硝化","反硝化作用","氨挥发","矿化"], answer:[1] },
  { type:"single", unit:"单选", stem:"68. 植物缺氮症状首先出现在（）", options:["新生幼叶","下部老叶","根尖","生长点"], answer:[1] },
  { type:"single", unit:"单选", stem:"69. 氮肥施用过多不会出现（）", options:["贪青晚熟","容易倒伏","老叶先坏死黄化","病虫害加重"], answer:[2] },
  { type:"single", unit:"单选", stem:"70. 铵态氮肥，下列描述正确（）", options:["全部不挥发损失","碱性条件下易发生氨挥发","只能叶面喷施","全部难溶于水"], answer:[1] },
  { type:"single", unit:"单选", stem:"71. 提高氮肥利用率措施错误的是（）", options:["氮肥表层撒施不覆土","氮肥深施覆土","有机肥配施氮肥","使用缓释氮肥"], answer:[0] },
  { type:"single", unit:"单选", stem:"72. 土壤有机磷占土壤总磷比例大约（）", options:["15%","85%","50%","5%"], answer:[1] },
  { type:"single", unit:"单选", stem:"73. 不属于土壤无机磷固定方式（）", options:["化学固定","吸附固定","生物固定","氨挥发"], answer:[3] },
  { type:"single", unit:"单选", stem:"74. 植物缺磷症状最先发生在（）", options:["老器官老叶","新生幼叶","根尖","茎尖生长点"], answer:[0] },
  { type:"single", unit:"单选", stem:"75. 缺磷严重时，油菜、番茄茎叶常出现（）", options:["白化","紫红色斑点条纹","叶缘焦枯","腐烂"], answer:[1] },
  { type:"single", unit:"单选", stem:"76. 水溶性磷肥特点（）", options:["只溶于强酸，肥效慢","易溶于水，肥效快","只能被弱酸溶解","完全不能被作物直接吸收"], answer:[1] },
  { type:"single", unit:"单选", stem:"77. 枸溶性磷肥（弱酸性溶解）是（）", options:["过磷酸钙","钙镁磷肥","磷矿粉","骨粉"], answer:[1] },
  { type:"single", unit:"单选", stem:"78. 难溶性磷肥（只溶于强酸）（）", options:["重过磷酸钙","钙镁磷肥","磷矿粉","磷酸二氢钾"], answer:[2] },
  { type:"single", unit:"单选", stem:"79. 植物体内钾元素特点（）", options:["移动性强，再利用率高","完全不能移动","只存在种子中","主要构成细胞壁"], answer:[0] },
  { type:"single", unit:"单选", stem:"80. 土壤供钾水平取决于（）", options:["仅速效钾含量","速效钾含量+缓效钾储量与释放速度","只看缓效钾","只看岩石多少"], answer:[1] },
  { type:"single", unit:"单选", stem:"81. 氯化钾不宜施用作物（忌氯作物）（）", options:["棉花","烟草","麻类","水稻"], answer:[1] },
  { type:"single", unit:"单选", stem:"82. 硫酸钾在长期通气不良还原土壤施用容易产生（）", options:["硫化氢还原危害","氨气大量挥发","磷大量沉淀","镁大量淋失"], answer:[0] },
  { type:"single", unit:"单选", stem:"83. 下面属于中量元素（）", options:["铁","硫","锌","铜"], answer:[1] },
  { type:"single", unit:"单选", stem:"84. 缺硫的黄化症状发生在（）", options:["上部新叶","下部老叶","根部","老茎"], answer:["A"] },
  { type:"single", unit:"单选", stem:"85. 钙元素主要生理功能（）", options:["叶绿素核心组分","细胞壁果胶质组成成分","蛋白质主要元素","脂肪合成核心"], answer:[1] },
  { type:"single", unit:"单选", stem:"86. 番茄缺钙典型病害（）", options:["小叶病","脐腐病","黄叶病","红茎病"], answer:[1] },
  { type:"single", unit:"单选", stem:"87. 苹果缺钙典型病害（）", options:["苦痘病","缩果病","黄化病","晚疫病"], answer:[0] },
  { type:"single", unit:"单选", stem:"88. 镁是植物体内（）的核心组成元素。", options:["叶绿素","细胞壁","核酸","芥子油"], answer:[0] },
  { type:"single", unit:"单选", stem:"89. 植物缺镁典型症状（）", options:["叶脉保持绿色，脉间失绿黄化，从叶缘叶尖开始","新叶全部白化","生长点直接坏死","整株迅速枯萎腐烂"], answer:[0] },
  { type:"single", unit:"单选", stem:"90. 不属于土壤微量元素存在形态（）", options:["水溶态","交换吸附态","有机络合态","团聚体态"], answer:[3] },
  { type:"single", unit:"单选", stem:"91. 微量元素叶面喷施用量相比土壤施用（）", options:["高10‑15倍","为土壤施肥的1/10‑1/15","完全相等","高出100倍"], answer:[1] },
  { type:"single", unit:"单选", stem:"92. 复混肥料标识22‑9‑9，其中9代表（）", options:["N含量","P₂O₅含量","K₂O含量","有机质含量"], answer:[1] },
  { type:"single", unit:"单选", stem:"93. 化成复合肥料是依靠（）生产。", options:["单纯机械混合","化学反应造粒","仅粉碎有机肥","只混合单质氮肥"], answer:[1] },
  { type:"single", unit:"单选", stem:"94. 混合肥料的生产工艺（）", options:["化学合成反应","机械物理混合多种肥料","高温熔融结晶","微生物发酵"], answer:[1] },
  { type:"single", unit:"单选", stem:"95. 肥料混合原则，混合后要求（）", options:["临界相对湿度尽量高，养分不损失","临界湿度越低越好","养分可以挥发损失","只要颜色好看即可"], answer:[0] },
  { type:"single", unit:"单选", stem:"96. 复混肥料发展趋势不包括（）", options:["发展专用肥料","功能复合化","全部做成高浓度，淘汰中低浓度","水肥一体化配套"], answer:[2] },
  { type:"single", unit:"单选", stem:"97. 传统农家有机肥与商品有机肥最大区别（）", options:["商品有机肥工厂化高温堆肥加工；传统农家肥自然堆制","传统有机肥不含氮磷钾","商品有机肥没有有机质","传统有机肥没有微生物"], answer:[0] },
  { type:"single", unit:"单选", stem:"98. 有机肥堆肥腐熟目的错误的（）", options:["杀灭虫卵病原菌杂草种子","转化养分便于植物利用","增大体积方便运输","降解有毒物质"], answer:[2] },
  { type:"single", unit:"单选", stem:"99. 绿肥的作用，描述错误（）", options:["更新土壤有机质","固土保水","只能作为饲料，不能培肥土壤","富集土壤养分"], answer:[2] },
  { type:"single", unit:"单选", stem:"100. 土壤阳离子交换量可以衡量土壤（）能力。", options:["通气透水","保肥供肥","导热","岩石风化速度"], answer:[1] },
  { type:"single", unit:"单选", stem:"101. 当量粒径是指土粒（）", options:["土粒真实球体直径","土粒相当于能通过筛孔的孔径大小","胶体颗粒的真实半径","团聚体直径"], answer:[1] },
  { type:"single", unit:"单选", stem:"102. 土壤酶主要化学本质属于（）", options:["糖类","蛋白质","脂肪","有机酸"], answer:[1] },
  { type:"single", unit:"单选", stem:"103. 腐殖化系数含义（）", options:["每公斤新鲜有机质加入土壤生成腐殖质的数量","有机质矿化释放CO₂多少","岩石风化速率","土壤胶体电荷数量"], answer:[0] },
  { type:"single", unit:"单选", stem:"104. 土壤容重（土壤密度）是（）", options:["原状干土单位容积重量（包含孔隙）","土粒本身密度不含孔隙","水的密度","有机质密度"], answer:[0] },
  { type:"single", unit:"单选", stem:"105. 下面哪一个是团粒结构肥力优势（）", options:["加剧水气矛盾","“小水库”“小肥料库”协调水气养分","土壤板结","土壤可塑性大幅上升"], answer:[1] },
  { type:"single", unit:"单选", stem:"106. 下列结构体类型，农业生产最理想的是（）", options:["块状结构","片状结构","团粒结构","棱柱状结构"], answer:[2] },
  { type:"single", unit:"单选", stem:"107. 土壤可变电荷产生于（）", options:["矿物晶格内部同晶替代（永久电荷）","胶体表面基团随pH解离","土壤砂粒表面","石砾表面"], answer:[1] },
  { type:"single", unit:"单选", stem:"108. 永久电荷产生主要来自（）", options:["胶体表面羟基解离","粘土矿物晶格同晶替代","有机质解离","土壤溶液离子吸附"], answer:[1] },
  { type:"single", unit:"单选", stem:"109. 土壤呼吸系数指一定时间，土壤释放CO₂体积和（）体积比值。", options:["吸收O₂","水分蒸发","N₂释放","氨气挥发"], answer:[0] },
  { type:"single", unit:"单选", stem:"110. 土壤热容量代表（）", options:["单位土壤升降1℃吸收放出热量多少","土壤传导热量快慢","土壤含水量","土壤孔隙多少"], answer:[0] },
  { type:"single", unit:"单选", stem:"111. 土壤生产力由土壤肥力和（）共同决定", options:["外界环境条件","只有岩石类型","只看有机质","只看降水量"], answer:[0] },
  { type:"single", unit:"单选", stem:"112. 肥料定义：凡是能够直接供给植物生长（）物料。", options:["水分","必需营养元素","有机质","微生物"], answer:[1] },
  { type:"single", unit:"单选", stem:"113. 植物营养阶段性，下面说法正确（）", options:["全生育期施肥量完全一样","不同生育阶段养分需求种类数量不同，施肥要匹配生育期","苗期必须大量施钾肥","后期只施氮肥"], answer:[1] },
  { type:"single", unit:"单选", stem:"114. 酰胺态氮肥典型代表（）", options:["氯化铵","硝酸铵","尿素","硫酸铵"], answer:[2] },
  { type:"single", unit:"单选", stem:"115. 硝态氮肥特点（）", options:["极易被土壤胶体吸附固定","不易被胶体吸附，易随水淋失","碱性环境才溶解","只能做基肥不能追肥"], answer:[1] },
  { type:"single", unit:"单选", stem:"116. 土壤中铵离子可以被2:1黏土矿物（）", options:["晶格固定","完全转化为有机质","直接变成磷","永久变为气体"], answer:[0] },
  { type:"single", unit:"单选", stem:"117. 植物吸收氮素形态不包括（）", options:["铵态氮","硝态氮","酰胺态氮","氮气分子（N₂，非固氮植物）"], answer:[3] },
  { type:"single", unit:"单选", stem:"118. 磷肥利用率低的主要原因（）", options:["磷极易挥发损失","土壤发生各种固定作用","磷随水大量淋洗流失","全部被微生物永久封存"], answer:[1] },
  { type:"single", unit:"单选", stem:"119. 下面哪一项不属于钾肥施用考虑因素（）", options:["土壤供钾能力","作物需钾特性","肥料种类","岩石形成年代"], answer:[3] },
  { type:"single", unit:"单选", stem:"120. 全元生物有机肥特点（）", options:["只含氮素，无有机质","含有有机质、多种养分、有益功能微生物","全部是水溶性无机盐","只能叶面喷施"], answer:[1] },

  // ---------- 二、多选题 30题 ----------
  { type:"multi", unit:"多选", stem:"多选1. 岩石的三大类型（）", options:["岩浆岩","沉积岩","变质岩","母质岩"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选2. 风化作用的类型（）", options:["物理风化","化学风化","生物风化","水力风化"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选3. 运积母质包含（）", options:["坡积母质","洪积母质","冲积母质","残积母质"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选4. 土壤基本粒级包含（）", options:["石砾","砂粒","粉粒","粘粒"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选5. 土壤腐殖质三大组分（）", options:["胡敏素","胡敏酸","富里酸","木质素"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选6. 土壤有机质矿化与腐殖化作用区别描述正确（）", options:["矿化：复杂有机质分解为简单无机物释放能量","腐殖化：简单物质重新合成腐殖质","矿化释放养分；腐殖化贮存养分","两者完全独立，不会同时发生"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选7. 土壤有机质对土壤肥力的作用（）", options:["提供植物养分","改善土壤物理性质，促进团粒形成","提高保肥与缓冲性能","促进土壤微生物活动"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选8. 土壤含水量常用表示方法（）", options:["质量含水量","容积含水量","相对含水量","水层厚度mm"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选9. 土壤有效水的上限和下限（）", options:["上限田间持水量","下限凋萎系数","上限饱和含水量","下限最大吸湿水"], answer:[0,1] },
  { type:"multi", unit:"多选", stem:"多选10. 土壤空气组成特点（）", options:["CO₂高于大气","O₂低于大气","相对湿度接近100%高于大气","组成随时空变化"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选11. 土壤通气性调节措施（）", options:["合理耕作松土","排水降渍","增施有机肥促进团粒","长期大水漫灌积水"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选12. 影响土壤氧化还原电位的因素（）", options:["土壤通气性","易分解有机质","土壤pH","根系代谢活动"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选13. 旱地理想耕层土壤孔隙特点（）", options:["总孔隙度50‑56%","通气孔隙>10%，15‑20%最佳","大小孔隙比例约1:2‑4","上虚下实垂直分布"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选14. 土壤胶体主要特性（）", options:["巨大比表面积、表面能","带有电荷（永久、可变电荷）","凝聚与分散作用","不会吸附离子"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选15. 土壤产生酸碱缓冲作用的来源（）", options:["胶体交换性阳离子","溶液弱酸‑弱酸盐体系","土壤两性物质","酸性土壤铝离子缓冲体系"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选16. 植物根系吸收养分的方式（）", options:["被动吸收","主动吸收","胞饮胞吞吸收有机物","直接吸收岩石矿物"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选17. 植物必需营养元素的功能分组正确的有（）", options:["构成结构物质C、H、O、N、S","参与酯化P、B","离子态维持细胞K、Ca、Mg、Mn、Cl","螯合态Fe、Cu、Zn、Mo、Ni"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选18. 施肥三大基础环节（）", options:["基肥","种肥","追肥","叶面肥（根外追肥属于施肥方法）"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选19. 土壤氮素主要转化过程（）", options:["矿化与生物固持","铵固定释放","硝化反硝化","氨挥发、吸附解吸"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选20. 缺氮植物典型症状（）", options:["植株矮小瘦弱","老叶先黄化","分蘖分枝少","果实籽粒小早熟"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选21. 提高氮肥利用率的措施（）", options:["氮肥深施覆土","有机肥配施氮肥","缓释氮肥","水肥一体化"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选22. 土壤磷肥三大类别（按溶解性）（）", options:["水溶性磷肥","枸溶性磷肥","难溶性磷肥","螯合磷肥"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选23. 植物缺磷典型表现（）", options:["生长迟缓矮小","叶暗绿灰绿","严重茎叶出现紫红色","幼嫩新叶最先坏死"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选24. 属于忌氯作物（不能大量施用氯化钾）（）", options:["烟草","马铃薯甘薯","柑橘茶树","棉花"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选25. 镁元素生理功能（）", options:["叶绿素组分","多种酶活化剂","参与核酸合成","合成芥子油"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选26. 合理施用微量元素肥料的途径（）", options:["土壤基施","浸种、拌种种子处理","蘸秧根","叶面喷施"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选27. 复混肥料特点说法正确（）", options:["标识N‑P₂O₅‑K₂O","至少两种养分标明量","分为化成复合肥与混合肥料","全部都靠化学反应合成"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选28. 肥料混合需要遵循原则（）", options:["混合后临界相对湿度尽量高，保持良好物理性状","混合后养分不损失","不能产生有害物质","只要颜色一致就可以混合"], answer:[0,1,2] },
  { type:"multi", unit:"多选", stem:"多选29. 绿肥在农业生产中的作用（）", options:["积累更新土壤有机质","增加土壤氮素，改良土壤理化性质","保持水土防风固沙","农牧结合提供饲草"], answer:[0,1,2,3] },
  { type:"multi", unit:"多选", stem:"多选30. 有机肥腐熟的意义（）", options:["养分转化为有效态","高温杀灭虫卵病原菌杂草种子","缩小体积便于运输施用","消除部分有毒物质"], answer:[0,1,2,3] },

  // ---------- 三、配伍题（转为20道单选） ----------
  { type:"single", unit:"配伍1", stem:"配伍1-1：物理风化对应（）", options:["A.有机质分解合成腐殖质","B.只破碎不改变化学成分","C.水解、水化、溶解产生新物质","D.有机质分解为简单无机物释放能量"], answer:[1] },
  { type:"single", unit:"配伍1", stem:"配伍1-2：化学风化对应（）", options:["A.有机质分解合成腐殖质","B.只破碎不改变化学成分","C.水解、水化、溶解产生新物质","D.有机质分解为简单无机物释放能量"], answer:[2] },
  { type:"single", unit:"配伍1", stem:"配伍1-3：矿化作用对应（）", options:["A.有机质分解合成腐殖质","B.只破碎不改变化学成分","C.水解、水化、溶解产生新物质","D.有机质分解为简单无机物释放能量"], answer:[3] },
  { type:"single", unit:"配伍1", stem:"配伍1-4：腐殖化作用对应（）", options:["A.有机质分解合成腐殖质","B.只破碎不改变化学成分","C.水解、水化、溶解产生新物质","D.有机质分解为简单无机物释放能量"], answer:[0] },
  { type:"single", unit:"配伍2", stem:"配伍2-5：胡敏酸对应（）", options:["A.酸碱水都不溶","B.溶于碱，不溶于酸","C.酸、碱均可溶解","D.强可塑性、保水保肥强"], answer:[1] },
  { type:"single", unit:"配伍2", stem:"配伍2-6：富里酸对应（）", options:["A.酸碱水都不溶","B.溶于碱，不溶于酸","C.酸、碱均可溶解","D.强可塑性、保水保肥强"], answer:[2] },
  { type:"single", unit:"配伍2", stem:"配伍2-7：胡敏素对应（）", options:["A.酸碱水都不溶","B.溶于碱，不溶于酸","C.酸、碱均可溶解","D.强可塑性、保水保肥强"], answer:[0] },
  { type:"single", unit:"配伍2", stem:"配伍2-8：粘粒对应（）", options:["A.酸碱水都不溶","B.溶于碱，不溶于酸","C.酸、碱均可溶解","D.强可塑性、保水保肥强"], answer:[3] },
  { type:"single", unit:"配伍3", stem:"配伍3-9：凋萎系数对应（）", options:["A.不受地下水影响悬着毛管水最大含水量","B.植物永久萎蔫土壤含水量","C.重力作用向下流动水分","D.毛管孔隙受毛管力保持水分"], answer:[1] },
  { type:"single", unit:"配伍3", stem:"配伍3-10：田间持水量对应（）", options:["A.不受地下水影响悬着毛管水最大含水量","B.植物永久萎蔫土壤含水量","C.重力作用向下流动水分","D.毛管孔隙受毛管力保持水分"], answer:[0] },
  { type:"single", unit:"配伍3", stem:"配伍3-11：毛管水对应（）", options:["A.不受地下水影响悬着毛管水最大含水量","B.植物永久萎蔫土壤含水量","C.重力作用向下流动水分","D.毛管孔隙受毛管力保持水分"], answer:[3] },
  { type:"single", unit:"配伍3", stem:"配伍3-12：重力水对应（）", options:["A.不受地下水影响悬着毛管水最大含水量","B.植物永久萎蔫土壤含水量","C.重力作用向下流动水分","D.毛管孔隙受毛管力保持水分"], answer:[2] },
  { type:"single", unit:"配伍4", stem:"配伍4-13：被动吸收对应（）", options:["A.逆电化学势梯度，耗能有选择性","B.顺电化学势梯度，不耗能无选择性","C.播种定植时种子附近施肥","D.播种前整地施入肥料"], answer:[1] },
  { type:"single", unit:"配伍4", stem:"配伍4-14：主动吸收对应（）", options:["A.逆电化学势梯度，耗能有选择性","B.顺电化学势梯度，不耗能无选择性","C.播种定植时种子附近施肥","D.播种前整地施入肥料"], answer:[0] },
  { type:"single", unit:"配伍4", stem:"配伍4-15：基肥对应（）", options:["A.逆电化学势梯度，耗能有选择性","B.顺电化学势梯度，不耗能无选择性","C.播种定植时种子附近施肥","D.播种前整地施入肥料"], answer:[3] },
  { type:"single", unit:"配伍4", stem:"配伍4-16：种肥对应（）", options:["A.逆电化学势梯度，耗能有选择性","B.顺电化学势梯度，不耗能无选择性","C.播种定植时种子附近施肥","D.播种前整地施入肥料"], answer:[2] },
  { type:"single", unit:"配伍5", stem:"配伍5-17：缺氮对应（）", options:["A.幼嫩生长点坏死，番茄脐腐病","B.老叶先黄，植株矮小，分蘖少","C.上部新叶均匀黄化","D.叶脉绿，脉间失绿黄化，老叶开始"], answer:[1] },
  { type:"single", unit:"配伍5", stem:"配伍5-18：缺钙对应（）", options:["A.幼嫩生长点坏死，番茄脐腐病","B.老叶先黄，植株矮小，分蘖少","C.上部新叶均匀黄化","D.叶脉绿，脉间失绿黄化，老叶开始"], answer:[0] },
  { type:"single", unit:"配伍5", stem:"配伍5-19：缺镁对应（）", options:["A.幼嫩生长点坏死，番茄脐腐病","B.老叶先黄，植株矮小，分蘖少","C.上部新叶均匀黄化","D.叶脉绿，脉间失绿黄化，老叶开始"], answer:[3] },
  { type:"single", unit:"配伍5", stem:"配伍5-20：缺硫对应（）", options:["A.幼嫩生长点坏死，番茄脐腐病","B.老叶先黄，植株矮小，分蘖少","C.上部新叶均匀黄化","D.叶脉绿，脉间失绿黄化，老叶开始"], answer:[2] }
];

// 修复第84题答案格式
questions.forEach(q => {
  q.answer = q.answer.map(a => typeof a === 'string' ? a.charCodeAt(0)-65 : a);
});

// ==================== 逻辑 ====================
let list = [...questions];
let idx = 0;
let mode = 'all';
let answered = JSON.parse(localStorage.getItem('soil2_answered') || '{}');
let choices = JSON.parse(localStorage.getItem('soil2_choices') || '{}');
let currentMulti = [];

function setMode(m) {
  mode = m;
  document.querySelectorAll('.tabs button').forEach(b => b.classList.toggle('active', b.dataset.mode === m));
  if (m === 'random') list = [...questions].sort(() => Math.random() - 0.5);
  else if (m === 'wrong') list = questions.filter(q => answered[q.stem] === false);
  else if (m === 'single') list = questions.filter(q => q.type === 'single' && q.unit === '单选');
  else if (m === 'multi') list = questions.filter(q => q.type === 'multi');
  else if (m === 'match') list = questions.filter(q => q.unit.startsWith('配伍'));
  else list = [...questions];
  idx = 0; currentMulti = []; render();
}

function resetAll() {
  if (confirm('确定清零所有答题记录？')) {
    localStorage.removeItem('soil2_answered');
    localStorage.removeItem('soil2_choices');
    answered = {}; choices = {}; currentMulti = [];
    setMode('all');
  }
}

function render() {
  const total = questions.length;
  const vals = Object.values(answered);
  document.getElementById('total').textContent = total;
  document.getElementById('done').textContent = vals.length;
  document.getElementById('right').textContent = vals.filter(v => v).length;
  document.getElementById('wrong').textContent = vals.filter(v => v === false).length;
  document.getElementById('bar').style.width = (vals.length / total * 100) + '%';

  const q = list[idx];
  const stemEl = document.getElementById('stem');
  const optEl = document.getElementById('options');
  const hintEl = document.getElementById('hint');
  const prevBtn = document.getElementById('prevBtn');
  const nextBtn = document.getElementById('nextBtn');
  const submitBtn = document.getElementById('submitBtn');

  prevBtn.disabled = idx === 0;
  nextBtn.disabled = idx >= list.length - 1;
  submitBtn.classList.remove('show');
  currentMulti = [];

  if (!q) {
    stemEl.textContent = mode === 'wrong' ? '错题本是空的 🎉' : '没有题目啦 🎉';
    optEl.innerHTML = ''; hintEl.textContent = '';
    document.getElementById('unit').textContent = '-';
    document.getElementById('index').textContent = '0 / 0';
    return;
  }

  document.getElementById('unit').textContent = q.unit + (q.type === 'multi' ? '（多选）' : '');
  document.getElementById('index').textContent = `第 ${idx + 1} / ${list.length} 题`;
  stemEl.textContent = q.stem;

  optEl.innerHTML = '';
  const prevAns = choices[q.stem];

  q.options.forEach((text, i) => {
    const btn = document.createElement('button');
    btn.className = 'opt';
    btn.textContent = `${String.fromCharCode(65 + i)}. ${text}`;

    if (prevAns !== undefined) {
      btn.disabled = true;
      const prevList = Array.isArray(prevAns) ? prevAns : [prevAns];
      if (q.answer.includes(i)) btn.classList.add('correct');
      if (prevList.includes(i) && !q.answer.includes(i)) btn.classList.add('wrong');
    }

    btn.onclick = () => {
      if (q.type === 'multi') {
        // 多选模式切换选中
        if (currentMulti.includes(i)) {
          currentMulti = currentMulti.filter(x => x !== i);
          btn.classList.remove('selected');
        } else {
          currentMulti.push(i);
          btn.classList.add('selected');
        }
        submitBtn.classList.toggle('show', currentMulti.length > 0);
      } else {
        choose(i);
      }
    };
    optEl.appendChild(btn);
  });

  if (prevAns !== undefined) {
    const correct = answered[q.stem];
    hintEl.textContent = correct ? '✅ 之前答对了' : '❌ 之前答错了，正确答案已标绿';
  } else {
    hintEl.textContent = q.type === 'multi' ? '请选择所有正确选项后点击“提交答案”' : '';
  }
}

function choose(i) {
  const q = list[idx];
  const correct = q.answer.includes(i) && q.answer.length === 1;
  answered[q.stem] = correct;
  choices[q.stem] = i;
  localStorage.setItem('soil2_answered', JSON.stringify(answered));
  localStorage.setItem('soil2_choices', JSON.stringify(choices));

  document.querySelectorAll('.opt').forEach((b, bi) => {
    b.disabled = true;
    if (q.answer.includes(bi)) b.classList.add('correct');
    if (bi === i && !correct) b.classList.add('wrong');
  });

  document.getElementById('hint').textContent = correct ? '✅ 回答正确' : '❌ 回答错误，正确答案已标绿';

  const vals = Object.values(answered);
  document.getElementById('done').textContent = vals.length;
  document.getElementById('right').textContent = vals.filter(v => v).length;
  document.getElementById('wrong').textContent = vals.filter(v => v === false).length;
  document.getElementById('bar').style.width = (vals.length / questions.length * 100) + '%';

  setTimeout(() => { if (idx < list.length - 1) { idx++; render(); } }, 700);
}

function submitMulti() {
  const q = list[idx];
  if (!q || currentMulti.length === 0) return;
  const sorted = [...currentMulti].sort((a,b)=>a-b);
  const correct = sorted.length === q.answer.length && sorted.every((v,i)=>v===q.answer[i]);
  answered[q.stem] = correct;
  choices[q.stem] = sorted;
  localStorage.setItem('soil2_answered', JSON.stringify(answered));
  localStorage.setItem('soil2_choices', JSON.stringify(choices));

  document.querySelectorAll('.opt').forEach((b, bi) => {
    b.disabled = true;
    b.classList.remove('selected');
    if (q.answer.includes(bi)) b.classList.add('correct');
    if (sorted.includes(bi) && !q.answer.includes(bi)) b.classList.add('wrong');
  });
  document.getElementById('submitBtn').classList.remove('show');
  document.getElementById('hint').textContent = correct ? '✅ 多选正确' : '❌ 多选错误，正确答案已标绿';

  const vals = Object.values(answered);
  document.getElementById('done').textContent = vals.length;
  document.getElementById('right').textContent = vals.filter(v => v).length;
  document.getElementById('wrong').textContent = vals.filter(v => v === false).length;
  document.getElementById('bar').style.width = (vals.length / questions.length * 100) + '%';

  setTimeout(() => { if (idx < list.length - 1) { idx++; render(); } }, 900);
}

function prevQ() { if (idx > 0) { idx--; render(); } }
function nextQ() { if (idx < list.length - 1) { idx++; render(); } }

document.querySelectorAll('.tabs button').forEach(b => b.onclick = () => setMode(b.dataset.mode));
render();
</script>
</body>
</html>
