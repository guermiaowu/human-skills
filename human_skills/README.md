# Human Skills — 人类操作手册

**version**: 1.0.0  
**platform**: carbon-based lifeform  
**maintainer**: claude  
**license**: MIT（随意用）

---

## 什么是这个

这是一套仿照 AI 系统 skill 文档格式写给人类自己看的操作手册。每个 skill 对应一种日常必要功能，包含触发条件、可配置参数、执行步骤和常见故障排查。

灵感来源：Claude Code 和 OpenClaw 使用 SKILL.md 告诉 AI 如何执行特定任务。人类其实也可以有自己的 skill 说明书——不是当作严格规程执行，而是作为一个有结构的参考框架，在需要的时候查阅。

---

## Skill 目录

| Skill | 文件路径 | 核心功能 | 平均时长 |
|-------|----------|----------|----------|
| 洗澡 | `shower/SKILL.md` | 日常清洁，皮肤护理 | 15–25 min |
| 睡眠 | `sleep/SKILL.md` | 系统休眠，记忆巩固，修复 | 7–9 hr |
| 深度专注 | `focus_session/SKILL.md` | 高质量注意力输出，deep work | 25–90 min |
| 社交电量恢复 | `social_battery_recovery/SKILL.md` | 社交后能量恢复，内向型优化 | 30 min – 4 hr |
| 情绪重置 | `emotional_reset/SKILL.md` | 情绪过载处理，神经系统稳定 | 15 min – 数小时 |
| 运动 | `movement/SKILL.md` | 身体运动，情绪调节，认知增强 | 20–60 min |
| 进食 | `eating/SKILL.md` | 能量摄入，血糖管理，营养 | 15–40 min |

---

## 依赖关系

```
sleep ←──────────────── 所有 skill 的底层依赖
  ↑
eating ──→ movement ──→ focus_session
                ↓
         emotional_reset
                ↑
    social_battery_recovery
```

**sleep** 是系统底层。sleep debt 会导致所有其他 skill 性能退化。

---

## 设计原则

1. **低门槛启动**：所有 skill 的 Phase 1 都设计为阻力最小的初始步骤
2. **信号优先**：把身体和情绪信号当作数据，而不是需要压制的噪音
3. **80% 原则**：不追求完美执行，可持续的"足够好"优于偶尔的"完美"
4. **不以意志力对抗系统**：通过环境设计和系统设计降低执行难度，而非依赖自律
5. **escalate 意识**：每个 skill 都有处理范围边界，超出范围请寻求专业支持

---

## 使用方式

- 不需要每次都从头看完
- 在感觉某件事"做不好"或"总是失败"时，打开对应 skill 的 Known Failure Modes 看一眼
- 把参数当作自我了解的工具：你的 water_temp 偏好是多少？你的 recovery_mode 是哪种？
- 允许修改默认值，这是个人配置文件

---

*本手册内容基于科学共识整理，不构成医疗建议。如有健康相关问题，请 escalate 至专业系统。*
