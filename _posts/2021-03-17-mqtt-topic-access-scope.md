---
layout: post
title: MQTT 主题与连接范围：同名 Topic 为什么收不到告警
subtitle: 先核对 Broker、客户端身份和订阅确认，再把本地告警与管理端同步的责任拆清。
date: 2021-03-17 08:00:00 +0800
author: edyang
header-style: text
catalog: true
tags:
- 消息系统
- MQTT
tech_note: true
note_id: mqtt-topic-access-scope
permalink: /tech/2021/03/17/mqtt-topic-access-scope/
excerpt: 先核对 Broker、客户端身份和订阅确认，再把本地告警与管理端同步的责任拆清。
privacy_reviewed: true
content_revision: 4
images:
- /img/tech-notes/mqtt-topic-access-scope.svg
technology_since: '2020-09-22'
---

一个流程已经发出告警，另一个程序也订阅了同名 Topic，界面却没有文字提示。此时继续修改 Topic 拼写或提高 QoS，可能一直找不到问题：流程连的是本地 MQTT Broker，界面连的是管理端 Broker。两边可以各自连接正常，但根本没有共享这条消息。

更难的问题是修改范围。实时提示希望就近订阅，上传与管理端同步仍要继续工作。如果几个模块共用一个全局 MQTT 地址，只改一处配置便可能同时迁走上传、录像触发或远程命令。本文用通用边缘系统说明怎样核对连接关系、隔离配置并验证改动；下文是方案与只读探针，没有声称完成某个现场的修复或验收。

## 1. Topic 名称以哪一个消息服务为范围

MQTT 3.1.1 的发布和订阅都建立在客户端与服务端的连接上。Topic 是该服务匹配消息的名称，不是跨所有 Broker 的全局地址。两个独立 Broker 即使收到完全相同的 `demo/device-a/event/alarm`，也不会仅凭字符串相同自动交换消息。

排查时可以把“订阅对象”记为一组条件：逻辑消息服务、实际连接入口、传输方式、认证主体、Client ID、Topic Filter 和会话策略。入口相同也需要继续确认：负载均衡后的节点是否组成同一逻辑服务，租户是否隔离，TCP 与 WebSocket 是否接入相同消息域。反过来，入口不同也可能属于同一集群；不能只比较域名便断言消息一定隔离。

![本地告警走本地 Broker 到实时界面，上传客户端连接管理端 Broker；跨 Broker 同步需另行配置，切换前要审计依赖管理端事件的消费者](/img/tech-notes/mqtt-topic-access-scope.svg)

图中实线表示各自配置的连接，虚线表示需要另外实现和核验的同步关系。管理端可能还有事件存档、录像触发等订阅者；本地界面收到提示，并不能证明这些消费者也收到了事件。

| 需要核对的对象 | 应保存的非敏感证据 | 不能代替它的现象 |
| --- | --- | --- |
| 发布端连接 | Broker 的逻辑别名、连接角色、发布 Topic | 流程节点显示已连接 |
| 实时订阅端 | 对应角色、Client ID 别名、SUBACK 结果 | `connect_async` 已返回 |
| 管理端同步 | 明确的转发程序或桥接规则、事件对应关系 | 两边 Topic 一样 |
| 最终消费者 | 接收事件号、处理状态或专用测试标记 | 上游已收到 PUBACK |

PUBACK 只完成相应 QoS 的协议交付阶段，不证明显示、存档或物理设备动作已经完成。这样的边界也适用于 QoS 2：提高协议交付等级，不会建立缺失的跨 Broker 路径。

## 2. 先画连接清单，再决定改哪一个客户端

不要从“把全局地址改成本地”开始。先检查创建客户端的位置、配置读取的位置和调用关系：上传是否复用实时订阅对象？报警录像是否从管理端订阅？本地流程是否只发布一次，随后依靠某个订阅者代为上传？Node-RED 中也要检查 MQTT 节点引用的配置节点，多个流程可能共用同一个配置节点。

建议按业务责任建立独立配置，而不是让所有模块隐式读取 `MQTT_HOST`：

```text
ALARM_SUB_*  -> 只读实时告警订阅客户端 -> 本地逻辑消息服务
UPLOAD_*     -> 上传客户端             -> 管理端逻辑消息服务
COMMAND_*    -> 远程命令客户端         -> 经授权的命令入口
```

这里是结构示意，星号表示各组连接参数，并非可直接执行的配置文件。每组都要明确主机、端口、TLS、认证主体、Client ID 和主题范围。用户名不一定能跨 Broker 使用，修改主机时不能继续假设旧认证和旧 ACL 有效。

分开客户端使改动范围更容易审计，但不证明链路在运行上毫无依赖。若上传模块先等待实时订阅回调生成事件，那么即便上传地址没变，改订阅仍可能影响上报。只有沿调用关系核对并做对照测试，才能把“配置没有改动”进一步判断为“这次改动没有破坏已测路径”。

Client ID 也要按角色分开。同一个 Broker 上复用同一个 Client ID，可能导致已有连接被新的连接替换，表现为两个模块交替掉线。不同 Broker 上重复 ID 不会因此自动共享会话；ID 不是跨服务器寻找订阅者的路由键。

## 3. 用只读探针分清连接、订阅和收消息

下面脚本适用于 Python 3.8 与 `paho-mqtt==1.5.1`，使用该版本的 MQTT 3.1.1 回调签名。版本用于固定示例行为，实际部署应另行评估受维护版本与兼容性。安装依赖后，将脚本保存为 `alarm_probe.py`。它只连接一个事先授权的测试入口，不创建上传客户端，不发布消息，也不驱动声光设备。

运行前必须在自己的执行环境提供 `ALARM_SUB_HOST`、`ALARM_SUB_PORT`、`ALARM_SUB_CA`（可信 CA 文件路径）、`ALARM_SUB_USER`、`ALARM_SUB_PASSWORD`、`ALARM_SUB_CLIENT_ID` 和 `ALARM_SUB_DEVICE`。密码从运行环境注入，不写入文章或命令历史。设备名仅允许字母、数字、短横线和下划线，示例 Topic 固定为 `demo/<设备名>/event/alarm`，需预先授予对应订阅权限。TLS 校验证书链与主机名；双向 TLS 的部署还需按接口补充本端证书和私钥，此例没有包含。

```python
import logging
import os
import re
import threading
import time

import paho.mqtt.client as mqtt


def build_probe(env):
    device = env["ALARM_SUB_DEVICE"]
    if not re.fullmatch(r"[A-Za-z0-9_-]+", device):
        raise ValueError("invalid device name")
    port = int(env["ALARM_SUB_PORT"])
    if not 1 <= port <= 65535:
        raise ValueError("invalid port")
    if not env["ALARM_SUB_CLIENT_ID"]:
        raise ValueError("client id required")
    topic = "demo/" + device + "/event/alarm"
    subscribed = threading.Event()
    state = {"pending_mid": None}
    client = mqtt.Client(
        client_id=env["ALARM_SUB_CLIENT_ID"],
        clean_session=True, protocol=mqtt.MQTTv311,
    )
    client.username_pw_set(
        env["ALARM_SUB_USER"], env["ALARM_SUB_PASSWORD"]
    )
    client.tls_set(ca_certs=env["ALARM_SUB_CA"])

    def on_connect(c, userdata, flags, rc):
        subscribed.clear()
        state["pending_mid"] = None
        logging.info("role=alarm-sub stage=connack rc=%s", rc)
        if rc != 0:
            return
        result, mid = c.subscribe(topic, qos=1)
        if result == mqtt.MQTT_ERR_SUCCESS:
            state["pending_mid"] = mid
        else:
            logging.error("role=alarm-sub stage=subscribe rc=%s", result)

    def on_subscribe(c, userdata, mid, granted_qos):
        if mid != state["pending_mid"]:
            return
        ok = len(granted_qos) == 1 and granted_qos[0] in (0, 1)
        logging.info("role=alarm-sub stage=suback accepted=%s", ok)
        if ok:
            subscribed.set()

    def on_disconnect(c, userdata, rc):
        subscribed.clear()
        state["pending_mid"] = None
        logging.info("role=alarm-sub stage=disconnect rc=%s", rc)

    def on_message(c, userdata, message):
        if message.topic != topic or message.retain:
            return
        logging.info("role=alarm-sub stage=message bytes=%s",
                     len(message.payload))

    client.on_connect = on_connect
    client.on_subscribe = on_subscribe
    client.on_disconnect = on_disconnect
    client.on_message = on_message
    client.connect_async(
        env["ALARM_SUB_HOST"], port=port, keepalive=30
    )
    return client, subscribed


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    client, subscribed = build_probe(os.environ)
    client.loop_start()
    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        pass
    finally:
        client.disconnect()
        client.loop_stop()
```

`connect_async` 只安排异步连接，需要网络循环继续推进；连接是否获准看 `on_connect` 的返回码。`subscribe` 返回成功也只说明本地请求提交，代理是否接受看对应 MID 的 SUBACK。示例允许代理把请求的 QoS 1 降为 QoS 0，并在回调里将拒绝与接受分开。

示例选择 Clean Session，并在每次连接获准后重新订阅，适合作为在线路径探针；离线期间的告警不因此得到持久保存。`subscribed` 只是订阅确认标记，断线后清除，也不能当作界面已可用或端到端健康。收到消息时只记录长度，避免把正文和私有数据带进诊断日志。图形界面接入时应把事件交给有界队列或线程安全的信号接口，不在网络线程里直接操作界面控件。

忽略 `retain` 是探针为了排除新订阅立即收到的保留消息，并不能过滤所有旧事件：已有订阅也可能收到使用 retain 发布标志发送的实时转发，桥接或应用补传也可能送来历史事件。真正的实时提示仍需事件号、来源、有效期及去重策略，不能只看这个标志。

## 4. 本地订阅与管理端同步怎样取舍

修复实时界面并不要求顺便建立全网桥接。应先确定管理端究竟需要什么，再选择路径。

| 方案 | 适用条件 | 必须单独处理的边界 |
| --- | --- | --- |
| 实时界面直接订阅本地 Broker | 本地有完整事件，界面能访问本地服务 | 管理端消费者仍需另有来源 |
| 只桥接明确事件主题 | 两端 schema 兼容，只需协议级转发 | 方向、QoS、ACL、断网队列与环路 |
| 应用保存事件后上传 | 需要业务回执、重试和历史补传 | 持久队列、容量、幂等与最终处理状态 |

Mosquitto 1.6.12 已提供按主题设置桥接方向与前缀映射的能力。方向应从配置桥接的 Broker 视角理解，不能把 `in/out` 当作“上云/下发”的通用别名。只需要本地事件向管理端流动时，优先核对单向规则；双向 `#` 会扩大范围，也可能把命令、私有状态或已转发事件带回原点。不要把全文通配转发当作无影响的修复。

应用上传则应复用稳定事件号：例如设备身份、启动身份和递增序号的组合。链路重试保持同一个事件号，接收端按该号幂等写入，处理回执再关联它。MQTT Packet Identifier 会复用，不能充当跨连接的永久业务键。队列满或保留期届满时应报告缺口，不能承诺无限断网后仍无损。

## 5. Topic 与 ACL 要一起缩小范围

连接到正确 Broker 后，仍可能因权限或主题过滤条件收不到消息。Topic 区分大小写；前导斜线和层级也属于名称。`+` 匹配单个层级，`#` 匹配后续层级，随意扩大通配符可能同时接收其他设备的告警与命令。

可以把遥测、状态、事件和命令分开：

```text
telemetry/<device>/measurements
state/<device>/current
event/<device>/alarms
command/<device>/requests
```

这些是通用命名占位，不是某产品的接口。实时显示账号只读指定设备的事件，上传账号只写获准的管理端主题，远程命令使用独立授权。主题名称本身不提供隔离，TLS 也不代替 ACL；是否允许跨设备订阅、冒用身份发布和广播，需要在有授权的测试环境分别验证。

订阅确认不总能说明主题一定有业务数据，也不能仅凭未收到数据判定 ACL 拒绝。需结合代理的授权结果、已知发布行为和精确主题对照。不要为排查方便长期给界面账号开放所有主题。

## 6. 用两条链路的对照证明修改范围

先在隔离环境定义一个无执行副作用的测试事件，带唯一 `event_id`，发布到专用测试主题且不保留。探针的设备名和测试 Topic 必须一致。测试环境可使用两套已授权的独立 Broker；不要直接向生产告警或命令主题注入测试。

第一轮让本地流程发布，分别观察本地订阅与管理端订阅。在没有同步规则的前提下，预期只有本地路径收到；若管理端也收到，先查桥接、应用转发或实际是否同一集群，而不是将它当成协议自动广播。

第二轮只修改实时订阅的配置。核对差异中没有上传凭据、地址、桥接方向和共享配置节点的连带变化，同时用另一条上传测试事件验证管理端的业务回执。若录像触发依赖管理端事件，还要单独验证对应消费者；实时界面恢复不能覆盖它的验收。

第三轮分别中断两边连接。本地断开应暴露实时提示不可用，管理端断开时应观察上传排队与恢复行为。再测试同事件重发、订阅重连、同 Client ID 冲突以及接收端处理失败。保留连接角色、测试事件号、各阶段结果和有限的等待预算，避免只有一句“没有报错”。

以上是建议的对照步骤，不是已经取得的现场结果。只读脚本只能定位到收消息这一层；业务解析、界面刷新、录像关联和最终存档还需要各自的证据。

## 结语

同名 Topic 收不到告警时，先确认发布与订阅是否处于同一逻辑消息服务，再检查连接身份、SUBACK、过滤条件与最终消费。把实时订阅拆成独立客户端，可以让改动更明确；上传与管理端同步是否继续可用，仍要通过依赖审计和两条链路的对照来证明。

这套方法适合区分“消息没有走到订阅入口”和“消息到了但业务没有处理”。它不替代持久化、业务幂等或控制系统的安全联锁，也不能从一次文字提示出现推导出整个告警闭环已经可靠。

## 参考资料

1. [MQTT 3.1.1 标准：连接身份、订阅、确认与主题过滤](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html)
2. [Paho Python 1.5.1 固定版本说明：网络循环与回调接口](https://github.com/eclipse-paho/paho.mqtt.python/blob/v1.5.1/README.rst)
3. [Paho Python 1.5.1 客户端实现：TLS、异步连接与订阅](https://github.com/eclipse-paho/paho.mqtt.python/blob/v1.5.1/src/paho/mqtt/client.py)
4. [Mosquitto 1.6.12 桥接配置手册](https://github.com/eclipse-mosquitto/mosquitto/blob/v1.6.12/man/mosquitto.conf.5.xml)
5. [Mosquitto 1.6.12 发布记录](https://mosquitto.org/blog/2020/08/version-1-6-12-released/)
