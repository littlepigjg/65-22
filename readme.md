# 文件同步引擎 —— 完整生命周期解读

---

## 一、全局概览：这个引擎是做什么的？

想象你有两个文件夹：`sync-source`（源目录）和 `sync-target`（目标目录）。你希望它们的内容始终一致——当你在源目录里新建、修改或删除文件时，目标目录也要跟着变；反过来也一样。

**文件同步引擎**就是一个自动完成这件事的后台程序。它通过以下方式工作：

1. **监听** 两个目录的文件变化
2. **判断** 变化是什么类型（新增 / 修改 / 删除）
3. **决策** 应该把文件从哪边复制到哪边，或者是否需要删除
4. **执行** 文件复制或删除操作
5. **记录** 每一次同步后的状态，供下次决策使用
6. **检测冲突** 当两边同时修改了同一个文件时，标记为冲突，等待人工处理

---

## 二、核心模块一览

| 模块 | 文件 | 职责 |
|------|------|------|
| **FileWatcher** | `server/src/modules/FileWatcher.ts` | 监听文件系统事件，发出变更通知 |
| **SyncEngine** | `server/src/modules/SyncEngine.ts` | 引擎中枢：接收变更、定时消费、协调整个同步流程 |
| **FileSyncer** | `server/src/modules/FileSyncer.ts` | 同步决策与执行：对比当前状态和历史状态，决定如何同步 |
| **SyncStateManager** | `server/src/modules/SyncStateManager.ts` | 状态持久化：将同步状态保存到磁盘，下次启动时可恢复 |
| **ConflictDetector** | `server/src/modules/ConflictDetector.ts` | 冲突检测：判断是否需要标记冲突 |
| **StateRecovery** | `server/src/modules/StateRecovery.ts` | 首次启动的安全恢复：无历史状态时扫描两侧文件 |
| **DiffComparer** | `server/src/modules/DiffComparer.ts` | 差异比较：逐行对比文件内容，支持合并 |
| **Storage** | `server/src/utils/storage.ts` | JSON 文件读写工具（配置、状态、记录、冲突） |
| **File Utils** | `server/src/utils/file.ts` | 文件操作工具（哈希计算、目录遍历、复制、删除） |

---

## 三、完整生命周期：从启动到运行

### 3.1 启动阶段

```
服务器启动 (index.ts)
    │
    ▼
initStorage()          ← 初始化 data/ 目录，创建默认配置文件
    │
    ▼
syncEngine.start()     ← 启动同步引擎
    │
    ├── 1. 订阅 fileWatcher 的 'change' 事件
    │      当 FileWatcher 发出变更时 → 推入 pendingChanges 队列
    │
    ├── 2. fileWatcher.start()   ← 启动文件监听器
    │      ├── 创建 sourceWatcher (chokidar 监听源目录)
    │      ├── 创建 targetWatcher (chokidar 监听目标目录)
    │      └── 启动静默路径定时清理器 (每 10 秒)
    │
    ├── 3. 设置定时器 (syncInterval 毫秒一次)
    │      当 pendingChanges 不为空时 → 调用 sync()
    │
    └── 4. initialSync()  ← 首次同步
           ├── 有历史状态？ → fullSync()（全量同步）
           └── 无历史状态？ → safeRecoverySync()（安全恢复）
```

#### 首次同步的两种路径

**有历史状态（fullSync）**：
- 扫描源目录和目标目录的所有文件
- 用 ConflictDetector 检测冲突
- 遍历所有路径，调用 FileSyncer.executeSync() 逐个同步
- 用 SyncStateManager 批量更新状态

**无历史状态（safeRecoverySync）**：
- 调用 StateRecovery.performSafeRecovery() 扫描两侧文件
- 内容完全相同的文件 → 直接纳入跟踪状态
- 内容不同的文件 → 标记为冲突，等待人工处理
- 只在一侧存在的文件 → 也标记为冲突
- **核心原则：首次启动绝不自动覆盖任何文件**

---

### 3.2 运行阶段——文件变更的处理流程

这是引擎最核心的日常运行流程。当用户在文件系统中修改了一个文件后，整条链路如下：

```
用户修改文件（如：在 source 目录编辑 hello.txt）
    │
    ▼
┌─────────────────────────────────────────────┐
│          FileWatcher (chokidar)              │
│                                              │
│  chokidar 检测到文件系统事件                   │
│  → 过滤忽略模式 (isIgnored)                   │
│  → 计算相对路径                               │
│  → 检查是否为静默路径 (isPathSilent)           │
│     ├── 是静默路径 → 跳过，递减 skip 计数      │
│     └── 不是静默路径 → 继续处理               │
│  → 将 chokidar 事件映射为 FileChangeEvent     │
│     (add/change/delete)                       │
│  → emit('change', event)                     │
└──────────────┬──────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────┐
│          SyncEngine                          │
│                                              │
│  监听 fileWatcher 的 'change' 事件            │
│  → pendingChanges.push(event)               │
│  → emit('fileChange', event) 通知前端        │
│                                              │
│  定时器触发 (每 syncInterval 毫秒)            │
│  → 如果 pendingChanges 不为空                │
│     → 调用 sync()                           │
└──────────────┬──────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────┐
│          SyncEngine.sync()                   │
│                                              │
│  1. 取出并清空 pendingChanges                │
│  2. 读取配置、同步状态、未解决冲突            │
│  3. 去重处理（同路径只处理一次）              │
│  4. 对每个变更：                              │
│     ├── 跳过已冲突路径                        │
│     ├── 获取 source 和 target 的文件状态      │
│     ├── ConflictDetector.detectConflicts()   │
│     │   ├── 有冲突 → 保存冲突，跳过此文件     │
│     │   └── 无冲突 → 继续                    │
│     ├── FileSyncer.executeSync()  ← 核心决策  │
│     └── 收集状态更新                          │
│  5. SyncStateManager.bulkUpdate()            │
│  6. emit('syncComplete')                     │
│  7. emit('statusChange')                     │
└─────────────────────────────────────────────┘
```

---

### 3.3 FileSyncer 的同步决策逻辑

FileSyncer 是同步决策的"大脑"。它根据**当前两侧文件状态**和**上一次同步的历史状态**，判断应该执行什么操作：

```
决策流程（decideSyncAction）：

源和目标都存在？
├── 哈希相同 → 无需操作（文件一致）
└── 哈希不同
    ├── 有历史状态？
    │   ├── 只有源变了 → 从源复制到目标（update, source-to-target）
    │   ├── 只有目标变了 → 从目标复制到源（update, target-to-source）
    │   ├── 两边都变了 → 冲突！不操作，需人工处理
    │   └── 都没变 → 无需操作
    └── 无历史状态 → 无法判断，需人工处理

只有源存在？
├── 无历史状态 或 历史状态不匹配 → 新文件，从源复制到目标（copy）
└── 历史状态匹配 → 目标端删除了，从源也删除（delete）

只有目标存在？
├── 无历史状态 或 历史状态不匹配 → 新文件，从目标复制到源（copy）
└── 历史状态匹配 → 源端删除了，从目标也删除（delete）

两侧都不存在但有历史状态？
└── 双方都删除了，清除状态记录（delete）
```

**关键洞察**：历史状态（lastState）是决策的基石。没有历史状态，引擎就无法区分"文件是新创建的"还是"对端删除了"，也无法判断"哪边改了"。

---

### 3.4 ConflictDetector 的冲突判定

```
冲突判定逻辑（checkConflict）：

1. 源和目标必须都存在
2. 源和目标的哈希必须不同
3. 对比历史状态：
   ├── 源变了 且 目标也变了 → 冲突！
   └── 只有一边变了 或 都没变 → 不是冲突
```

**为什么需要冲突检测？** 当两个用户同时修改了同一个文件的不同版本时，引擎不能擅自决定保留哪一版。冲突会被持久化到 `conflicts.json`，前端会展示冲突列表供用户选择。

---

### 3.5 SyncStateManager 的状态持久化

SyncStateManager 维护一个内存缓存 + 磁盘文件的双重机制：

```
SyncStateManager
    │
    ├── 内存缓存 (this.state)
    │   └── 首次访问时从磁盘加载，之后直接读缓存
    │
    ├── 磁盘持久化 (data/sync-state.json)
    │   └── 每次更新都写入磁盘
    │
    └── 核心数据结构 SyncState：
        {
          lastSyncTime: 1700000000000,   // 上次同步时间
          files: {
            "hello.txt": {               // 每个文件的状态
              path: "hello.txt",
              hash: "a1b2c3...",         // MD5 哈希
              size: 1024,                // 文件大小
              mtime: 1700000000000,      // 修改时间
              source: "source"           // 最后来自哪一侧
            }
          }
        }
```

**关键方法**：
- `getState()` — 读缓存，缓存为空则从磁盘加载
- `bulkUpdate()` — 批量增删改文件状态，一次写入磁盘
- `invalidateCache()` — 使缓存失效（冲突解决后使用）

---

## 四、静默路径机制——为什么需要它？

### 4.1 问题：无限循环

想象以下场景：

```
1. 用户在源目录修改了 hello.txt
2. FileWatcher 检测到变化 → 推入队列
3. SyncEngine 调用 sync()
4. FileSyncer 决定：从源复制到目标
5. 执行复制操作 → 目标目录的 hello.txt 被修改
6. FileWatcher 又检测到目标目录的变化 → 推入队列
7. SyncEngine 再次 sync()
8. FileSyncer 发现两边哈希相同 → 无操作（还好停了）
```

步骤 6 是多余的操作！更严重的情况是：如果同步操作本身导致文件被重写（即使内容相同，mtime 也会改变），chokidar 可能再次触发事件，形成无限循环。

### 4.2 解决方案：静默路径

**核心思想**：在执行同步操作之前，预先在 FileWatcher 中注册一个"静默路径"，告诉监听器："接下来的文件变化是我自己造成的，请忽略。"

```
执行同步前的操作：
                                    ┌─────────────────────┐
                                    │   FileWatcher        │
                                    │                      │
  addSilentPathBoth("hello.txt") ──→│  silentPaths Map:    │
  （注册静默路径，默认跳过 3 次）      │  "source:hello.txt"  │
                                    │  "target:hello.txt"  │
                                    │  各有 remainingSkips=3│
                                    └─────────────────────┘

执行同步操作 → 文件变化被 chokidar 捕获
                │
                ▼
        isPathSilent("hello.txt", "target") → true!
                │
                ▼
        跳过此事件，递减 remainingSkips (3→2)
        （因为一次复制可能触发多个事件：add + change 等）
```

### 4.3 静默路径的生命周期

```
addSilentPath(path, source, skips=3)
    │
    ├── 创建 SilentEntry {
    │     key: "source:hello.txt",
    │     expiresAt: 当前时间 + 30秒,
    │     remainingSkips: 3
    │   }
    │
    ├── 每次匹配到事件 → remainingSkips-- 
    │   ├── remainingSkips > 0 → 继续静默
    │   └── remainingSkips = 0 → 删除条目，恢复正常监听
    │
    ├── 超时自动过期 → 30 秒后无论剩余 skips 多少都删除
    │
    └── 定时清理器 (每 10 秒) → 扫描并删除所有过期条目
```

### 4.4 两个关键的静默路径使用场景

**场景 1：冲突解决（resolveConflict）**

```typescript
// SyncEngine.resolveConflict() 中：
fileWatcher.addSilentPathBoth(conflict.filePath, 10);  // 注册双侧静默，跳过10次

// 然后执行复制/写入操作...
// 完成后清理该路径的待处理变更
this.clearPendingChangesForPath(conflict.filePath);
```

冲突解决时使用更多的 skips（10 次），因为写入两侧文件会触发较多事件。

**场景 2：executeSilent 辅助方法**

```typescript
// FileWatcher 提供的便捷方法：
await fileWatcher.executeSilent("hello.txt", "both", async () => {
    // 在这里执行文件操作，变化会被自动忽略
});
```

---

## 五、事件协作机制——各模块如何通信

整个引擎使用 Node.js 的 `EventEmitter` 实现模块间的松耦合通信：

```
┌──────────────────────────────────────────────────────────────────┐
│                        事件流向图                                 │
│                                                                  │
│  FileWatcher                                                     │
│    │                                                             │
│    ├── emit('change', FileChangeEvent) ──→ SyncEngine 订阅      │
│    │                                       → 推入 pendingChanges │
│    │                                       → emit('fileChange') │
│    │                                                             │
│  SyncEngine                                                      │
│    │                                                             │
│    ├── emit('fileChange', event) ──────→ SSE 路由 → 前端        │
│    ├── emit('syncComplete') ───────────→ SSE 路由 → 前端        │
│    ├── emit('statusChange', status) ───→ SSE 路由 → 前端        │
│    ├── emit('conflict', conflict) ─────→ SSE 路由 → 前端        │
│    ├── emit('conflictResolved') ───────→ SSE 路由 → 前端        │
│    └── emit('safeRecoveryComplete') ───→ (内部日志)             │
│                                                                  │
│  SSE 路由 (routes/sync.ts)                                       │
│    │                                                             │
│    └── 将 SyncEngine 的事件转为 Server-Sent Events               │
│       推送到前端浏览器                                            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**前端 SSE 订阅**（`GET /api/sync/events`）：
- 前端通过 EventSource API 连接此端点
- 实时接收 `statusChange`、`fileChange`、`conflict`、`conflictResolved`、`syncComplete` 事件
- 无需轮询，服务端主动推送

---

## 六、完整时序图：从用户修改文件到前端收到通知

```
用户              文件系统           FileWatcher        SyncEngine        ConflictDetector    FileSyncer       SyncStateManager     前端(SSE)
 │                  │                  │                  │                   │                  │                  │                │
 │  修改 hello.txt  │                  │                  │                   │                  │                  │                │
 │─────────────────→│                  │                  │                   │                  │                  │                │
 │                  │  chokidar 事件    │                  │                   │                  │                  │                │
 │                  │─────────────────→│                  │                   │                  │                  │                │
 │                  │                  │ isPathSilent?    │                   │                  │                  │                │
 │                  │                  │─── NO ──────────→│                   │                  │                  │                │
 │                  │                  │ emit('change')   │                   │                  │                  │                │
 │                  │                  │                  │ push pendingChanges                  │                  │                │
 │                  │                  │                  │ emit('fileChange') │                  │                  │                │
 │                  │                  │                  │──────────────────────────────────────────────────────────────────────→│
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │  [定时器触发]      │                  │                  │                │
 │                  │                  │                  │ sync() 被调用     │                  │                  │                │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │ 读取配置和状态     │                  │                  │                │
 │                  │                  │                  │─────────────────────────────────────────────────────────────────────→│
 │                  │                  │                  │←──────────────────────────────────────────────────────────────────────│
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │ detectConflicts() │                  │                  │                │
 │                  │                  │                  │──────────────────→│                  │                  │                │
 │                  │                  │                  │←── 无冲突 ────────│                  │                  │                │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │ executeSync()     │                  │                  │                │
 │                  │                  │                  │──────────────────────────────────────→│                  │                │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │                   │        decideSyncAction()            │                │
 │                  │                  │                  │                   │        (对比当前状态与历史)           │                │
 │                  │                  │                  │                   │        决策: update source-to-target  │                │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │  copyFile()      │                  │                   │                  │                  │                │
 │                  │←──────────────────────────────────────────────────────────────────────────│                  │                │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │                   │    返回 SyncResult(成功)              │                │
 │                  │                  │                  │←──────────────────────────────────────│                  │                │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │ bulkUpdate(新状态) │                  │                  │                │
 │                  │                  │                  │─────────────────────────────────────────────────────────→│                │
 │                  │                  │                  │                   │                  │    写入 sync-state.json           │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │ emit('syncComplete')                 │                  │                │
 │                  │                  │                  │──────────────────────────────────────────────────────────────────────→│
 │                  │                  │                  │ emit('statusChange')                 │                  │                │
 │                  │                  │                  │──────────────────────────────────────────────────────────────────────→│
 │                  │                  │                  │                   │                  │                  │                │
 │                  │                  │                  │                   │                  │                  │                │
 │                  │  [注意：复制操作会触发 chokidar 事件]                    │                  │                  │                │
 │                  │  chokidar 事件    │                  │                   │                  │                  │                │
 │                  │─────────────────→│                  │                   │                  │                  │                │
 │                  │                  │ isPathSilent?    │                   │                  │                  │                │
 │                  │                  │─── YES ───→ 跳过！│                   │                  │                  │                │
 │                  │                  │ (递减 skip 计数) │                   │                  │                  │                │
 │                  │                  │                  │                   │                  │                  │                │
```

---

## 七、冲突解决流程

当 ConflictDetector 检测到冲突后，文件会被标记为冲突状态，同步引擎会跳过该文件，直到用户手动解决：

```
前端展示冲突列表
    │
    ▼
用户选择解决方案（source / target / merge）
    │
    ▼
POST /api/conflicts/:id/resolve
    │
    ▼
SyncEngine.resolveConflict()
    │
    ├── 清除该路径的待处理变更
    ├── addSilentPathBoth(filePath, 10)   ← 注册静默路径
    │
    ├── 根据解决方案执行操作：
    │   ├── 'source'  → copyFromSourceToTarget()
    │   ├── 'target'  → copyFromTargetToSource()
    │   └── 'merge'   → writeToBothSides(合并内容)
    │
    ├── 验证两侧哈希是否一致（不一致则重试读取）
    ├── 标记冲突为已解决 (storage.resolveConflict)
    ├── 更新同步状态 (syncStateManager.setFileStates)
    ├── 使缓存失效 (syncStateManager.invalidateCache)
    ├── 再次清除待处理变更（防止竞态）
    ├── 记录同步记录 (addSyncRecord)
    │
    ├── emit('conflictResolved')
    └── emit('statusChange')
```

---

## 八、数据流向汇总

```
                     ┌──────────────┐
                     │   用户操作    │
                     └──────┬───────┘
                            │ 修改文件
                            ▼
                     ┌──────────────┐
                     │   文件系统    │
                     └──────┬───────┘
                            │ chokidar 事件
                            ▼
              ┌──────────────────────────┐
              │      FileWatcher         │
              │  (过滤 → 静默检查 → 发射)  │
              └──────────┬───────────────┘
                         │ 'change' 事件
                         ▼
              ┌──────────────────────────┐
              │       SyncEngine         │
              │  (缓冲 → 定时消费 → 协调)  │
              └───┬──────────┬───────────┘
                  │          │
         冲突检测 │          │ 同步执行
                  ▼          ▼
     ┌──────────────┐  ┌──────────────┐
     │ConflictDetector│  │  FileSyncer  │
     │(检测+标记冲突) │  │(决策+执行操作) │
     └──────┬───────┘  └──────┬───────┘
            │                 │
            │    状态更新      │
            └────────┬────────┘
                     ▼
           ┌──────────────────┐
           │  SyncStateManager │
           │ (内存缓存+磁盘)   │
           └────────┬─────────┘
                    │ 写入 JSON
                    ▼
           ┌──────────────────┐
           │  sync-state.json │
           └──────────────────┘

同时：
  SyncEngine ──emit──→ SSE 路由 ──push──→ 前端浏览器
```

---

## 九、关键设计要点总结

### 1. 为什么用 pendingChanges 队列 + 定时消费，而不是实时处理？

文件系统事件可能在短时间内密集触发（比如保存文件时 chokidar 可能连续发出 add + change 事件）。如果每个事件都立即触发同步，会造成：
- 重复处理同一个文件
- 频繁的磁盘 I/O
- 可能的竞态条件

使用队列 + 定时消费（默认 5 秒间隔），可以**合并**同一文件的多次变更，只处理最终状态。

### 2. 为什么静默路径需要"跳过次数"而不是"只跳一次"？

一次文件复制操作可能触发多个 chokidar 事件：
- `add`（文件被创建）
- `change`（内容被写入）
- 有时甚至触发 `unlink` + `add`（某些系统上的原子写入策略）

默认跳过 3 次，确保所有由同步操作引起的事件都被过滤掉。

### 3. 为什么静默路径需要超时机制？

如果同步操作因为异常没有触发预期的事件，静默路径不应该永远存在。30 秒超时确保即使出现意外，监听器也能恢复正常工作。

### 4. 为什么首次启动要做安全恢复？

当引擎首次启动时，没有任何历史状态。此时如果两侧文件内容不同，引擎无法判断哪边是最新的——强行覆盖可能导致数据丢失。安全恢复策略是：**只跟踪相同的文件，不同的文件全部标记为冲突**，让用户自己决定。

### 5. 为什么 SyncStateManager 需要缓存？

每次 sync() 都需要读取当前状态，而状态文件可能较大。内存缓存避免了重复的磁盘读取。但缓存也需要在关键时刻失效（`invalidateCache()`），比如冲突解决后，确保下次读取到最新的磁盘状态。

---

## 十、配置说明

引擎配置保存在 `data/sync-config.json`：

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `sourceDir` | string | `./sync-source` | 源目录路径 |
| `targetDir` | string | `./sync-target` | 目标目录路径 |
| `syncInterval` | number | `5000` | 同步间隔（毫秒） |
| `ignoredPatterns` | string[] | `["node_modules", ".git", "*.tmp", "*.log"]` | 忽略的文件模式 |
| `autoResolve` | boolean | `false` | 是否自动解决冲突 |
| `conflictStrategy` | string | `"manual"` | 冲突解决策略 |

---

## 十一、数据文件说明

| 文件 | 内容 |
|------|------|
| `data/sync-state.json` | 同步状态（每个文件的哈希、大小、修改时间、来源） |
| `data/sync-records.json` | 同步操作记录（最近 100 条） |
| `data/conflicts.json` | 冲突列表（包含冲突双方版本信息、解决状态） |
| `data/sync-config.json` | 引擎配置 |
