---
layout: post
title: 单摄像头动作计数：怎样把连续识别结果变成一次事件
date: 2026-12-01 08:00:00 +0800
author: edyang
header-style: text
catalog: true
tags:
- 计算机视觉
- 时序状态机
- Python
tech_note: true
note_id: single-camera-action-event-counting
permalink: /tech/2026/12/01/single-camera-action-event-counting/
excerpt: 面向正面单摄像头研究 Demo，拆开姿态估计、动作证据和事件计数，处理持续动作、遮挡、丢帧及重复写入。
privacy_reviewed: true
content_revision: 3
images:
- /img/tech-notes/single-camera-action-event-counting.svg
technology_since: '2025-02-07'
---

一个人脸登录 Demo 已能完成登录，下一步希望在同一摄像头下统计站起、坐下、拿手机和摸头等动作。看似只要增加几个识别类别，实际最容易出错的是计数：手放在头边两秒，如果每帧命中就加一，得到的只是命中帧数；如果每隔一秒允许加一，又会把一次持续动作拆成多次。

本文把场景限定为**单摄像头、正面拍摄、单个研究对象的交互 Demo**。身份登录是已有前提，动作识别与计数是待开发能力；没有现成的动作测试集与实际误差记录，因此不把后面的规则写成已经达到某种准确率的方案。目标是先构建能解释、能回放核对的事件计数基线，再决定是否需要训练专用模型。

![单次动作计数的状态关系：先观察稳定离开，再允许候选动作；持续命中只发一个事件，未知帧不代表离开](/img/tech-notes/single-camera-action-event-counting.svg)

## 1. 先定义“计一次”是什么意思

站起和坐下是姿态转换，摸头和手持手机更接近一段持续事件。四者不能直接复用一个“分类置信度超过阈值就加一”的函数。

| 目标 | 可观测定义 | 计数边界 |
| --- | --- | --- |
| 站起 | 稳定坐姿切换到稳定站姿 | 首次进入画面已站立，不补记一次 |
| 坐下 | 稳定站姿切换到稳定坐姿 | 中间过程不确定时，暂不确认转换 |
| 摸头候选 | 手部进入头部邻域并持续 | 本次确认后，稳定离开才允许下一次 |
| 手机交互候选 | 手机目标与同一人的手部持续关联 | 单纯画面里有手机，不算交互事件 |

“玩手机”包含使用意图，不能只凭手里出现一个矩形物体或低头姿态证明。研究版宜把可输出的标签命名为“手机交互候选”，并说明使用的是手机检测和手部空间关联证据。拿起、阅读、搬动手机在单目画面里可能相似；若产品必须区分这些行为，就需要更明确的任务定义与标注样本。

摸头也有相同问题：手在头附近不等于接触，梳头、整理眼镜、遮脸和伸手经过都可能相似。第一版输出可复核候选事件，不把二维接近直接解释成真实接触。

## 2. 预训练模型负责坐标，规则负责当前任务

可以先使用已有的人体姿态和手部关键点模型，配合一个确实包含手机类别的目标检测器。MediaPipe Pose 的 33 个身体点、Hands 的 21 个手部点可作为一种基线；它们提供位置与可用性线索，不会自动给出本文四种事件。本文不绑定某个最新模型，也不提供未验证的推理帧率承诺。

站坐判断需要看到足够身体区域。正面机位如果只拍到胸部以上，缺少髋、膝等证据，就不应承诺可靠识别站坐；固定机位下头部升降可作辅助，却会被弯腰、挪椅子和相机移动干扰。先用几段样本确认站姿与坐姿时的关键部位都可见，再讨论阈值。

可研究的站坐特征包括膝关节角度、髋膝的相对高度、躯干朝向以及头部相对固定背景的位置。角度并不是单一万能条件：正面坐姿时腿部透视压缩，椅子遮挡也会让关键点不稳定。应把“不可判定”保留为独立结果，而不是缺一个点就默认坐下。

摸头候选可计算手腕或手掌中心到头部区域的距离，再除以稳定的人体尺度。例如以肩中点到髋中点距离作归一化参考，但身体区域不可见、尺度过小或人物急转身时，这个参考本身就不可用。使用图像归一化坐标时，先按画面宽高还原为像素坐标，再计算几何距离；直接对不同轴的归一化数值求距离，会引入宽高比失真。

手机候选则需要把检测框与该人的手关联，而不是拿全图最近的一只手。两人交叉或背景有人经过时，应暂停当前人的事件判定，或使用明确的目标关联策略。对于只研究单人的 Demo，限定交互区并在出现多人时提示“目标不唯一”，比悄悄换一个人继续累计更容易解释。

## 3. 空间滞回与时间确认分别抑制什么

空间条件在临界位置会抖动。例如“进入头部邻域”的距离阈值与“已经离开”的距离阈值应分开：较近才进入，较远才退出，中间区域维持先前状态或返回不可判定，具体规则固定在版本配置中。它抑制的是边界抖动。

时间确认要求条件连续成立一段时间，抑制的是一两帧的偶然命中。但不能只数帧：处理速率从每秒二十帧降到五帧，十帧就代表完全不同的时长。视频回放使用采集时间轴，实时流使用同一单调时钟；不要将服务端处理完成时间当成动作发生时间。

连续性的含义也要明确。前一帧命中，几秒后又命中，不能据此说这几秒始终保持动作。超过允许采样间隔时应重置候选持续时间；跟踪丢失或置信度不足应输入 UNKNOWN，不能输入“动作不存在”，否则一个遮挡就会让系统重新武装，随后把同一动作再计一次。

## 4. 一个可运行的单次事件门控器

下面代码只处理摸头、手机关联等已经转成三值证据的持续事件，不负责图像推理，也不负责站坐转换。要求 **Python 3.8 或更高版本**，无需第三方依赖。输入 `value` 为 `True`、`False` 或 `None`；`t` 为同一会话内严格递增的非负整数毫秒时间。`enter_ms`、`release_ms`、`max_gap_ms` 由调用者提供。

初始不允许计数，先观察稳定的 False 才进入可计数状态。这样做会忽略录制开始前就已进行的动作，却避免把半段动作当成完整开始。持续确认一次后保持锁定，只有稳定离开才能再次计数。

```python
class EpisodeGate:
    def __init__(self, enter_ms, release_ms, max_gap_ms):
        values = (enter_ms, release_ms, max_gap_ms)
        if any(type(v) is not int or v <= 0 for v in values):
            raise ValueError("durations must be positive integer milliseconds")
        self.enter_ms, self.release_ms, self.max_gap_ms = values
        self.armed = False
        self.on_since = None
        self.off_since = None
        self.last_t = None

    def update(self, t, value):
        if type(t) is not int or t < 0:
            raise ValueError("invalid timestamp")
        if value is not None and type(value) is not bool:
            raise ValueError("evidence must be bool or None")
        if self.last_t is not None and t <= self.last_t:
            raise ValueError("timestamps must increase")
        if self.last_t is not None and t - self.last_t > self.max_gap_ms:
            self.on_since = self.off_since = None
        self.last_t = t
        if value is None:
            self.on_since = self.off_since = None
            return False
        if value is False:
            self.on_since = None
            if self.off_since is None:
                self.off_since = t
            if t - self.off_since >= self.release_ms:
                self.armed = True
            return False
        self.off_since = None
        if not self.armed:
            return False
        if self.on_since is None:
            self.on_since = t
        if t - self.on_since >= self.enter_ms:
            self.armed = False
            self.on_since = None
            return True
        return False


gate = EpisodeGate(enter_ms=200, release_ms=200, max_gap_ms=150)
samples = [(0, False), (100, False), (200, False),
           (300, True), (400, True), (500, True),
           (600, True), (700, None), (800, True)]
events = [t for t, value in samples if gate.update(t, value)]
assert events == [500]
```

这些毫秒数只是便于复现的程序输入，不是推荐的动作阈值，也不是现场参数。事件在确认时刻输出；若业务需要动作起点，应另存候选起点，不能把确认时刻和动作开始混为一谈。`None` 会中断持续时间，却不解除已确认事件的锁定。

该保守策略也可能少计：同一动作在遮挡期间确实结束又开始，但系统没有观察到稳定离开，就不会发第二次。正确做法是报告这段不可观测区间和覆盖率，而不是用猜测把计数补齐。会话结束、对象离开后建立新会话时，重新创建门控器；不要把旧人的状态带到新对象上。

站坐转换则另用稳定姿态状态机：先建立 SITTING 或 STANDING 基线，稳定切换后才计对应转换。较长不可观测区间后重新建立基线，不根据遮挡前后两个姿态臆测中间动作次数。

## 5. 接入已有 Web Demo 时怎样避免重复落库

可以继续采用 Python 后端、FastAPI、Vue3 与 SQLite 的简单结构。采集与推理任务在服务端持续运行，前端订阅状态；不要让每次页面刷新都重新启动一条独立推理与计数任务。先划清一个摄像头会话由哪个进程拥有，再把结果广播给页面。

门控器返回一次 True 后，后端创建一个稳定事件 ID，连同会话、事件类型、候选起点、确认时间、规则版本和证据质量保存。网络重试必须复用这个 ID，SQLite 用唯一约束抵挡重复提交；不能在每次重试时再生成新 ID。事件插入与汇总更新放在同一事务中，或者直接由事件表计算汇总，避免“事件只写了一次，汇总却加了两次”。

Vue3 展示后端累计值，重连后重新读取快照；收到重复事件时按事件 ID 去重，不能把每一条重发消息都当成加一命令。模型处理慢时可丢弃过期待处理帧，保持有限队列，并把实际采样间隔交给门控器，不能一边丢帧一边假装证据连续。

SQLite 保存结构化事件即可，研究阶段没有必要把完整人脸图、长期视频和身份凭据塞入事件记录。需要回放核对时，以另行管理的短片段索引关联测试资料，公开说明只保留脱敏后的结构关系。

进程重启会丢失内存状态。第一版可把重启明确作为会话边界，重新观察基线；若要求不中断的长期计数，就需要持久化会话与状态恢复设计，不能仅靠一个 Python 对象保证跨重启不漏计。

## 6. 什么时候才需要采集标注数据训练

第一版可以不训练专用动作模型，但不能不做有标注的验证。先准备本人同意参与的研究样本，标出每段事件的起止及不可判定区间，并增加整理眼镜、伸手经过、桌面手机静置、弯腰、离开画面等反例。训练数据与验证数据是两件事，规则方案也需要后者。

评价应按事件匹配：在预先规定的时间容差内，一段真实事件最多匹配一个预测，多余预测算重复或误报，未匹配的真实事件算漏报。另统计不可观测时间占比，避免一个总是返回 UNKNOWN 的系统靠少输出显得“误报很低”。长动作、短动作、多人干扰和不同距离要分组看，不能只报总体帧准确率。

如果错例主要来自手机根本未检出，优先改善成像和目标检测；如果检测到了但行为语义分不开，再考虑有标注片段的时序模型。训练时按人员或完整录制场次划分集合，避免相邻帧同时进入训练与测试，得到过于乐观的结果。

不要同时放宽关键点质量、空间距离和持续时长来追求更多计数。每次修改保留同一组验证片段，检查增加的是召回还是重复事件，再决定是否接受。

## 结语

单摄像头动作计数可以从预训练模型加规则开始，但模型坐标、动作证据与事件发生必须分层。一次持续命中只发一次、稳定离开才重置、UNKNOWN 不冒充退出，是比直接更换模型更早需要确定的合同。

这套基线能够解释重复计数从哪里来，也明确保留了单目遮挡、站坐不可见和行为意图不确定的边界。是否值得训练专用模型，应由实际错例与事件级验证结果决定，而不是由“已经能识别人脸”推导出“已经能可靠识别所有动作”。

## 参考资料

- [BlazePose 论文](https://arxiv.org/abs/2006.10204)：2020 年的人体关键点研究，本文不借用论文性能作为本 Demo 实测性能。
- [MediaPipe Hands 论文](https://arxiv.org/abs/2006.10214)：单 RGB 摄像头的手部跟踪方案。
- [MediaPipe v0.10.21 的 Pose 说明](https://github.com/google-ai-edge/mediapipe/blob/v0.10.21/docs/solutions/pose.md)：历史版本的人体关键点和输出语义。
- [MediaPipe v0.10.21 的 Hands 说明](https://github.com/google-ai-edge/mediapipe/blob/v0.10.21/docs/solutions/hands.md)：手部关键点与坐标约定。本文计数代码独立于模型 API。
