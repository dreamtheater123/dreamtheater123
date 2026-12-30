---
permalink: /
title: "Research"
description: "Wenqian Cui is a Ph.D. candidate at The Chinese University of Hong Kong studying full-duplex voice agents, speech language models, and multimodal reasoning."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm a Ph.D. candidate in the [Department of Computer Science and Engineering](https://www.cse.cuhk.edu.hk/) at [The Chinese University of Hong Kong](https://www.cuhk.edu.hk/), advised by Prof. [Irwin King](https://www.cse.cuhk.edu.hk/irwin.king/home).

I work on **speech and multimodal language models**. I'm particularly interested in full-duplex voice agents that can listen while speaking. How can an agent tell a brief “mm-hmm” from an interruption? If a listener corrects a detail mid-sentence, how quickly can the agent adapt its reply without losing the thread of the conversation?

I study these questions through model training and multi-turn evaluation. I also work on preserving the reasoning abilities of text language models while giving them access to cues such as pitch, timing, and emphasis.

## News

<ul class="research-news">
  <li><span>Dec 2026</span><div><strong>ICLR 2027</strong> accepted our paper <em>What Makes a Good Full-Duplex SLM?</em> We studied how model architecture, training objectives, and data affect spoken dialogue.</div></li>
  <li><span>Dec 2026</span><div>We released <a href="https://github.com/dreamtheater123/TextPro-SLM">six checkpoints and inference code</a> for <a href="https://arxiv.org/abs/2605.05927">TextPro-SLM</a>, our <strong>NeurIPS 2026</strong> work on combining text tokens with speech prosody.</div></li>
  <li><span>Nov 2026</span><div><a href="https://doi.org/10.1145/3767308.3838667">SpeechSense</a>, our dataset for studying how tone of voice conveys sentiment, appeared at <strong>ACM Multimedia 2026</strong>.</div></li>
  <li><span>Oct 2026</span><div>Our <a href="https://aclanthology.org/2026.findings-emnlp.349/">survey of audio reasoning</a> appeared in <strong>Findings of EMNLP 2026</strong>.</div></li>
  <li><span>Sep 2026</span><div><a href="https://www.isca-archive.org/interspeech_2026/cui26_interspeech.html">TurnGuide</a> was selected for an <strong>Interspeech 2026</strong> long paper oral presentation. <a href="https://dreamtheater123.github.io/TurnGuide-Demo/">Listen to the demos</a>.</div></li>
  <li><span>Jul 2026</span><div><a href="https://aclanthology.org/2026.findings-acl.263/">MTR-DuplexBench</a>, our benchmark for multi-turn full-duplex conversations, appeared in <strong>Findings of ACL 2026</strong>.</div></li>
</ul>

<details id="earlier-news">
  <summary>Earlier news</summary>
  <ul>
    <li><strong>May 2025</strong> · <a href="https://aclanthology.org/2025.acl-long.818/">VoxEval</a> and our <a href="https://aclanthology.org/2025.acl-long.682/">speech language model survey</a> were accepted to ACL. <a href="https://proceedings.mlr.press/v267/wang25by.html">NTPP</a> was accepted to ICML.</li>
    <li><strong>Dec 2024</strong> · Our <a href="https://arxiv.org/abs/2501.01195">work on Chinese disease name normalization</a> appeared at IEEE BIBM. I also released a <a href="https://github.com/dreamtheater123/calendar_gpt">calendar tool</a> for creating events from natural language.</li>
    <li><strong>Apr 2024</strong> · <a href="https://arxiv.org/abs/2401.12656">MoodLoopGP</a> received a Best Paper nomination at EvoMUSART, where I received the Outstanding Student Award.</li>
    <li><strong>Jan 2024</strong> · I began my Ph.D. at The Chinese University of Hong Kong.</li>
    <li><strong>Jun 2023</strong> · We released a <a href="https://arxiv.org/abs/2306.01931">preprint on data augmentation for disease normalization</a>.</li>
    <li><strong>Dec 2022</strong> · <a href="https://dblp.org/rec/conf/bigdataconf/GuCF22">BioSentEval</a> appeared at IEEE Big Data.</li>
  </ul>
</details>

## Publications

<sup>∗</sup> Equal contribution · [Google Scholar](https://scholar.google.com/citations?user=eFBIgV0AAAAJ) · [DBLP](https://dblp.org/pid/274/8687)

### 2027

<ul class="research-papers">
  <li>
    <strong>What Makes a Good Full-Duplex SLM? A Systematic Study of Architecture, Objectives, and Data</strong>
    <span class="byline"><b>Wenqian Cui</b>, Xu Zheng, Guangyan Zhang, Daxin Tan, Jinhu Qi, Irwin King</span>
    <span class="venue">ICLR 2027 · Accepted</span>
  </li>
</ul>

### 2026

<ul class="research-papers">
  <li>
    <strong><a href="https://arxiv.org/abs/2605.05927">Minimizing Modality Gap from the Input Side: Your Speech LLM Can Be a Prosody-Aware Text LLM</a></strong>
    <span class="byline"><b>Wenqian Cui</b>, Xiao-Hui Li, Daxin Tan, Qiyong Zheng, Irwin King</span>
    <span class="venue">NeurIPS 2026 · <a href="https://github.com/dreamtheater123/TextPro-SLM">Code &amp; models</a></span>
  </li>
  <li>
    <strong><a href="https://www.isca-archive.org/interspeech_2026/cui26_interspeech.html">TurnGuide: Enhancing Meaningful Full Duplex Spoken Interactions via Dynamic Turn-Level Text-Speech Interleaving</a></strong>
    <span class="byline"><b>Wenqian Cui</b>, Lei Zhu, Xiao-Hui Li, Zhihan Guo, Haoli Bai, Lu Hou, Irwin King</span>
    <span class="venue">Interspeech 2026 · Long Paper, Oral · <a href="https://github.com/dreamtheater123/TurnGuide">Code</a> · <a href="https://dreamtheater123.github.io/TurnGuide-Demo/">Audio demo</a></span>
  </li>
  <li>
    <strong><a href="https://aclanthology.org/2026.findings-acl.263/">MTR-DuplexBench: Towards a Comprehensive Evaluation of Multi-Round Conversations for Full-Duplex Speech Language Models</a></strong>
    <span class="byline">He Zhang<sup>∗</sup>, <b>Wenqian Cui</b><sup>∗</sup>, Haoning Xu, Xiao-Hui Li, Lei Zhu, Haoli Bai, Shaohua Ma, Irwin King</span>
    <span class="venue">Findings of ACL 2026 · <a href="https://github.com/ZhangHe0918/MTR-DuplexBench">Code &amp; data</a></span>
  </li>
  <li>
    <strong><a href="https://aclanthology.org/2026.findings-emnlp.349/">A Survey of Audio Reasoning in Audio Foundation Models</a></strong>
    <span class="byline">Zhihan Guo<sup>∗</sup>, <b>Wenqian Cui</b><sup>∗</sup>, Guan-Ting Lin, Daxin Tan, Jingyao Li, Qiyong Zheng, Dingdong Wang, Jing Xiong, Han Shi, Jiaya Jia, Irwin King</span>
    <span class="venue">Findings of EMNLP 2026</span>
  </li>
  <li>
    <strong><a href="https://doi.org/10.1145/3767308.3838667">SpeechSense: A Paralinguistic-Focused Dataset for Fine-Grained Speech Sentiment Analysis</a></strong>
    <span class="byline">Shicheng Ma, <b>Wenqian Cui</b>, Irwin King</span>
    <span class="venue">ACM Multimedia 2026 · Dataset Track · <a href="https://github.com/Sher13cked/SpeechSense">Code &amp; data</a></span>
  </li>
  <li>
    <strong><a href="https://arxiv.org/abs/2511.09853">ConSurv: Multimodal Continual Learning for Survival Analysis</a></strong>
    <span class="byline">Dianzhi Yu, Conghao Xiong, Yankai Chen, <b>Wenqian Cui</b>, Xinni Zhang, Yifei Zhang, Hao Chen, Joseph J.Y. Sung, Irwin King</span>
    <span class="venue">AAAI 2026 · <a href="https://github.com/LucyDYu/ConSurv">Code</a></span>
  </li>
  <li>
    <strong><a href="https://arxiv.org/abs/2605.23989">Towards Trustworthy Agentic AI: A Comprehensive Survey of Safety, Robustness, Privacy, and System Security</a></strong>
    <span class="byline">Jinhu Qi, Muzhi Li, Jiahong Liu, Yuqin Shu, Dianzhi Yu, Shicheng Ma, <b>Wenqian Cui</b>, Yiyang Zhao, Yiyi Chen, Ruoxi Jiang, Irwin King, Zenglin Xu</span>
    <span class="venue">Preprint · 2026</span>
  </li>
</ul>

### 2025

<ul class="research-papers">
  <li>
    <strong><a href="https://aclanthology.org/2025.acl-long.818/">VoxEval: Benchmarking the Knowledge Understanding Capabilities of End-to-End Spoken Language Models</a></strong>
    <span class="byline"><b>Wenqian Cui</b>, Xiaoqi Jiao, Ziqiao Meng, Irwin King</span>
    <span class="venue">ACL 2025 · <a href="https://github.com/dreamtheater123/VoxEval">Code &amp; data</a></span>
  </li>
  <li>
    <strong><a href="https://aclanthology.org/2025.acl-long.682/">Recent Advances in Speech Language Models: A Survey</a></strong>
    <span class="byline"><b>Wenqian Cui</b>, Dianzhi Yu, Xiaoqi Jiao, Ziqiao Meng, Guangyan Zhang, Qichao Wang, Steven Y. Guo, Irwin King</span>
    <span class="venue">ACL 2025 · <a href="https://github.com/dreamtheater123/Awesome-SpeechLM-Survey">Paper list</a></span>
  </li>
  <li>
    <strong><a href="https://proceedings.mlr.press/v267/wang25by.html">NTPP: Generative Speech Language Modeling for Dual-Channel Spoken Dialogue via Next-Token-Pair Prediction</a></strong>
    <span class="byline">Qichao Wang, Ziqiao Meng, <b>Wenqian Cui</b>, Yifei Zhang, Pengcheng Wu, Bingzhe Wu, Irwin King, Liang Chen, Peilin Zhao</span>
    <span class="venue">ICML 2025</span>
  </li>
  <li>
    <strong><a href="https://aclanthology.org/2025.emnlp-main.260/">From General Reward to Targeted Reward: Improving Open-ended Long-context Generation Models</a></strong>
    <span class="byline">Zhihan Guo, Jiele Wu, <b>Wenqian Cui</b>, Yifei Zhang, Minda Hu, Yufei Wang, Irwin King</span>
    <span class="venue">EMNLP 2025</span>
  </li>
</ul>

### 2020–2024

<ul class="research-papers">
  <li>
    <strong><a href="https://openreview.net/pdf?id=Ttndg2Jl5F">Parrot: Autoregressive Spoken Dialogue Language Modeling with Decoder-only Transformers</a></strong>
    <span class="byline">Ziqiao Meng, Qichao Wang, <b>Wenqian Cui</b>, Yifei Zhang, Bingzhe Wu, Irwin King, Liang Chen, Peilin Zhao</span>
    <span class="venue">NeurIPS 2024 · Audio Imagination Workshop</span>
  </li>
  <li>
    <strong><a href="https://arxiv.org/abs/2501.01195">Data Augmentation Techniques for Chinese Disease Name Normalization</a></strong>
    <span class="byline"><b>Wenqian Cui</b>, Xiangling Fu, Shaohui Liu, Mingjun Gu, Xien Liu, Ji Wu, Irwin King</span>
    <span class="venue">IEEE BIBM 2024</span>
  </li>
  <li>
    <strong><a href="https://arxiv.org/abs/2401.12656">MoodLoopGP: Generating Emotion-Conditioned Loop Tablature Music with Multi-granular Features</a></strong>
    <span class="byline"><b>Wenqian Cui</b>, Pedro Sarmento, Mathieu Barthet</span>
    <span class="venue">EvoMUSART 2024 · Best Paper Nominee</span>
  </li>
  <li>
    <strong><a href="https://dblp.org/rec/conf/bigdataconf/GuCF22">BioSentEval: An Evaluation Toolkit for Chinese Medical Sentence Representation</a></strong>
    <span class="byline">Mingjun Gu, <b>Wenqian Cui</b>, Xiangling Fu</span>
    <span class="venue">IEEE Big Data 2022</span>
  </li>
  <li>
    <strong><a href="https://doi.org/10.1109/IGARSS39084.2020.9324301">Simple, Fast, Accurate Object Detection Based on Anchor-Free Method for High Resolution Remote Sensing Images</a></strong>
    <span class="byline">Yijian Liu, Junli Yang, <b>Wenqian Cui</b></span>
    <span class="venue">IEEE IGARSS 2020</span>
  </li>
</ul>
