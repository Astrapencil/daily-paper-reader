<div class="dpr-home-notice-card dpr-home-panel">
  <div class="dpr-home-notice-header dpr-home-panel-header">
    <h3 class="dpr-home-notice-title">公告与更新</h3>
    <a class="dpr-home-notice-tutorial" href="#/tutorial/README">使用教程 <span aria-hidden="true">›</span></a>
  </div>
  <div class="dpr-home-notice-entry">
    <time class="dpr-home-notice-date" datetime="2026-12-01">12.01</time>
    <div>
      <strong class="dpr-home-notice-entry-title">精读生成容错升级，拦截「假绿」空壳发布</strong>
      <span class="dpr-home-notice-entry-summary">修复 Summary 模型配置异常导致任务报绿但精读全文 0 篇生成的故障：新增向 Step 4 可用密钥/模型的自动回退，未产出精读正文的论文将真实降级至速读区，并在全批精读生成失败时报错拦截，不再静默发布空壳精读。</span>
    </div>
  </div>
  <div class="dpr-home-notice-entry">
    <time class="dpr-home-notice-date" datetime="2026-11-30">11.30</time>
    <div>
      <strong class="dpr-home-notice-entry-title">论文页 AI 对话优化：思考过程可折叠、回复不再被遮挡</strong>
      <span class="dpr-home-notice-entry-summary">修复思考过程无法折叠的问题，点击按钮或标题栏即可展开/收起，正文开始输出时自动折叠思考块；动态适配底部输入框高度并修复自动跟随滚动，流式回答不再被底部对话框挡住。</span>
    </div>
  </div>
  <div class="dpr-home-notice-entry">
    <time class="dpr-home-notice-date" datetime="2026-11-27">11.27</time>
    <div>
      <strong class="dpr-home-notice-entry-title">侧边栏动效、未读筛选与阅读页/大礼包导读全面升级</strong>
      <span class="dpr-home-notice-entry-summary">修复「全部/未读」切换与远端已读同步；日报与会议支持整行折叠动效及日报标题吸底可见，论文条目新增 Arxiv/会议年份徽标并支持搜索；同步升级大礼包三阶段导读、顶会优先排序及论文页排版与日报看板样式。</span>
    </div>
  </div>
  <div class="dpr-home-site-stats" data-dpr-site-stats hidden aria-live="polite">
    <span>今天有 <strong class="dpr-home-site-stat-value" data-dpr-daily-readers>--</strong> 人在看论文</span>
    <span class="dpr-home-site-stat-separator" aria-hidden="true">·</span>
    <span>昨天有 <strong class="dpr-home-site-stat-value" data-dpr-yesterday-readers>--</strong> 人在看论文</span>
    <span class="dpr-home-site-stat-separator" aria-hidden="true">·</span>
    <span>已有 <strong class="dpr-home-site-stat-value" data-dpr-fork-count>--</strong> 人加入 Daily Paper Reader</span>
    <span class="dpr-home-history">
      <button type="button" class="dpr-home-history-trigger" data-dpr-history-trigger aria-label="查看最近 14 天阅读趋势"><span aria-hidden="true">🔍</span></button>
      <span class="dpr-home-history-popover" data-dpr-history-popover role="tooltip">
        <span class="dpr-home-history-header">近 14 天阅读趋势</span>
        <span class="dpr-home-history-meta">
          <span data-dpr-history-range>--</span>
          <span>峰值 <strong data-dpr-history-peak>--</strong></span>
        </span>
        <span class="dpr-home-history-chart" data-dpr-history-chart></span>
      </span>
    </span>
  </div>
</div>

<div class="dpr-home-dashboard-grid">
<section class="dpr-home-dashboard-card dpr-home-report-card">
  <div class="dpr-home-dashboard-header">
    <div>
      <span class="dpr-home-dashboard-kicker">2026-11-26 ~ 2026-12-05</span>
      <h3 class="dpr-home-dashboard-title">今日汇总</h3>
    </div>
    <strong class="dpr-home-dashboard-count">共 24 篇</strong>
  </div>
  <dl class="dpr-home-dashboard-stats">
    <div class="dpr-home-dashboard-stat"><dt>累计更新</dt><dd>1 次</dd></div>
    <div class="dpr-home-dashboard-stat"><dt>精读</dt><dd>12</dd></div>
    <div class="dpr-home-dashboard-stat"><dt>速读</dt><dd>12</dd></div>
  </dl>
  <p class="dpr-home-dashboard-body">最近更新：2026-12-05 07:20:25 UTC<br>状态：成功</p>
</section>
<section class="dpr-home-dashboard-card dpr-home-brief-card">
  <div class="dpr-home-dashboard-header">
    <div>
      <span class="dpr-home-dashboard-kicker">合并后生成</span>
      <h3 class="dpr-home-dashboard-title">今日简报</h3>
    </div>
    <strong class="dpr-home-dashboard-count">AI</strong>
  </div>
  <div class="dpr-home-dashboard-body">
<p>2026-11-26 至 12-05 共筛读 24 篇文献，其中精读 12 篇、速读 12 篇，重点集中在“从组织形态反推分子信息”与“空间组织建模”两条线上。</p>
<p>最值得看的是两篇 9.0 分工作：《Reconstructing Gene Expression Fields from Histology》用组织学图像重建基因表达场，《Sudoku》则通过生成学习理解组织的空间组织方式，两者共同指向“形态—分子—空间”一体化的建模思路。</p>
<p>普通读者可先读这两篇精读把握主线，再顺着速读里的分期对比预训练（H&amp;E 对齐 IHC、转录组与蛋白组）理解多模态对齐如何落地。</p>
  </div>
</section>
<section class="dpr-home-dashboard-card dpr-home-deep-card">
  <div class="dpr-home-dashboard-header">
    <div>
      <span class="dpr-home-dashboard-kicker">今日累计</span>
      <h3 class="dpr-home-dashboard-title">精读推荐</h3>
    </div>
    <strong class="dpr-home-dashboard-count">12 篇</strong>
  </div>
  <div class="dpr-home-dashboard-body">
<ul class="dpr-home-dashboard-paper-list"><li><span class="dpr-home-dashboard-paper-title" title="Reconstructing Gene Expression Fields from Histology">Reconstructing Gene Expression Fields from Histology</span></li><li><span class="dpr-home-dashboard-paper-title" title="Sudoku: Understanding Spatial Organization of Tissue by Learning to Generate">Sudoku: Understanding Spatial Organization of Tissue by Learning to Generate</span></li><li><span class="dpr-home-dashboard-paper-title" title="ViBES: Learning Budgeted Multimodal Evidence Selection for Agentic Reasoning">ViBES: Learning Budgeted Multimodal Evidence Selection for Agentic Reasoning</span></li></ul>
  </div>
  <div class="dpr-home-dashboard-tags"><span class="dpr-home-dashboard-tag">genai-agents <strong>8</strong></span><span class="dpr-home-dashboard-tag">patho-omics <strong>4</strong></span></div>
</section>
<section class="dpr-home-dashboard-card dpr-home-skim-card">
  <div class="dpr-home-dashboard-header">
    <div>
      <span class="dpr-home-dashboard-kicker">今日累计</span>
      <h3 class="dpr-home-dashboard-title">速读推荐</h3>
    </div>
    <strong class="dpr-home-dashboard-count">12 篇</strong>
  </div>
  <div class="dpr-home-dashboard-body">
<ul class="dpr-home-dashboard-paper-list"><li><span class="dpr-home-dashboard-paper-title" title="VGR-Searcher: Enhancing Visually Grounded Reasoning for Multimodal Search Agents">VGR-Searcher: Enhancing Visually Grounded Reasoning for Multimodal Search Agents</span></li><li><span class="dpr-home-dashboard-paper-title" title="CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research">CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research</span></li><li><span class="dpr-home-dashboard-paper-title" title="Staged Contrastive Pretraining of Heterogeneous Pathology Cohorts: Aligning H&amp;E with IHC, Transcriptomics, and Proteomics">Staged Contrastive Pretraining of Heterogeneous Pathology Cohorts: Aligning H&amp;E with IHC, Transcriptomics, and Proteomics</span></li></ul>
  </div>
  <div class="dpr-home-dashboard-tags"><span class="dpr-home-dashboard-tag">genai-agents <strong>8</strong></span><span class="dpr-home-dashboard-tag">patho-omics <strong>4</strong></span></div>
</section>
</div>

<div class="dpr-home-promo-card dpr-home-panel">
  <div class="dpr-home-panel-header">
    <h3 class="dpr-home-promo-title">社区与支持</h3>
  </div>
  <p class="dpr-home-promo-copy">欢迎通过 Star、Fork、Issue 或 PR 一起完善 Daily Paper Reader。</p>
  <div class="dpr-home-promo-meta">
    <span>QQ群 <strong>583867967</strong></span>
    <span class="dpr-home-promo-separator" aria-hidden="true">·</span>
    <span>已有 <strong>1,641</strong> 人参与交流</span>
  </div>
</div>
