## 📝 Selected Publications 
---
<div class="publication-overview" aria-label="Publication statistics">

<style>
.publication-overview { margin: 1.15rem 0 1.75rem; }
.publication-stats, .publication-tags { display: flex; flex-wrap: wrap; gap: .3rem; align-items: stretch; }
.publication-stat { display: inline-flex; align-items: baseline; gap: .3rem; min-width: 0; padding: .45rem .5rem; background: #fff; border: 1px solid #dbe3ec; border-radius: 6px; box-shadow: 0 3px 10px rgba(23,43,77,.04); }
.publication-stat-value { color: #172b4d; font-size: 1.05rem; font-weight: 700; line-height: 1; }
.publication-stat-label { color: #64748b; font-size: .68rem; font-weight: 600; letter-spacing: .035em; }
.publication-stat--primary { width: 6.8rem; min-width: 6.8rem; box-sizing: border-box; }
.publication-stat:before { background: #1f4f7a !important; }
.publication-stat-value { color: #1f4f7a !important; }
.publication-stat-separator { align-self: stretch; width: 1px; min-height: 1.6rem; margin: .2rem .2rem; background: #d4dde7; }
.publication-tag { position: relative; overflow: hidden; display: inline-flex; align-items: center; justify-content: flex-start; gap: .3rem; width: 5.25rem; min-width: 5.25rem; box-sizing: border-box; padding: .45rem .5rem; color: #64748b; background: #fff; border: 1px solid #dbe3ec; border-radius: 6px; box-shadow: 0 3px 10px rgba(23,43,77,.04); font-size: .68rem; font-weight: 650; letter-spacing: .035em; line-height: 1; }
.publication-tag:before { content: ""; position: absolute; top: 0; right: 0; left: 0; height: 2px; background: var(--tag-color); }
.publication-tag strong { color: var(--tag-color); font-size: 1.05rem; font-weight: 750; }
.publication-tag--icml { --tag-color: #198f83; }
.publication-tag--iclr { --tag-color: #6657e8; }
.publication-tag--jmlr { --tag-color: #7863b0; }
.publication-tag--neurips { --tag-color: #ef634d; }
@media (max-width: 767px) { .publication-stat, .publication-tag { flex: 1 1 6.5rem; } .publication-stat-separator { display: none; } }
@media (min-width: 768px) {
  .paper-box { align-items: center; }
  .paper-box .paper-box-image { align-self: center; display: flex; align-items: center; margin-top: auto; margin-bottom: auto; }
  .paper-box .paper-box-image > div { position: relative; display: flex; align-items: center; justify-content: center; width: fit-content; max-width: 100%; }
  .paper-box .paper-box-image img { align-self: center; }
}
</style>

<div class="publication-stats" aria-label="Publication statistics and venues">

<div class="publication-stat publication-stat--primary">
<span class="publication-stat-value">12</span>
<span class="publication-stat-label">Total</span>
</div>

<div class="publication-stat publication-stat--primary">
<span class="publication-stat-value">12</span>
<span class="publication-stat-label">CCF-A</span>
</div>

<div class="publication-stat publication-stat--primary">
<span class="publication-stat-value">6</span>
<span class="publication-stat-label">First Author</span>
</div>

<span class="publication-stat-separator" aria-hidden="true"></span>

<div class="publication-stat publication-stat--recognition">
<span class="publication-stat-value">1</span>
<span class="publication-stat-label">Oral</span>
</div>

<div class="publication-stat publication-stat--recognition">
<span class="publication-stat-value">1</span>
<span class="publication-stat-label">Spotlight</span>
</div>

<span class="publication-stat-separator" aria-hidden="true"></span>

<span class="publication-tag publication-tag--icml"><strong>3</strong><span>ICML</span></span>
<span class="publication-tag publication-tag--iclr"><strong>4</strong><span>ICLR</span></span>
<span class="publication-tag publication-tag--neurips"><strong>4</strong><span>NeurIPS</span></span>
<span class="publication-tag publication-tag--jmlr"><strong>1</strong><span>JMLR</span></span>

</div>

</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">ICLR 2027</span><img src='https://wzever.github.io/_pages/images/ml4milp_bench.png' alt="ML4MILP-Bench framework with learner, enforcer, and refiner stages" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**Unify ML4MILP: Disentangle, Recombine, and Reevaluate to Benchmark Neural Primal Heuristics with Solver-Backed Search**](https://openreview.net/forum?id=sksqZDvupj) [[PDF](https://openreview.net/pdf?id=sksqZDvupj)]

**Wenzheng Pan**, Qing Zeng, [Xintong Jiang](https://jxint001.github.io/), [Jiaxi Liu](https://ecthelionliu.github.io), [Jiale Ma](https://heatingma.github.io/), [Yang Li](https://yangco-le.github.io), Mingquan Feng

We introduce **ML4MILP-Bench**, a modular benchmark for neural primal heuristics in mixed-integer linear programming. By recombining 8 learners, 6 enforcers, and 3 refiners under fixed computational budgets, we isolate how neural predictions, solver-backed completion, and refinement each contribute to solution quality.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">ICLR 2027</span><img src='https://wzever.github.io/_pages/images/prefixco.png' alt="PrefixCO architecture for prefix encoding, autoregressive decoding, and pointer-based node selection" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**Scaling Autoregressive Models for Routing-Style Neural Combinatorial Optimization**](https://openreview.net/forum?id=9mWB7cxhKy) [[PDF](https://openreview.net/pdf?id=9mWB7cxhKy)]

Lvda Chen, [Yang Li](https://yangco-le.github.io), Haomin Sun, **Wenzheng Pan**, Tongcheng Zhang, [Junchi Yan](https://thinklab.sjtu.edu.cn)

We propose **PrefixCO**, an autoregressive model that encodes a routing instance once and reuses cached keys and values as it builds a route. This reduces average decoding cost per step from quadratic to linear in the number of nodes. Imitation learning and reward shaping stabilize reinforcement learning on long routes.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">NeurIPS 2026 (Oral)</span><img src='https://wzever.github.io/_pages/images/ueco.png' alt="ueco" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**UECO: A Unified Encoder for Neural Combinatorial Optimization with Iterative Edge-Node Reasoning**](https://openreview.net/forum?id=M2lqt23VO7) [[PDF](https://openreview.net/pdf?id=M2lqt23VO7)] [[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/UECO?style=social)](https://github.com/Thinklab-SJTU/UECO)]

**Wenzheng Pan**, [Shuyi Yan](https://www.cozease.cn/), [Nuoyan Chen](https://cny123222.github.io/about/), Yiyang Qu, [Jiale Ma](https://heatingma.github.io/), [Junchi Yan](https://thinklab.sjtu.edu.cn)

We propose **UECO**, a unified encoder for neural combinatorial optimization with structure-aware attention mixtures and iterative edge evolving. By progressively combining local topological messages with global attention, UECO serves as a shared backbone across construction, prediction, and expansion paradigms and improves solution quality and generalization across diverse combinatorial problems.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">NeurIPS 2026</span><img src='https://wzever.github.io/_pages/images/corectifier.png' alt="corectifier" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**CORectifier: Hierarchically Rectifying Policy Rollouts
for Reinforcement Learning in Combinatorial Solvers**](https://openreview.net/forum?id=bpt10w03zk) [[PDF](https://openreview.net/pdf?id=bpt10w03zk)][[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/CORectifier?style=social)](https://github.com/Thinklab-SJTU/CORectifier)]

**Wenzheng Pan**, [Nuoyan Chen](https://cny123222.github.io/about/), [Jiaxi Liu](https://ecthelionliu.github.io), [Jiale Ma](https://heatingma.github.io/), [Junchi Yan](https://thinklab.sjtu.edu.cn)

We introduce **CORectifier**, a hierarchical gated rectification mechanism that replaces selected policy actions with high-quality reference segments during reinforcement learning. The resulting rectified policy rollouts inject optimality signals at batch, instance, and sub-instance levels, improving sample efficiency and solution quality while preserving sequential constraint satisfaction.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">NeurIPS 2026 (Spotlight)</span><img src='https://wzever.github.io/_pages/images/nld4co.png' alt="nld4co" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**NLD4CO: Neural Langevin Dynamics for Combinatorial Optimization**](https://openreview.net/forum?id=mshiN8rReo) [[PDF](https://openreview.net/pdf?id=mshiN8rReo)]

[Jiale Ma](https://heatingma.github.io/), **Wenzheng Pan**, Binghao Cai, Xihe Zhang, [Junchi Yan](https://thinklab.sjtu.edu.cn)

We propose **NLD4CO**, a unified framework that combines Langevin dynamics with data-driven learning for combinatorial optimization. Its explicit-gradient variant provides neural warm starts for energy-based problems, while the implicit-gradient variant uses consistency-model corrections to guide globally coordinated search in general combinatorial problems.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">ICML 2026</span><img src='https://wzever.github.io/_pages/images/M2GenCO_pipeline.png' alt="m2genco" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**Problem Distributions as Tasks: Repurposing Meta Learning for Generative Combinatorial Optimization towards Multi-task Pretraining and Adaptation**](https://openreview.net/forum?id=OfxgzjqzeA) [[PDF](https://openreview.net/pdf?id=OfxgzjqzeA)][[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/M2GenCO?style=social)](https://github.com/Thinklab-SJTU/M2GenCO)]

**Wenzheng Pan**, [Jiale Ma](https://heatingma.github.io/), [Nuoyan Chen](https://cny123222.github.io/about/), [Yang Li](https://yangco-le.github.io), [Junchi Yan](https://thinklab.sjtu.edu.cn)


We introduce **M²GenCO**, a meta-generative framework that treats problem distributions as tasks to enable efficient multi-task pretraining, few-shot adaptation, and robust generalization across graph-based combinatorial optimization problems. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">ICML 2026</span><img src='https://wzever.github.io/_pages/images/ml4lp.png' alt="ml4lp" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**Design Linear Constrained Neural Layers with Implicit Convex Optimization**](https://openreview.net/forum?id=LHCQSx0cQV) [[PDF](https://openreview.net/pdf?id=LHCQSx0cQV)]

[Junchi Yan](https://thinklab.sjtu.edu.cn), [Jiaxi Liu](https://ecthelionliu.github.io), [Yihui Tu](https://openreview.net/profile?id=~Yihui_Tu1), Fangyuan Zhou, **Wenzheng Pan**, Zhongteng Gui, [Liangliang Shi](https://www.simis.cn/zh/liangliang-shi/)

We propose **LinConLayer**, a plug-in differentiable neural layer that enforces general linear constraints via implicit convex optimization, yielding efficient BLCLayer and GLCLayer variants for constrained prediction in tasks such as graph matching, portfolio allocation, and linear programming.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">NeurIPS 2025</span><img src='https://wzever.github.io/_pages/images/ml4co_bench_101.png' alt="ml4co_bench_101" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**ML4CO-Bench-101: Benchmark Machine Learning
for Classic Combinatorial Problems on Graphs**](https://openreview.net/forum?id=ye4ntB1Kzi) [[PDF](https://openreview.net/pdf?id=ye4ntB1Kzi)][[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/ML4CO-Bench-101?style=social)](https://github.com/Thinklab-SJTU/ML4CO-Bench-101)]

[Jiale Ma](https://heatingma.github.io/), **Wenzheng Pan**, [Yang Li](https://yangco-le.github.io), [Junchi Yan](https://thinklab.sjtu.edu.cn)


We establishe **ML4CO-Bench-101**, a standardized benchmark and modular evaluation framework that systematically categorizes, reproduces, and compares neural solvers across seven mainstream graph-based combinatorial optimization problems.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">ICML 2025</span><img src='https://wzever.github.io/_pages/images/coexpander.png' alt="coexpander" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**COExpander: Adaptive Solution Expansion for Combinatorial Optimization**](https://openreview.net/forum?id=KMaBXMWsBM) [[PDF](https://openreview.net/pdf?id=KMaBXMWsBM)][[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/COExpander?style=social)](https://github.com/Thinklab-SJTU/COExpander)]

[Jiale Ma](https://heatingma.github.io/)\*, **Wenzheng Pan**\*, [Yang Li](https://yangco-le.github.io), [Junchi Yan](https://thinklab.sjtu.edu.cn)


We introduce **COExpander**, an adaptive expansion paradigm that bridges global prediction and local construction by progressively determining decision variables with dynamically controlled step sizes for scalable combinatorial optimization.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><span class="badge">ICLR 2025</span><img src='https://wzever.github.io/_pages/images/unico.png' alt="unico" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**UniCO: On Unified Combinatorial Optimization via Problem Reduction to Matrix-Encoded General TSP**](https://openreview.net/forum?id=yEwakMNIex) [[PDF](https://openreview.net/pdf?id=yEwakMNIex)] [[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/UniCO?style=social)](https://github.com/Thinklab-SJTU/UniCO)]

**Wenzheng Pan**\*, [Hao Xiong](https://shawxh.github.io)\*, [Jiale Ma](https://heatingma.github.io/), [Wentao Zhao](https://scholar.google.com/citations?user=ua8bB9IAAAAJ&hl=zh-CN), [Yang Li](https://yangco-le.github.io), [Junchi Yan](https://thinklab.sjtu.edu.cn)

We propose **UniCO**, a unified neural combinatorial optimization framework that reduces diverse COPs into matrix-encoded general TSP and solves them with tailored matrix-based RL and diffusion solvers: 1) MatPOENet, an RL-based sequential model with pseudo one-hot embedding (POE) scheme and 2) MatDIFFNet, a Diffusion-based generative model with the mix-noised reference mapping scheme.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">ICLR 2025</span><img src='https://wzever.github.io/_pages/images/UnifyML4TSP.png' alt="ml4tsp-bench" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**Unify ML4TSP: Drawing Methodological Principles for TSP and Beyond from Streamlined Design Space of Learning and Search**](https://openreview.net/forum?id=grU1VKEOLi) [[PDF](https://openreview.net/pdf?id=grU1VKEOLi)][[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/ML4TSPBench?style=social)](https://github.com/Thinklab-SJTU/ML4TSPBench)]

[Yang Li](https://yangco-le.github.io), [Jiale Ma](https://heatingma.github.io/), **Wenzheng Pan**, [Runzhong Wang](http://runzhong.wang), [Haoyu Geng](https://scholar.google.com/citations?user=_R_RZpAAAAAJ&hl=zh-CN), [Nianzu Yang](https://yangnianzu0515.github.io), [Junchi Yan](https://thinklab.sjtu.edu.cn)

We present **ML4TSPBench**, a modular framework that decomposes learning-based TSP solvers into reusable learning and search components, revealing key design principles for stronger and more principled ML4CO methods.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><span class="badge">JMLR 2024</span><img src='https://wzever.github.io/_pages/images/pygmtools.png' alt="pygmtools" height="300"></div></div>
<div class='paper-box-text' markdown="1">

[**Pygmtools: A Python Graph Matching Toolkit**](https://jmlr.org/papers/v25/23-0572.html) [[PDF](https://jmlr.org/papers/volume25/23-0572/23-0572.pdf)][[Code ![github-stars](https://img.shields.io/github/stars/Thinklab-SJTU/pygmtools?style=social)](https://github.com/Thinklab-SJTU/pygmtools)]

[Runzhong Wang](http://runzhong.wang), [Ziao Guo](https://ziao-guo.github.io), **Wenzheng Pan**, [Jiale Ma](https://heatingma.github.io/), Yikai Zhang, Nan Yang, [Qi Liu](https://scholar.google.com/citations?user=NOesDE8AAAAJ&hl=zh-CN), Longxuan Wei, Hanxue Zhang, [Chang Liu](https://only-changer.github.io), [Zetian Jiang](https://scholar.google.com/citations?user=VzyV9GoAAAAJ&hl=zh-CN), [Xiaokang Yang](https://scholar.google.com/citations?user=yDEavdMAAAAJ&hl=zh-CN), [Junchi Yan](https://thinklab.sjtu.edu.cn)


We release **Pygmtools**, an open-source Python toolkit that unifies classical, multi-graph, and learning-based graph matching solvers across multiple numerical backends for research and practical applications.
</div>
</div>
