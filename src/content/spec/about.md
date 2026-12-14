# 关于

我是程佳豪，Linux 嵌入式软件工程师，现居北京，在职。2019 年入行，从 IPC / NVR 设备联调做到分布式音视频平台的底层设计；在 RK3588、RV1126B 等平台上主导过音视频输入输出、帧同步、OSD 混图、软 KVM 与分布式横幅服务。2025 年 9 月起做广电级音视频编解码器维护，同时在算能平台上落地端侧 LLM 应用。

工作之外，我把踩过的坑和读过的源码整理成笔记，慢慢攒成三条主线。

## 嵌入式与音视频

从显示管线到采集链路，偏硬件与内核侧：

- [Rockchip DRM/KMS 显示驱动精读](/posts/rk3588/drm-kms/)——KMS 对象模型、Atomic 提交与设备树点屏
- [Rockchip 零拷贝技术精读](/posts/rk3588/zero-copy/)——DMA-BUF 对象链、导出导入与所有权状态机
- [WebRTC 丢包语义精读](/posts/linux/webrtc-packet-loss/)——真正丢失、乱序、重复与晚到怎样区分

## AI 应用

关注 Agent 怎么落地、模型怎么对齐，以及这些能力怎么被真正考出来：

- [电商智能客服架构拆解](/posts/ai/ecommerce-agent-architecture/)——意图分流、RAG 闸门与数据飞轮
- [大模型后训练：SFT、RLHF、DPO](/posts/ai/post-training-sft-rlhf-dpo/)——三种训练信号与选型依据
- [字节 Agent 社招一面：架构七问](/posts/ai/bytedance-agent-architecture-7/)——从执行链路到 Harness

## 工程实践

把「怎么让系统可控、可测、可回滚」写进笔记：

- [五种音视频封装容器怎么选](/posts/linux/media-container-selection/)——moov 死穴、188 字节包与分片
- [Vibe Coding 与 Spec 驱动开发](/posts/ai/vibe-vs-spec/)——什么时候该快，什么时候该写清楚
- [土豆姐提示词整理](/posts/ai/poteto-prompts/)——八条模式与「妄想 + 实证」

## 关于这个站

基于 [Fuwari](https://github.com/saicaca/fuwari) 模板搭建，通过 GitHub Pages 部署。文章按系列组织，[系列索引](/posts/guide/series/)是总入口；另外还有[简历](/resume/)和[星标项目](/stars/)两页——后者按主题整理了我收藏的 120 多个开源项目。

::github{repo="saicaca/fuwari"}

## 联系

邮箱：[2297779320@qq.com](mailto:2297779320@qq.com) · GitHub：[@2297779320](https://github.com/2297779320)

> ### 图片来源
> - [Unsplash](https://unsplash.com/)
> - [星と少女](https://www.pixiv.net/artworks/108916539) by [Stella](https://www.pixiv.net/users/93273965)
> - [Rabbit - v1.4 Showcase](https://civitai.com/posts/586908) by [Rabbit_YourMajesty](https://www.pixiv.net/user/Rabbit_YourMajesty)
