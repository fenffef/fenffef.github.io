---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


# 😊 About me
I received my Ph.D. degree in Cyber Security from Jinan University, where I was supervised by Prof. [Tianlong Gu](https://scholar.google.com/citations?user=bH5C2hAAAAAJ), affiliated with the Engineering Research Center of Trustworthy Artificial Intelligence (Ministry of Education). I was also fortunate to be advised by AAAI Fellow Prof. [Bo An](https://personal.ntu.edu.sg/boan) at Nanyang Technological University (NTU), Singapore.

I am currently a Postdoctoral Fellow at The Hong Kong Polytechnic University (PolyU), working with Prof. [Yang Liu](https://sites.google.com/site/yangliuveronica) and Prof. [Yang Qiang](https://www.polyu.edu.hk/dsai/people/academic-staff/yang-qiang/?sc_lang=en).

Research interests:
My research centers on advancing **Trustworthy AI**, with a focus on AI safety, value alignment, content moderation, and algorithmic fairness. Rather than treating these as isolated concepts, I actively integrate them into the study of complex architectures, investigating how to build safe and aligned multimodal learning models and recommender systems. Through collaborative research in these intersecting areas, my ultimate goal is to understand and enhance the capabilities of next-generation general AI, ensuring these systems are robust, reliable, and responsibly deployed in real-world applications.

I welcome collaborations with self-motivated students who share interests in trustworthy AI, LLM safety, fairness and debiasing. If you are interested in working with me, feel free to reach out.

<p align="center">

  <img src="images/Research.png" width="95%">

</p>

<p align="center">

  <em>Research Framework: Trustworthy AI for Safe, Fair, and Robust Foundation Models.</em>

</p>
  

# 🔥 News
- 2026.12 One paper accepted by Transactions on Affective Computing (TAFFC'2027).  🎉 Appreciate the efforts of the co-author @Ning Zhang.
- 2026.12 One paper accepted by The Forty-First AAAI Conference on Artificial Intelligence (AAAI'2027).  🎉 Appreciate the efforts of the co-author @[Dayang Liang](https://scholar.google.com/citations?user=22qgorUAAAAJ&hl).
- 2026.07 One paper accepted by Transactions on Dependable and Secure Computing (TDSC'2026).  🎉 Appreciate the efforts of the co-author @Chuqiao Zhou.
- 2026.06 One paper accepted by Pattern Recognition (PR'2026).  🎉 Appreciate the efforts of the co-author @Mingfeng Feng and @Ning Zhang.
- 2026.05 One paper accepted by The International Conference on Machine Learning (ICML'2026).  🎉 Appreciate the efforts of the co-author @Dr. [Shuai Zhao](https://shuaizhao95.github.io/) and @Dr. [Luwei Xiao](https://scholar.google.com/citations?user=UiWugpoAAAAJ&hl).
- 2026.05 One paper accepted by Transactions on Asian and Low-Resource Language Information Processing (TALLIP'2026).  🎉 Appreciate the efforts of the co-author @Yuan Yao.
- 2026.04 One paper accepted by The 64th Annual Meeting of the Association for Computational Linguistics (ACL'2026). 🎉 Appreciate the efforts of the co-author @Dr. [Shuai Zhao](https://shuaizhao95.github.io/).
- 2026.02 One paper accepted by Pattern Recognition (PR'2026).  🎉  Appreciate the efforts of the co-author @Dr. [Luwei Xiao](https://scholar.google.com/citations?user=UiWugpoAAAAJ&hl).


# 📝 Publications
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TAFFC 2027</div><img src='images/meamd.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

Tianlong Gu, Ning Zhang, **Xuan Feng**✉, Liang Chang, Xuemin Wang. MEAMD: A Multi-perspective Vision-Language Framework for Ethically Aligned Meme Detection. Transactions on Affective Computing（TAFFC‘2027）

[[Paper]](https://ieeexplore.ieee.org/document/11841682)

(Corresponding Author)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TDSC 2026</div><img src='images/SADAT.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

Tianlong Gu, Chuqiao Zhou, **Xuan Feng**✉, Xuemin Wang. Bridging the Granularity Gap: Semantic-Aware Adversarial Training for Chinese Language Models. Transactions on Dependable and Secure Computing（TDSC‘2026）

[[Paper]](https://ieeexplore.ieee.org/abstract/document/11626512)

(Corresponding Author)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/Self-Debias.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

**Xuan Feng**, Shuai Zhao, Luwei Xiao, Tianlong Gu✉, Bo An. Self-Debias: Self-correcting for Debiasing Large Language Models. Proceedings of the 43rd International Conference on Machine Learning （ICML‘2026）

[[Paper]](https://arxiv.org/abs/2604.08243v2)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026</div><img src='images/C2PO.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

**Xuan Feng**, Bo An, Tianlong Gu✉, Liang Chang, Fengrui Hao, Peipeng Yu, Shuai Zhao. C2PO: Diagnosing and Disentangling Bias Shortcuts in LLMs. Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics（ACL‘2026）

[[Paper]](https://arxiv.org/abs/2512.23430)[[Code]](https://github.com/fenffef/C2PO/tree/main)


</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">PR 2026</div><img src='images/Value.jpg' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

**Xuan Feng**, Mingfeng Feng, Ning Zhang, Tianlong Gu✉, Liang Chang, Chenzhong Bin. A Hierarchical Evaluation Framework for Security and Trustworthiness in Large Vision-Language Models. Pattern Recognition（PR'2026)

[[Paper]](https://www.sciencedirect.com/science/article/pii/S003132032601126X)[[Code]](https://github.com/fenffef/VALUE-Bench)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2025</div><img src='images/LIMIT.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

**Xuan Feng**, Tianlong Gu, Xiaoli Liu, Liang Chang. Learning from Mistakes: Self-correct Adversarial Training for Chinese Unnatural Text Correction. Proceedings of the 39th AAAI Conference on Artificial Intelligence (AAAI'2025)

[[Paper]](https://arxiv.org/abs/2412.17279)[[Code]](https://github.com/fenffef/LIMIT)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">PR 2025</div><img src='images/AMGSN.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

Tianlong Gu, Hao Li, **Xuan Feng**✉, Yiqin Luo. AMGSN: Adaptive Mask-Guide Supervised Network for Debiased Facial Expression Recognition. Pattern Recognition (PR'2025)

[[Paper]](https://doi.org/10.1016/j.patcog.2025.112023) [[Code]](https://github.com/fenffef/AMGSN/tree/main) 

(Corresponding Author)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2025</div><img src='images/LVM.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

Peipeng Yu, Jianwei Fei, Hui Gao, **Xuan Feng**, Zhihua Xia, Chip Hong Chang, Unlocking the capabilities of vision-language models for generalizable and explainable deepfake detection. Proceedings of the 42nd International Conference on Machine Learning (ICML'2025)

[[Paper]](https://openreview.net/pdf?id=vDB2oX3Wl3)
[[Code]](https://github.com/botianzhe/LVLM-DFD)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICDE 2024 Oral</div><img src='images/dtdbd.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

Jiayang Li\*, **Xuan Feng**\*, Tianlong Gu, Liang Chang. Dual-Teacher De-biasing Distillation Framework for Multi-domain Fake News Detection. Proceedings of the 40th IEEE International Conference on Data Engineering (ICDE'2024)

[[Paper]](https://ieeexplore.ieee.org/abstract/document/10598140)
[[Code]](https://github.com/ningljy/DTDBD)

(Equal contributions)

</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TASLP 2024</div><img src='images/PROTECT.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

**Xuan Feng**, Tianlong Gu, Liang Chang, Xiaoli Liu. PROTECT: Parameter-Efficient Tuning for Few-Shot Robust Chinese Text Correction. IEEE/ACM Transactions on Audio, Speech, and Language Processing (TASLP'2024)

[[Paper]](https://ieeexplore.ieee.org/document/10557151)  [[Code]](https://github.com/fenffef/PROTECT)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TAFFC 2024</div><img src='images/SCARE.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

Tianlong Gu, Mingfeng Feng, **Xuan Feng**✉,  Xuemin Wang. SCARE: A Novel Framework to Enhance Chinese Harmful Memes Detection. IEEE Transactions on Affective Computing (TAFFC'2024)

[[Paper]](https://ieeexplore.ieee.org/document/10720078) [[Code]](https://github.com/fengmingfeng/SCARE)

(Corresponding Author)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RecSys 2024 Spotlight</div><img src='images/FAIRCRS.png' alt="sym" width="90%"></div></div>
<div class='paper-box-text' markdown="1">

Qin Liu*, **Xuan Feng**\*, Tianlong Gu, and Xiaoli Liu. FairCRS: Towards User-oriented Fairness in Conversational Recommendation Systems. Proceedings of The 18th ACM Conference on Recommender Systems (RecSys'2024)

[[Paper]](https://dl.acm.org/doi/10.1145/3640457.3688150) [[Code]](https://github.com/LQlq123/FairCRS)

(Equal contributions)

</div>
</div>


- **Xuan Feng**, Yuan Yao, Tianlong Gu, Liang Chang, Xiaoli Liu. Mitigating Implicit Bias in Chinese Toxic Speech Detection via Unbiased Contrastive Learning. Transactions on Asian and Low-Resource Language Information Processing (TALLIP'2026)
[[Paper]](https://dl.acm.org/doi/10.1145/3816029)

- **Xuan Feng**, Tianlong Gu, Xuguang Bao, Long Li. Behavior-Based Ethical Understanding in Chinese Social News. IEEE Transactions on Affective Computing (TAFFC'2023)
[[Paper]](https://ieeexplore.ieee.org/document/9739920)
[[Code]](https://github.com/fenffef/BEU-BERT-master)

- Zhengnan Yin, Luwei Xiao, **Xuan Feng**, Yiwei Chen, Xianxun Zhu, Cai Luo, Faten S Alamri, Rui Mao, Erik Cambria, AOSNet-Sec: Aperture–Orientation–Spectrum Fusion with Statistical Markov Repair for Trustworthy Super-Resolution. Pattern Recognition (PR'2026)
[[Paper]](https://www-sciencedirect-com.remotexs.ntu.edu.sg/science/article/pii/S0031320326003110?via%3Dihub)

- 古天龙, **冯旋**, 李龙, 包旭光, 李云辉. 基于社会新闻数据集的伦理行为判别方法. 计算机研究与发展, 2021 [[Paper]](https://crad.ict.ac.cn/CN/10.7544/issn1000-1239.2021.20200727)

# 🎖 Honors and Awards
- 2021.10 National Scholarship
- 2024.10 National Scholarship

# 👨🏻‍💻 Conference Reviewer
ICML 2026, NeurIPS 2026, AAAI 2026, ACL ARR 2026, KDD 2026, etc.
