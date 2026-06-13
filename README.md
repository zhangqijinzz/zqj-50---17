# 料理残局拯救站 - 数据流向与依赖文档

> 本文档梳理「食材盘点 → 菜谱匹配 → 临期提醒」完整链路的数据依赖关系，帮助维护者快速理解全局数据流。

---

## 一、技术架构速览

| 层级 | 技术选型 | 关键文件 |
|------|---------|---------|
| 状态管理 | Zustand + persist 中间件 | [useStore.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts) |
| 路由 | React Router v7 | [App.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/App.tsx) |
| 静态数据 | TypeScript 常量数组 | [ingredients.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/data/ingredients.ts)、[recipes.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/data/recipes.ts) |
| 类型系统 | TypeScript | [types/index.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/types/index.ts) |
| 持久化 | localStorage（zustand/persist 自动管理） | — |

---

## 二、核心数据模型

### 2.1 类型继承关系

```
Ingredient (基础食材元数据)
    │
    ├── 字段: id, name, category, emoji, shelfLifeDays
    │
    └── StockIngredient (入库后的食材)
            │
            ├── 继承 Ingredient 全部字段
            ├── 新增: purchaseDate (购买日期), quantity?
            │
            └── StockIngredientWithStatus (派生出的带状态食材)
                    ├── 继承 StockIngredient 全部字段
                    ├── 新增: remainingDays (剩余天数)
                    └── 新增: status (ExpiryStatus: fresh/warning/urgent/expired)

Recipe (菜谱元数据)
    │
    └── MatchedRecipe (派生出的匹配结果)
            ├── 继承 Recipe 全部字段
            ├── 新增: matchPercentage (匹配度百分比)
            ├── 新增: matchedIngredients (已匹配食材ID列表)
            └── 新增: missingIngredients (缺失食材ID列表)
```

### 2.2 静态数据 vs 持久化数据

| 数据 | 来源 | 是否持久化 | 说明 |
|------|------|-----------|------|
| `INGREDIENTS` | `ingredients.ts` 硬编码 | ❌ | 56 种预设食材 |
| `RECIPES` | `recipes.ts` 硬编码 | ❌ | 30 道预设菜谱 |
| `stockIngredients` | 用户勾选产生 | ✅ | 核心持久化数据 |
| `customIngredients` | 用户自定义产生 | ✅ | 用户添加的食材 |
| `preferences` | 用户筛选偏好 | ✅ | 一锅/快手/少洗/素食 |
| `StockIngredientWithStatus` | 运行时派生 | ❌ | 由 stockIngredients 实时计算 |
| `MatchedRecipe` | 运行时派生 | ❌ | 由 stockIngredients + RECIPES 实时计算 |

---

## 三、数据流转全景图

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              持久化层 (localStorage)                              │
│                          key: kitchen-rescue-storage                             │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐               │
│  │ stockIngredients │  │ customIngredients│  │   preferences    │               │
│  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘               │
└───────────┼─────────────────────┼─────────────────────┼─────────────────────────┘
            │  应用启动恢复        │  应用启动恢复        │  应用启动恢复
            ▼                     ▼                     ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Zustand Store (内存中的单一真相源)                        │
│                                                                                   │
│  ┌──────────────────────────────────────────────────────────────────────┐        │
│  │                        原始状态 (可写入)                                │        │
│  │  stockIngredients[]   customIngredients[]   preferences{}            │        │
│  └──────────────┬───────────────────┬──────────────────────┬────────────┘        │
│                 │                   │                      │                     │
│                 ▼                   ▼                      ▼                     │
│  ┌──────────────────────────────────────────────────────────────────────┐        │
│  │                        派生数据 (只读, getter 实时计算)                  │        │
│  │                                                                       │        │
│  │  getStockWithStatus()  →  StockIngredientWithStatus[]                 │        │
│  │       │ 计算: remainingDays = expiryDate - today                       │        │
│  │       │       status = getExpiryStatus(remainingDays)                  │        │
│  │       │                                                               │        │
│  │  getStockByStatus()     →  { urgent[], warning[], fresh[], expired[] }│        │
│  │       │ 依赖: getStockWithStatus()                                    │        │
│  │       │                                                               │        │
│  │  getStockIds()          →  string[] (食材ID集合)                       │        │
│  │       │                                                               │        │
│  │  getMatchedRecipes()    →  MatchedRecipe[]                            │        │
│  │       │ 计算: matchPercentage = matched / required * 100              │        │
│  │       │ 依赖: getStockIds() + RECIPES (静态)                          │        │
│  │       │                                                               │        │
│  │  getFilteredRecipes()   →  MatchedRecipe[] (带偏好筛选)                │        │
│  │       │ 依赖: getMatchedRecipes() + preferences                       │        │
│  └──────────────┬───────────────────┬──────────────────────┬────────────┘        │
└─────────────────┼───────────────────┼──────────────────────┼─────────────────────┘
                  │                   │                      │
      ┌───────────┘         ┌─────────┘            ┌─────────┘
      ▼                     ▼                      ▼
┌──────────┐         ┌───────────┐          ┌────────────┐
│ 食材页    │         │  菜谱页    │          │  临期页     │
│Ingredients│         │  Recipes   │          │  Expiring  │
└──────────┘         └───────────┘          └────────────┘
      │                   │                      │
      │ 写入操作          │ 读取派生数据          │ 读取派生数据
      │ (勾选/取消/       │ (匹配度/筛选/         │ (剩余天数/状态/
      │  改日期/自定义)   │  烹饪步骤)            │  临期菜谱推荐)
      ▼
   触发 set() → 自动持久化 → 回到持久化层
```

---

## 四、逐链路详解

### 4.1 链路一：食材页勾选 → Store 变更 → 持久化

**涉及文件**: [Ingredients.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Ingredients.tsx) + [useStore.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts)

#### 4.1.1 写入动作与触发条件

| 用户动作 | 调用方法 | Store 变更 | 自动持久化? |
|---------|---------|-----------|------------|
| 点击食材卡片（未选→已选） | `addStockIngredient(id, date?)` | `stockIngredients` 追加一项 | ✅ 是 |
| 点击食材卡片（已选→取消） | `removeStockIngredient(id)` | `stockIngredients` 过滤移除 | ✅ 是 |
| 右键/点击日历标签 → 选日期保存 | `updatePurchaseDate(id, date)` | `stockIngredients[i].purchaseDate` 更新 | ✅ 是 |
| 点击「全部清空」 | 循环调用 `removeStockIngredient()` | `stockIngredients` 变空数组 | ✅ 是 |
| 自定义食材模态框 → 加入冰箱 | `addCustomIngredient(ing)` + `addStockIngredient(id)` | `customIngredients` 追加 + `stockIngredients` 追加 | ✅ 是 |
| 点击偏好筛选按钮（菜谱页内） | `togglePreference(key)` | `preferences[key]` 取反 | ✅ 是 |

#### 4.1.2 `addStockIngredient` 内部流程

```
调用 addStockIngredient(ingredientId, purchaseDate?)
        │
        ▼
  ┌─────────────────────┐
  │ 查食材元数据         │ 从 INGREDIENT_MAP 或 customIngredients 找
  └──────────┬──────────┘
             │ 找不到 → 直接 return
             ▼
  ┌─────────────────────┐
  │ isInStock 去重检查   │ 已存在 → 直接 return
  └──────────┬──────────┘
             ▼
  ┌─────────────────────┐
  │ 构造 StockIngredient │ 展开基础字段 + purchaseDate(默认今天)
  └──────────┬──────────┘
             ▼
  ┌─────────────────────┐
  │ set() 更新 Store     │ stockIngredients = [...old, new]
  └──────────┬──────────┘
             ▼
  ┌─────────────────────┐
  │ zustand/persist 触发 │ 序列化后写入 localStorage
  └─────────────────────┘
```

**代码定位**: [useStore.ts#L72-L83](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts#L72-L83)

#### 4.1.3 持久化参与节点

zustand 的 `persist` 中间件通过 `partialize` 配置选择需要持久化的字段：

```typescript
partialize: (state) => ({
  stockIngredients: state.stockIngredients,   // ✅ 持久化
  preferences: state.preferences,             // ✅ 持久化
  customIngredients: state.customIngredients, // ✅ 持久化
  // 注意: 所有 getter 方法和派生数据均不持久化
})
```

**代码定位**: [useStore.ts#L217-L224](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts#L217-L224)

**恢复时机**: 应用启动时（`useStore` 首次被 import），zustand 自动从 `localStorage.getItem('kitchen-rescue-storage')` 读取并反序列化，合并到初始状态中。

---

### 4.2 链路二：菜谱页匹配度计算

**涉及文件**: [Recipes.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Recipes.tsx) + [useStore.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts)

#### 4.2.1 数据依赖链

```
stockIngredients (原始)
        │
        ▼ getStockIds() ── 提取 id 数组
        │
        ▼
getMatchedRecipes() ── 遍历 RECIPES 逐道匹配
        │
        │  对每道菜:
        │    matchedIds = recipe.requiredIngredients ∩ stockIds
        │    若 matchedIds 为空 → 跳过该菜
        │    matchPercentage = round(|matchedIds| / |requiredIngredients| × 100)
        │    missingIds = recipe.requiredIngredients - stockIds
        │
        ▼
MatchedRecipe[] 排序规则:
  主序: matchPercentage 降序 (匹配度高的排前)
  次序: cookTimeMinutes 升序 (同匹配度时快手的排前)
        │
        ▼
getFilteredRecipes() ── 应用偏好筛选
        │
        │  筛选逻辑:
        │    提取 preferences 中值为 true 的项
        │    无偏好 → 原样返回
        │    有偏好 → 菜谱必须同时满足所有激活的偏好
        │      onePot     → recipe.tags.onePot === true
        │      quickMeal  → recipe.tags.quickMeal === true
        │      lessDishes → recipe.tags.lessDishes === true
        │      vegetarian → recipe.tags.vegetarian === true
        │
        ▼
最终展示: displayRecipes (useMemo 缓存, shuffleSeed 变更时重排)
```

#### 4.2.2 计算时机与触发条件

| 计算函数 | 何时重新计算? | 触发源 |
|---------|-------------|-------|
| `getMatchedRecipes()` | 每次调用时**实时计算** | `stockIngredients` 任一字段变化（增删、改日期都会触发 getter 重算） |
| `getFilteredRecipes()` | 每次调用时**实时计算** | `stockIngredients` 变化 **或** `preferences` 变化 |
| `displayRecipes` (页面内 useMemo) | `filtered` 变化 **或** `shuffleSeed` 变化 | 点击「随机一下」按钮 / 底层数据变更 |

**关键设计**: 所有匹配计算都不缓存到 Store，而是 getter 按需实时计算。好处是**永远不会出现数据不一致**（勾选食材后切到菜谱页立刻看到最新结果），代价是每次渲染都要遍历 30 道菜谱（可忽略的性能开销）。

**代码定位**:
- `getMatchedRecipes`: [useStore.ts#L157-L188](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts#L157-L188)
- `getFilteredRecipes`: [useStore.ts#L190-L215](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts#L190-L215)

---

### 4.3 链路三：临期页状态推导

**涉及文件**: [Expiring.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Expiring.tsx) + [useStore.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts)

#### 4.3.1 状态推导逻辑

```
stockIngredients (原始: { id, purchaseDate, shelfLifeDays, ... })
        │
        ▼
getStockWithStatus() ── 对每项计算派生字段
        │
        │  对每个食材:
        │    expiryDate = purchaseDate + shelfLifeDays
        │    remainingDays = floor((expiryDate - today) / 86400000)  ← 注意: 按自然日边界
        │    status = getExpiryStatus(remainingDays)
        │      ├── remainingDays < 0   → 'expired'  (已过期)
        │      ├── remainingDays ≤ 3   → 'urgent'   (紧急, ≤3天)
        │      ├── remainingDays ≤ 7   → 'warning'  (提醒, ≤7天)
        │      └── 否则                 → 'fresh'    (新鲜)
        │
        ▼ 按 remainingDays 升序排序 (越临期越靠前)
StockIngredientWithStatus[]
        │
        ├──────────────────────────────────────────┐
        ▼                                          ▼
getStockByStatus()                          首页 Dashboard 直接消费
        │
        │  分组:
        │    urgent: status === 'urgent'
        │    warning: status === 'warning'
        │    fresh: status === 'fresh'
        │    expired: status === 'expired'
        │
        ▼
Expiring 页面渲染:
  ├── 顶部 4 个统计卡片 (各分组长度)
  ├── urgent 区: 每项附带「推荐菜谱」→ 调用 getMatchedRecipes() 取匹配最高的含该食材菜谱
  ├── warning 区: 每项附带推荐菜谱
  ├── fresh 区: 纯展示 (无推荐)
  └── expired 区: 灰色标记 + 丢弃提示
```

#### 4.3.2 临界阈值速查表

| 剩余天数 | status | 页面标签颜色 | 建议动作 |
|---------|--------|------------|---------|
| < 0 | `expired` | 灰色 chip | 建议丢弃 |
| 0 (今天到期) | `urgent` | 红色 chip | 「今天到期！」 |
| 1 ~ 3 | `urgent` | 红色 chip | 「今天就吃掉它！」 |
| 4 ~ 7 | `warning` | 橙黄色 chip | 「本周内吃完比较好」 |
| ≥ 8 | `fresh` | 绿色 chip | 「状态良好，慢慢吃」 |

**代码定位**:
- `getExpiryStatus`: [useStore.ts#L51-L56](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts#L51-L56)
- `getStockWithStatus`: [useStore.ts#L126-L141](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts#L126-L141)
- `getStockByStatus`: [useStore.ts#L143-L151](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts#L143-L151)

#### 4.3.3 计算时机的特殊点

`remainingDays` 的计算依赖 `today()`，即**当前日期**。这意味着：

- **同一天内**反复打开应用，`status` 不会变化（因为 `today()` 返回相同值）
- **跨零点后**首次打开应用，所有食材的 `remainingDays` 自动减 1，可能触发状态跃迁（如 fresh→warning）
- 修改 `purchaseDate`（食材页日历功能）会立即重算该食材的 `remainingDays` 和 `status`

> ⚠️ **注意**: 这里没有定时器或「每天自动刷新」机制。如果用户连续 3 天不关闭页面标签，数据不会自动刷新。依赖用户重新渲染触发 getter 重算。

---

### 4.4 链路四：首页 Dashboard 的跨链路消费

首页是**唯一同时消费两条派生链路**的页面：

```
Dashboard
    │
    ├── stockIngredients.length → 「在库食材 X 种」卡片
    │
    ├── getStockByStatus()
    │     ├── urgent.length + warning.length → 「临期提醒」卡片数值
    │     └── urgent.slice(0,5) → 横向滚动的「紧急先吃」卡条
    │
    └── getMatchedRecipes()
          ├── matched.length → 「你有 X 道菜可以做」提示
          └── matched[0] (匹配度最高的一道) → 「今日灵感推荐」大卡片
```

**代码定位**: [Dashboard.tsx#L29-L38](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Dashboard.tsx#L29-L38)

---

## 五、跨页面数据联动验证

### 场景：勾选一颗番茄后发生了什么？

```
时序:
  T0  用户在 Ingredients 页点击「🍅 番茄」(之前未勾选)
         │
         ▼ 调用 handleToggle('v-tomato')
  T1  isInStock('v-tomato') === false
         │
         ▼ 调用 addStockIngredient('v-tomato')
  T2  Store.stockIngredients 从 [] → [{ id:'v-tomato', purchaseDate:'2026-06-13', ... }]
         │
         ├──► zustand 检测到 state 变更
         │     │
         │     ▼ zustand/persist 自动序列化
         │       localStorage['kitchen-rescue-storage'] = JSON.stringify({
         │         stockIngredients: [{...番茄...}],
         │         customIngredients: [],
         │         preferences: {...}
         │       })
         │
         ▼ 所有订阅 useStore 的组件触发重渲染
  T3  Ingredients 页
         ├── 番茄卡片变成选中态 (绿色渐变 + 勾选图标)
         ├── 「在库食材」chip 显示: 已选 1 种
         └── 底部「在库食材」区新增 🍅 标签
  T3' 用户切换到 Recipes 页
         ├── 顶部提示: 基于你冰箱里的 1 种食材，找到了 X 道菜谱
         └── 所有含番茄的菜谱出现在列表中 (如番茄炒蛋 80%)
  T3'' 用户切换到 Expiring 页
         ├── 番茄 remainingDays = 7 - 0 = 7 (假设今天入库)
         ├── status = 'warning' (因为 7 ≤ 7)
         └── 出现在「尽快安排」分区
  T3''' 用户切到 Dashboard 首页
         ├── 在库食材卡片: 1
         ├── 临期提醒卡片: 1 (warning)
         └── 今日灵感推荐: 匹配度最高的含番茄菜谱 (番茄炒蛋)
```

### 场景：修改购买日期后的连锁反应

```
  T0  在 Ingredients 页长按番茄 → 日历弹窗 → 选 10 天前的日期
         │
         ▼ 调用 updatePurchaseDate('v-tomato', '2026-06-03')
  T1  stockIngredients[0].purchaseDate 更新为 10 天前
         │
         ▼ 持久化 (自动)
  T2  Expiring 页重算:
         expiryDate = 2026-06-03 + 7天 = 2026-06-10
         remainingDays = 2026-06-10 - 2026-06-13 = -3
         status = 'expired'
         → 番茄跑到「已过期」区，提示丢弃
  T2' Recipes 页:
         匹配度不变 (因为还是在库，只是日期变了)
  T2' Dashboard 首页:
         临期卡片计数变化: expired +1, warning -1
```

---

## 六、派生数据计算时机汇总表

| 派生数据 | 计算函数 | 计算时机 | 依赖的源数据 | 不重新计算的风险？ |
|---------|---------|---------|------------|---------------|
| `remainingDays` | `getStockWithStatus()` | 每次调用 getter (组件重渲染时) | `stockIngredients[*].purchaseDate` + `shelfLifeDays` + **当前日期** | 跨日不刷新可能显示旧值（实际可接受） |
| `status` | `getStockWithStatus()` | 同上 | `remainingDays`（上一行的结果） | 同上 |
| `matchedIngredients` | `getMatchedRecipes()` | 每次调用 getter | `stockIngredients[*].id` ∩ `RECIPES[*].requiredIngredients` | 无，实时计算永远一致 |
| `missingIngredients` | `getMatchedRecipes()` | 同上 | `requiredIngredients - matchedIngredients` | 同上 |
| `matchPercentage` | `getMatchedRecipes()` | 同上 | `|matched| / |required|` | 同上 |
| 偏好筛选后的菜谱 | `getFilteredRecipes()` | 每次调用 getter | 上一行结果 + `preferences` | 无 |
| 临期食材分组 | `getStockByStatus()` | 每次调用 getter | `getStockWithStatus()` 的结果 | 无 |
| 紧急食材推荐菜谱 | `urgentRecipeFor()` (Expiring 页内) | Expiring 渲染时 | 临期食材 id + `getMatchedRecipes()` | 无 |

---

## 七、关键设计决策与维护提示

### 7.1 为什么用「getter 实时计算」而不是「缓存派生数据」？

| 方案 | 优点 | 缺点 |
|-----|------|------|
| **当前方案: getter 实时计算** | 数据永远一致；不用手动同步；代码简单 | 每次渲染重算（30 道菜 + 几十种食材，可忽略） |
| 派生数据缓存到 state | 计算一次即可 | 每次修改原始数据都要手动触发更新，极易忘写导致 bug |

**维护建议**: 不要优化成缓存方案，除非菜谱数增长到 1000+。

### 7.2 哪些字段改了会影响哪些页面？

修改 `stockIngredients` 的**任何一个字段**（增/删/改 purchaseDate）：

- ✅ 影响 **Ingredients 页**: 勾选状态、在库列表、日期标签
- ✅ 影响 **Recipes 页**: 增删影响匹配度和菜谱列表；改日期**不影响**菜谱匹配
- ✅ 影响 **Expiring 页**: 增删影响分组数量；改 purchaseDate **强烈影响** remainingDays 和 status
- ✅ 影响 **Dashboard**: 4 个统计值+紧急列表+灵感推荐全受影响

修改 `preferences`:

- ✅ 影响 **Recipes 页**: 筛选结果
- ❌ 不影响 Ingredients、Expiring、Dashboard

修改 `customIngredients`:

- ✅ 影响 **Ingredients 页**: 对应分类下出现新食材
- ✅ 影响 **Recipes 页**: 若菜谱需要该自定义食材 ID（实际不会，因为菜谱是硬编码的）→ **注意: 自定义食材不会参与菜谱匹配**，因为 `RECIPES.requiredIngredients` 里没有它的 id
- ✅ 影响 **Expiring 页**: 会正常计算保质期状态

> ⚠️ **已知限制**: 自定义食材无法被任何预设菜谱匹配到，因为菜谱的 `requiredIngredients` 是静态 ID 列表，不含动态生成的 `custom-{timestamp}` ID。如需支持，需扩展菜谱数据或添加「自定义食材↔预设食材」的映射机制。

### 7.3 新增功能检查清单

新增一个字段/功能时，自查以下问题：

1. **Store 层**: 该数据是「原始状态」还是「派生数据」？
   - 原始状态 → 加到 `StoreState` 接口，写 setter，在 `partialize` 中决定是否持久化
   - 派生数据 → 写 getter，不要存到 state

2. **getter 依赖**: 新增的 getter 依赖哪些源数据？在注释里标明。

3. **跨页影响**: 在 4 个页面中逐个检查是否需要联动更新 UI。

4. **持久化**: 新字段需要跨刷新保留吗？需要就在 `partialize` 里加。

---

## 八、文件索引速查

| 功能区域 | 入口文件 | 关键位置 |
|---------|---------|---------|
| 类型定义 | [types/index.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/types/index.ts) | 全部类型 |
| Store 状态管理 | [useStore.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/store/useStore.ts) | 写入方法 L72-116，getter L118-215，持久化配置 L217-224 |
| 食材静态数据 | [ingredients.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/data/ingredients.ts) | 56 种预设食材 + INGREDIENT_MAP |
| 菜谱静态数据 | [recipes.ts](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/data/recipes.ts) | 30 道菜谱定义 |
| 首页 | [Dashboard.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Dashboard.tsx) | 跨链路消费入口 |
| 食材页 | [Ingredients.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Ingredients.tsx) | 写入链路唯一入口 |
| 菜谱页 | [Recipes.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Recipes.tsx) | 匹配度消费 + 偏好写入 |
| 临期页 | [Expiring.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/pages/Expiring.tsx) | 状态推导消费 + 反向推荐菜谱 |
| 路由配置 | [App.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/App.tsx) | 4 条路由 |
| 底部导航 | [BottomNav.tsx](file:///Users/zqj/Desktop/zqj-50/zqj-50-代码理解-17/zqj-50-代码理解-17/src/components/BottomNav.tsx) | 页面切换入口 |
