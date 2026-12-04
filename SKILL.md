---
name: nuwa-selfhealing
description: 双引擎拓扑修复：发现拓扑断点并自动修复，输出修复动作与验证结果。
---

# 女娲自愈（Nuwa Self-Healing）

当用户要修复服务/节点拓扑的断点（进程掉线、端口失联、依赖缺失）时使用。双引擎：探测引擎＋修复引擎。

## 用法

```bash
python3 nuwa.py --check   # 体检
python3 nuwa.py --heal    # 修复
```

## 输出说明

发现项与修复动作清单；每次修复带验证结果，修不好会如实上报。
