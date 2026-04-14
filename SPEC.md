# 数字生命自动演进系统 - 技术规格书

> **核心哲学**：别写脚本，让数字自己讲故事。

---

## 1. 系统概述

### 1.1 设计目标

构建一个**纯数值驱动**的数字生命系统，实现：
- **自主行为**：数字生命在没有用户交互时自主生活、行动
- **记忆与成长**：随时间积累经验、改变性格
- **社交网络**：多个数字生命之间的互动、关系演变
- **涌现叙事**：从数值碰撞中自然产生故事

### 1.2 核心原则

| 原则 | 说明 |
|------|------|
| **数值透明** | 一切行为都有数字可追溯，无黑箱 |
| **涌现优先** | 不预设剧本，让机制自己产生故事 |
| **分层解耦** | 各系统独立但联动，便于调试和扩展 |

---

## 2. 性格系统 (Personality System)

### 2.1 性格特质 (Facets)

共 **30 项**核心特质，每项数值范围 `0-100`，`50` 为中间值。

```typescript
interface PersonalityFacets {
  // 情感倾向
  lovePropensity: number;        // 恋爱倾向
  cheerPropensity: number;       // 快乐倾向
  depressionPropensity: number;  // 抑郁倾向
  angerPropensity: number;       // 愤怒倾向
  anxietyPropensity: number;     // 焦虑倾向
  
  // 社交特质
  friendliness: number;          // 友善度
  politeness: number;            // 礼貌
  trust: number;                 // 信任
  gregariousness: number;        // 合群
  assertiveness: number;         // 果断
  bashfulness: number;           // 害羞
  
  // 意志特质
  bravery: number;               // 勇气
  confidence: number;            // 自信
  perseverance: number;          // 坚韧
  stressVulnerability: number;   // 抗压脆弱度
  
  // 道德特质
  altruism: number;              // 利他心
  cruelty: number;               // 残忍
  vengefulness: number;          // 报复心
  gratitude: number;             // 感恩
  
  // 认知特质
  curiosity: number;             // 好奇心
  imagination: number;           // 想象力
  openMindedness: number;        // 开放性
  perfectionism: number;         // 完美主义
  
  // 活动特质
  activityLevel: number;         // 活跃度
  excitementSeeking: number;     // 寻求刺激
  singleMindedness: number;      // 专注
  
  // 自我特质
  ambition: number;              // 野心
  vanity: number;                // 虚荣
  modesty: number;               // 谦逊
}
```

### 2.2 价值观 (Values)

共 **15 项**核心价值观，每项数值范围 `-50 ~ +50`。

```typescript
interface PersonalityValues {
  // 人际关系
  family: number;          // 家庭
  friendship: number;      // 友谊
  romance: number;         // 浪漫
  
  // 社会秩序
  law: number;             // 法律
  tradition: number;       // 传统
  fairness: number;        // 公平
  
  // 个人追求
  knowledge: number;       // 知识
  art: number;             // 艺术
  craftsmanship: number;   // 工匠精神
  skill: number;           // 技能
  
  // 生活态度
  harmony: number;         // 和谐
  independence: number;    // 独立
  leisure: number;         // 闲暇
  competition: number;     // 竞争
  sacrifice: number;       // 牺牲
}
```

### 2.3 人生目标 (Goals)

```typescript
type GoalType = 
  | 'FIND_LOVE'           // 找到真爱
  | 'START_FAMILY'        // 组建家庭
  | 'MASTER_SKILL'        // 精通技能
  | 'CREATE_ART'          // 创作艺术
  | 'GAIN_STATUS'         // 获得地位
  | 'MAKE_DISCOVERY'      // 做出发现
  | 'BUILD_WEALTH'        // 积累财富
  | 'HELP_OTHERS'         // 帮助他人
  | 'SEE_WORLD'           // 游历世界
  | 'ACHIEVE_PEACE';      // 获得内心平静

interface Goal {
  type: GoalType;
  priority: number;        // 优先级 1-100
  progress: number;        // 进度 0-100
  achieved: boolean;       // 是否达成
}
```

---

## 3. 情绪系统 (Emotion System)

### 3.1 情绪类型

共 **40 种**情绪类型：

```typescript
type EmotionType =
  // 正面情绪
  | 'BLISS' | 'EUPHORIA' | 'ELATION' | 'JOY' | 'HAPPINESS'
  | 'CONTENTMENT' | 'SATISFACTION' | 'PRIDE' | 'GRATITUDE'
  | 'LOVE' | 'AFFECTION' | 'AMUSEMENT' | 'RELIEF' | 'HOPE'
  | 'INTEREST' | 'CURIOSITY' | 'ADMIRATION' | 'NOSTALGIA'
  | 'PEACE' | 'EXCITEMENT'
  
  // 负面情绪
  | 'HORROR' | 'TERROR' | 'ANGUISH' | 'GRIEF' | 'DESPAIR'
  | 'RAGE' | 'ANGER' | 'FRUSTRATION' | 'ANXIETY' | 'FEAR'
  | 'DREAD' | 'SADNESS' | 'MELANCHOLY' | 'GUILT' | 'SHAME'
  | 'EMBARRASSMENT' | 'DISGUST' | 'CONTEMPT' | 'JEALOUSY'
  | 'LONELINESS' | 'BOREDOM';

interface Emotion {
  type: EmotionType;
  intensity: number;      // 强度 1-100
  duration: number;       // 持续时间（游戏刻）
  source: string;         // 触发来源
}
```

### 3.2 情绪强度计算

**核心公式**：

```
情绪强度 = 事件基础强度 × 性格乘数 / Divider
```

**Divider 表**：

| Divider | 冲击等级 | 正面情绪 | 负面情绪 |
|:-------:|:--------:|:--------:|:--------:|
| 1 | 极强 | BLISS, EUPHORIA | HORROR, ANGUISH, GRIEF |
| 2 | 很强 | ELATION, JOY | TERROR, DESPAIR, RAGE |
| 4 | 中等 | CONTENTMENT, PRIDE | ANXIETY, FRUSTRATION |
| 8 | 微弱 | SATISFACTION, AMUSEMENT | BOREDOM, EMBARRASSMENT |

---

## 4. 记忆系统 (Memory System)

### 4.1 三级漏斗结构

```typescript
interface Memory {
  id: string;
  type: string;              // 事件类型
  group: string;             // 记忆分组
  emotion: EmotionType;      // 关联情绪
  intensity: number;         // 情绪强度
  timestamp: number;         // 发生时间
  description: string;       // 描述
  tier: 'SHORT_TERM' | 'LONG_TERM' | 'CORE';
  revisitCount: number;      // 被回想次数
}

interface MemorySystem {
  shortTerm: Memory[];       // 短期记忆（最多8条）
  longTerm: Memory[];        // 长期记忆（最多8条）
  core: Memory[];            // 核心记忆（无上限）
}
```

### 4.2 记忆晋升规则

- **短期 → 长期**：存满 1 年后，强度竞争晋升
- **长期 → 核心**：回想时有 1/3 概率，仅限特定事件类型
- **核心记忆**：永久改变性格特质

---

## 5. 压力系统 (Stress System)

### 5.1 双轨压力模型

```typescript
interface StressState {
  shortTermStress: number;   // -100,000 到 +100,000
  longTermStress: number;    // -50,000 到 +120,000
  status: StressStatus;
}

type StressStatus = 
  | 'ECSTATIC'     // 狂喜
  | 'HAPPY'        // 开心
  | 'CONTENT'      // 满足
  | 'FINE'         // 正常
  | 'UNHAPPY'      // 不开心
  | 'STRESSED'     // 压力大
  | 'HAGGARD'      // 憔悴
  | 'HARROWED';    // 极度痛苦
```

### 5.2 崩溃机制

当短期和长期压力都高时，可能触发崩溃：

| 崩溃类型 | 触发条件 | 表现 |
|----------|----------|------|
| TANTRUM | 愤怒倾向高 | 暴走 |
| DEPRESSION | 抑郁倾向高 | 抑郁 |
| OBLIVIOUS | 焦虑倾向高 | 恍惚 |
| BERSERK | 愤怒倾向极高 | 狂暴 |

---

## 6. 需求系统 (Need System)

### 6.1 需求类型

```typescript
type NeedType =
  | 'SOCIAL'        // 社交需求
  | 'PRIVACY'       // 独处需求
  | 'CREATIVE'      // 创作需求
  | 'LEARNING'      // 学习需求
  | 'ROMANCE'       // 恋爱需求
  | 'FAMILY'        // 家庭需求
  | 'ACHIEVEMENT'   // 成就需求
  | 'RELAXATION'    // 放松需求
  | 'EXCITEMENT'    // 刺激需求
  | 'ALTRUISM';     // 利他需求

interface Need {
  type: NeedType;
  intensity: number;      // 需求强度 1-100
  satisfaction: number;   // 满足度 0-400
  decayRate: number;      // 衰减速率
}
```

### 6.2 专注度系统

需求未满足会影响专注度，进而影响行为效率：

| 专注状态 | 满足度 | 技能修正 |
|----------|--------|----------|
| UNFETTERED | ≥95% | +50% |
| FOCUSED | ≥80% | +20% |
| NORMAL | ≥50% | 0% |
| DISTRACTED | ≥25% | -20% |
| BADLY_DISTRACTED | <25% | -50% |

---

## 7. 社交系统 (Social System)

### 7.1 关系类型

```typescript
type RelationshipType =
  | 'STRANGER'       // 陌生人
  | 'ACQUAINTANCE'   // 熟人
  | 'FRIEND'         // 朋友
  | 'CLOSE_FRIEND'   // 密友
  | 'BEST_FRIEND'    // 挚友
  | 'LOVER'          // 恋人
  | 'SPOUSE'         // 配偶
  | 'FAMILY'         // 家人
  | 'RIVAL'          // 对手
  | 'ENEMY';         // 敌人

interface Relationship {
  targetId: string;
  type: RelationshipType;
  affinity: number;        // 好感度 -100 到 +100
  compatibility: number;   // 性格兼容度 -50 到 +50
  interactions: number;    // 互动次数
}
```

### 7.2 性格兼容度计算

```
兼容度 = Σ(相似特质: 50-差值) + Σ(互补特质: 差值) + Σ(价值观: 50-差值)
```

---

## 8. 时间引擎 (Time Engine)

### 8.1 时间结构

```typescript
interface WorldTime {
  year: number;
  month: number;        // 1-12
  day: number;          // 1-30
  hour: number;         // 0-23
  minute: number;       // 0-59
  totalTicks: number;   // 总tick数
  season: Season;
  isDaytime: boolean;
}

type Season = 'SPRING' | 'SUMMER' | 'AUTUMN' | 'WINTER';
```

### 8.2 时间倍率

支持可配置的时间倍率（1x ~ 1000x），让模拟可以加速进行。

---

## 9. 实现路线图

### Phase 1: 核心框架 (Week 1-2)
- 项目初始化
- 时间引擎实现
- 基础数据结构

### Phase 2: 性格与情绪 (Week 3-4)
- 性格系统
- 情绪计算引擎
- 事件处理

### Phase 3: 记忆与压力 (Week 5-6)
- 三级记忆系统
- 双轨压力系统
- 崩溃机制

### Phase 4: 需求与行为 (Week 7-8)
- 需求派生系统
- 行为决策引擎

### Phase 5: 社交系统 (Week 9-10)
- 关系管理
- 社交互动生成

### Phase 6: 界面与可视化 (Week 11-12)
- CLI 界面
- Web Dashboard
- 事件日志

---

*文档版本: 1.0.0*
*最后更新: 2026-04-15*
