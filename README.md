# CUHK-Shenzhen DDA5001 机器学习课程手册

中文 · [English](./README.en.md)

[![阅读手册 PDF](https://img.shields.io/badge/PDF-阅读手册-5B4BA3)](./dda5001-machine-learning-handbook-2026-fall.pdf)

这是香港中文大学（深圳）2026 年秋季 **DDA5001 Machine Learning** 的[课程学习手册](./dda5001-machine-learning-handbook-2026-fall.pdf)（共 126 页），把这门课一学期的核心知识脉络做了个系统整理。

全书以中文讲解为主，同时保留课件里常用的英文术语，方便直接对照英文 PPT 查阅。内容覆盖了从基础概念、完整数学推导到配套例题的各个环节，希望能作为一份还算好读的课后梳理和知识索引。

## 主要内容

手册按课程推进顺序分为八章，串联了经典机器学习到现代大语言模型训练的核心内容：

1. **学习问题与线性模型**：问题形式化、常用数学基础、线性分类、感知机、最小二乘与投影、最大似然与噪声模型
2. **训练、测试与泛化**：i.i.d. 采样、Hoeffding 不等式、三类误差、有限类一致界、增长函数与 VC 维、泛化界与误差曲线
3. **逻辑回归与梯度优化**：二分类与多分类（Softmax + Cross-Entropy）、凸性、梯度下降、动量（Momentum / Nesterov）与收敛速率
4. **过拟合、验证与正则**：过拟合诊断、留出法与交叉验证、Ridge 与 Lasso、正则化强度选择
5. **主成分分析与聚类**：降维、投影与残差、特征分解与 SVD、低秩分解与 LoRA 视角、Eigenfaces、K-Means（Lloyd 算法）
6. **神经网络、反传与优化器**：可学习特征、训练目标、反向传播、SGD、AdaGrad / Adam / AdamW、Muon、CNN 与自编码器
7. **注意力与 Transformer**：缩放点积注意力、多头注意力、掩码机制、算量/显存与 FlashAttention、RoPE、层结构与归一化、MoE
8. **语言建模与大模型训练**：词表与 LM Head、Next-Token Loss、解码采样、KV Cache、缩放律、SFT 与 DPO、混合精度显存与 LoRA、RLVR/GRPO 与同策略蒸馏

## 课程来源

本课程由香港中文大学（深圳）[李肖（Xiao Li）](https://www.xiao-li.org/) 老师讲授。手册主要根据课程课件及课堂批注、课堂讲解和作业内容整理而成，感谢老师这学期清晰的讲授和扎实的 slides。

## 说明与致谢

本手册的整理与校验基本由 **OpenAI Codex** 和 **Google Gemini** 全程完成。诚挚感谢 OpenAI 与 Google，疯狂燃烧 token 的硅基牛马辛苦了 🫡

内容仅供学习参考，难免存在 AI 生成带来的纰漏。如果发现错误，欢迎提 Issue 或 Pull Request 一起完善。

## 协议说明

本手册整理内容采用 [CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享 4.0 国际）](./LICENSE) 协议开源：欢迎同学免费阅读、分享与署名改编，但**请勿用于任何商业用途**（包括但不限于搬运倒卖）。原课程课件、题目及教学资料的版权归任课教师及相关权利方所有。

## 自愿赞赏

如果这份手册刚好帮到了你，欢迎扫码请作者喝杯咖啡（完全自愿）：

<img src="./assets/wechat-tip.png" alt="微信自愿赞赏二维码" width="220" />
