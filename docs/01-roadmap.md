# 天枢 (TIANSHU) — 实施计划

> **文档定位**：4 阶段实施路线图，从奠基到认证就绪（叙事文档）。
> **维护者**：Pride Leong
> **状态**：v0.5（2026-12-11）· Phase 0 **完成** · Phase 1 **完成**（M1 通过：三假设全绿 + benchmark 数据公开 + demo 录像公开）· Phase 2 锚点调整为 CARLA E2E 闭环线（2026-12-11 裁定）
> **关联**：[00-overview.md](./00-overview.md) · [adr/0001-dsl-form.md](./adr/0001-dsl-form.md) · [adr/0002-cyber-relation.md](./adr/0002-cyber-relation.md)

---

## 总览

| Phase | 名称 | 周期 | 目标 | 退出条件 |
|---|---|---|---|---|
| 0 | 奠基 | 2 周 | 仓库可 clone 可编译可读 | M0 通过 |
| 1 | PoC | 8-12 周 | 验证三个核心假设（H1/H2/H3） | M1 通过，专利新颖性有代码证据 |
| 2 | MVP | 3-6 月 | 替换一个 Apollo mainboard（推荐 perception） | M2，跑通测试车 |
| 3 | 认证就绪 | 6-12 月 | ISO 26262 ASIL-D 追溯 | M3，可交第三方认证 |

**关键里程碑链**：

```
M0 仓库就绪  →  M1 PoC 通过（H1+H2+H3 全绿）
                ↓ 任一假设失败 → 方案重新设计
                ↓ 三假设全绿
M2 MVP 上车  →  M3 认证就绪
```

---

## Phase 0：奠基期（2 周）

**目标**：把仓库变成可工作的工程产物。

### 任务清单

| # | 任务 | 产物 | 验收 |
|---|---|---|---|
| 0.1 | 迁移 branding 资产 | `branding/assets/*.svg`（5 个） + 预览 HTML | 浏览器可开 |
| 0.2 | 写 README + docs/00 + docs/01 + 2 份 ADR | 4 份 md | 用户审核通过 |
| 0.3 | 定 C++ 版本（C++20）+ 构建系统（**CMake + Bazel 双轨**，详见 [adr/0003](./adr/0003-build-system.md)）+ 编译器要求 | `CMakeLists.txt` + `WORKSPACE` + 顶层 `BUILD` | hello world 在两套系统都编译通过 |
| 0.4 | 仓库骨架（目录、`.gitignore`、CI 配置） | GitHub Actions 跑通 | lint + test 通过 |
| 0.5 | 决定许可证（推荐 Apache 2.0） | `LICENSE` | 用户拍板 |
| 0.6 | 建里程碑 + issue tracker | GitHub Project / Issues | Phase 1 任务全部入 issue |

### 退出条件（M0）

- [ ] 仓库 clone 后 5 分钟内能编译跑 hello world
- [ ] README 让外人 5 分钟看懂项目定位
- [ ] docs/00 + docs/01 完整，ADR-0001 / ADR-0002 拍板
- [ ] CI（lint + test）跑通
- [ ] Phase 1 任务全部成 issue

---

## Phase 1：PoC — 验证三个核心假设（8-12 周）

**目标**：用最小可跑实现证明专利的核心新颖性是真的，不是纸面设计。

### 三个核心假设

| # | 假设 | 验证标准 | 失败兜底 |
|---|---|---|---|
| H1 | trace 能捕获所有数据流操作 | examples/* 全覆盖，输出与手写 100% 一致 | RAII guard 加强 + 显式 escape hatch |
| H2 | codegen 产物性能 ≈ 手写 | **✅ 已验证（2026-09-18 正式判决，[compiler.md §7](./arch/modules/compiler.md)）**：门语义 v3（[ADR-0034](./adr/0034-gate-semantics-v3.md)）下五形状同轮差值全部 ≤0（short -1/-1/-1 一字不差 / medium -40~-50 / long -110~-111 / fan-in -3817~-5841 / fan-out -20~-30）——加性预算（F≤20ns、k≤2ns/跳）以 ≤0 满足，编译产物达到或反超同语义手写装配（fan-in 领先 = join 机器对 mutex 手写的真实优势，ADR-0037 并发等价）。证据 r2-rounds/verdict-*；全程预言对账记录在 compiler.md §7 | —（完成；后续优化走绝对延迟轨道） |
| H3 | RTA 的 WCET 估计准确 | **✅ 已验证（2026-09-18 判定 PASS，[ADR-0038](./adr/0038-h3-verification-semantics.md)）**：原方法（Apollo workload）不可复现于本仓库，适配为两轮预测力协议——Round A 标定 ×3 → 声明 `1.3×A_med` → Round B 新进程实测 ×3，7 stage 硬门（`B_r ≤ 1.3×A_med`）全过、`B_med ≥ A_med`、ε ≤ 9.80%（环境判据 10% 内）；漂移告警路径可机判（`--wcet`，rc 契约）。证据 [h3-rounds/REPORT.md](../h3-rounds/REPORT.md) | —（完成；固定优先级 RTA 仍属 Phase 2，ADR-0029 边界不变） |

### 1.1 最小可跑子集（4 周）

| 模块 | 实现范围 | 暂不实现 |
|---|---|---|
| `tianshu/dsl` | `Node` / `Reader<T>` / `Writer<T>` / `on_input` / `with_sla` | `on_batch` / `on_window` / `with_state` |
| `tianshu/trace` | RAII guard 拦截 reader / writer / create_routine | 跨线程 trace、嵌套 trace |
| `tianshu/compiler` | Pass 0 trace + Pass 1 分析 + Pass 5 codegen | Pass 2/3/4 优化 |
| `tianshu/codegen` | 生成等价的 `Component<M0>` 子类源码 + `.dag` + `.conf` | 跨算子融合 codegen |
| `tianshu/transport`（最小） | INTRA + SHM（同进程内 + 同机跨进程） | 跨机 RTPS、HYBRID 自动选路 |
| `tianshu/coroutine`（最小） | 用户态协程（基于 `ucontext` 或汇编 swap） | 多核 work-stealing |
| `tianshu/scheduler`（最小） | 单策略 SchedulerClassic（优先级队列 + processor 池） | SchedulerChoreography |

**示例产物**：`examples/perception_chain.cpp`（detect → filter → nms 三算子链）

- 写法：声明式 flow 函数
- 跑法：`tianshu-ctl compile perception_flow` → 生成 `.so` + `.dag` + `.conf`
- 加载：`ti launch perception_flow.dag` 启动
- 验证：输出与手写等价

### 1.2 验证 H1（trace 完备性，1-2 周）

**输入**：5-10 个覆盖典型用法的 flow 函数（含扇入 / 扇出 / 跨节点 / 嵌套 callback）。

**手段**：

1. 每个 flow 跑 trace + codegen + 编译 + 运行
2. 对比手写 baseline 的输出（逐字节比对）
3. 对 trace AST 做覆盖率检查（每个 reader / writer 都被记录）

**验收**：100% 输出一致。如发现 trace 泄漏（某个 reader 没被记录），加 RAII guard 修复。

### 1.3 验证 H2（zero-overhead，2-3 周）

**输入**：5 类典型链路

| 类型 | 链路形状 | 算子数 |
|---|---|---|
| 短链 | A → B | 2 |
| 中链 | A → B → C → D → E | 5 |
| 长链 | A → B → ... → J | 10 |
| 扇入融合 | (A, B, C) → D | 4 |
| 扇出分发 | A → (B, C, D, E) | 5 |

**手段**：

- 每类 1M 次迭代
- 取 P50 / P99 / P99.9 延迟
- 对比对象：相同语义的手写 cyber 风格代码（在 tianshu 自家 transport 上跑）

**验收**：P99 延迟差异 < 1%。这是专利的核心承诺，必须达成。

> **门语义修订（2026-09-17/18）**：本节的原始 <1% 口径已被 v3 取代（[ADR-0034](./adr/0034-gate-semantics-v3.md)）——主承诺为加性开销常数（`diff ≤ F + k×跳数 + m×扇出支数`，k ≤ 2ns/跳、F ≤ 20ns），从承诺为负载条件化 <1%（W ≥ (F+k×hops)/1%）。正式判决 PASS（2026-09-18，五形状同轮差值全部 ≤0），见上方假设表与 [06-benchmarks.md](./06-benchmarks.md)。

**失败处理**：

- 差距 1-5%：做 pass 调优（融合、内联、寄存器分配）
- 差距 > 5%：触发方案修订，可能需要重写 codegen 策略
- 差距 > 20%：专利新颖性失效，重新设计

### 1.4 验证 H3（RTA 准确性，2-3 周）

**输入**：Apollo 现成 `.dag` / `.conf` + 实际 workload 录制（cyber_recorder）。

**手段**：

1. 把 Apollo 的 DAG 配置翻译成天枢 DSL（手工翻译一次）
2. 跑 tianshu 编译器，得到 RTA 估算的 WCET
3. 离线分析 lineage 日志，取实测 P99.9 WCET
4. 对比估算 vs 实测

**验收**：RTA 估算值在 [实测 P99.9, 实测 P99.9 × 1.3] 区间内。

- 估算 < 实测 → 太乐观，可能导致运行时违反 SLA（不可接受）
- 估算 > 实测 × 1.3 → 太保守，可能导致 SLA 不可满足（虽然安全但不可用）

> **✅ 判定（2026-09-18，[ADR-0038](./adr/0038-h3-verification-semantics.md)）**：按两轮预测力协议验证 PASS——标定建议值（1.3×A_med）在盾内三轮 A/B 中全部落在 [实测 P99.9, 实测 P99.9 × 1.3] 窗内（7 stage，ε ≤ 9.80%）。原「Apollo 实测」输入替换为确定性自旋 rig（诚实等价，ADR-0038 D3）；「RTA 估算」在 as-built 语义下 = 校准回路建议值（固定优先级 RTA 属 Phase 2）。证据：[h3-rounds/](../h3-rounds/)。

### Phase 1 退出条件（M1）

- [x] H1 全绿（逐字节等价，14 用例锁定：`tests/dsl/specialize_test.cc`）
- [x] H2 全绿（2026-09-18 正式判决 PASS：五形状同轮差值全部 ≤0，门语义 v3 [ADR-0034](./adr/0034-gate-semantics-v3.md)；证据 r2-rounds/）
- [x] H3 全绿（2026-09-18 判定 PASS：两轮预测力协议 [ADR-0038](./adr/0038-h3-verification-semantics.md)；证据 h3-rounds/）
- [x] 三个核心假设的验证报告归档（H1：specialize_test.cc 可复现；H2：r2-rounds/ + [compiler.md §7](./arch/modules/compiler.md)；H3：h3-rounds/REPORT.md 含原始数据与复现命令）
- [x] benchmark 数据公开（[docs/06-benchmarks.md](./06-benchmarks.md)，2026-09-22；H1/H2/H3 判定数字 + 证据索引 + 复现入口）
- [x] PoC demo 套件就绪（`demo/poc-demo.sh` 六拍 walkthrough + asciinema 录像 + provider 示例，2026-09-22）
- [x] PoC demo 录像公开（`demo/poc-demo.gif`，由 `poc-demo.cast` 经 agg 渲染，2026-12-11；重渲染与 asciinema 用法见 [demo/README.md](../demo/README.md)）

**M1 通过（2026-12-11）**：退出条件全部满足。Phase 1 关闭，进入 Phase 2（锚点见下方裁定注）。

**M1 失败处理**：任一假设失败 → 暂停 Phase 2 启动，召开方案修订会议，可能触发专利修订。

---

## Phase 2：MVP — 生产可用子集（3-6 月）

**目标**：覆盖 Apollo 感知-预测-规划关键链路，能替换 perception mainboard 上车。

> **锚点调整（2026-12-11 用户裁定）**：Phase 2 的验证锚点改为 **CARLA E2E 闭环线**（[lykling/e2e-ad-on-tianshu](https://github.com/lykling/e2e-ad-on-tianshu)，已公开；M0–M7 完成，1904m/600s 零碰撞验收）——真实网络 + 真实仿真闭环跑在天枢 flow 上，作为框架能力的持续验证场景。下文“替换 Apollo perception mainboard / ORIN 测试车”的原锚点**延后**，M2 退出条件待专项会话按新锚点修订；2.1–2.6 的技术主线（编译器 pass / 血缘容错 / SLA 调度 / 状态 / 反压 / transport）不受锚点影响，优先级按 E2E 线暴露的缺口排序（AllLatest 锁存语义、sched→core 接线、跨进程血缘等，见各模块页 §7）。

### 2.1 完整编译器 pass 链（4-6 周）

- Pass 2 逻辑优化（死通道消除、常量传播、冗余 reader 合并）
- Pass 3 算子融合（专利核心新颖性）
- Pass 4 SLA 物理规划（RTA + cpuset/priority 推导 + queue_size 推导）

### 2.2 Layer 2 血缘与容错（4-6 周）

- 帧级零拷贝血缘（~50ns/消息）
- 三级容错：`SYNC_REPLAY` / `ASYNC_REPLAY` / `DEGRADE`
- 跨进程血缘聚合（多进程数据流的统一视图）

### 2.3 Layer 3 SLA 调度（3-4 周）

- 端到端 deadline 派生（从顶层 SLA 推到每算子）
- 加载期 SLA 违反检测 + 建议生成
- 多加载进程的 cpuset 全局视图（解决 cyber 跨进程 cpuset 冲突问题）

### 2.4 有状态处理（2-3 周）

- `with_state<T>` 模板
- 状态 checkpoint（定期存档）
- 状态转移纯函数约束（编译期校验）
- 状态 replay（丢帧时从 checkpoint 恢复）

### 2.5 反压传播（2 周）

- 高低水线 + 跨算子反压
- 反压到上游传感器（降频信号）
- 反压事件入 lineage

### 2.6 Transport 完善（4 周）

- 跨机传输（建议参考 Fast-DDS 或自研基于 UDP/SHM 混合）
- HYBRID 自动选路（同进程 INTRA / 同机 SHM / 跨机 RTPS）
- QoS 配置（深度/可靠/历史）

### 2.7 上车集成（4 周）

- 选定 mainboard：**perception**（最典型，多传感器扇入）
- 把 Apollo 的 perception Component 全部翻译成天枢 flow
- 部署到 ORIN 测试车
- 跑通闭环：传感器 → perception → planning → control → CAN

### Phase 2 退出条件（M2）

- [ ] perception mainboard 用天枢重写并稳定运行 24 小时
- [ ] 端到端 SLA（200ms）满足
- [ ] 关键异常场景（丢帧 / GPU OOM / CPU 抢占）自动恢复
- [ ] benchmark：相比原 cyber 版本，性能不退化
- [ ] 测试车跑通 N+1 圈闭环

---

## Phase 3：认证就绪（6-12 月）

**目标**：满足 ISO 26262 ASIL-D 追溯要求。

### 3.1 批流统一（4-6 周）

- `on_batch<N>` + `on_window<N, step>`
- 编译器根据 SLA 自动决策流/批/窗口模式

### 3.2 算法组合（3-4 周）

- `Pipeline` / `Stage` 高级抽象
- 预置算法库（感知/预测/规划常用算子）

### 3.3 确定性执行验证（4 周）

- 纯函数状态转移的运行时强制
- 状态版本绑定到 lineage
- 确定性调度（去除时间戳依赖）
- 自动化确定性测试套件

### 3.4 可重复构建（3-4 周）

- 确定性 trace（去除 `__TIME__` / `rand()` / 指针地址）
- 纯函数 codegen（无副作用）
- 构建清单哈希链（源码 → IR → 二进制）
- CI 跨机 reproducibility 校验

### 3.5 工具链完善（4-6 周）

- `tianshu-ctl trace / compile / inspect / replay`
- lineage 可视化（Web UI）
- SLA 报告生成器
- 静态检查器（lint for tianshu DSL）

### 3.6 文档完整（持续）

- DSL 语法参考（含所有 API）
- 编译期/运行时契约
- ADR 全套（10+）
- 性能 benchmark 报告
- 迁移指南（从 cyber → tianshu）

### Phase 3 退出条件（M3）

- [ ] 通过内部 ISO 26262 预审
- [ ] 完整确定性测试通过（同输入 → 同输出，跨机跨次）
- [ ] 跨机 reproducibility 校验通过
- [ ] 可交第三方认证机构

---

## 风险登记

| 风险 | 概率 | 影响 | 缓解措施 |
|---|---|---|---|
| **codegen 性能落差 > 1%** | 低 | **致命**（毁掉专利新颖性） | Phase 1 优先验证 H2；失败立即重新设计方案 |
| **重写 transport 工作量超预期** | 中 | 高 | 分阶段：先 INTRA+SHM，跨机延后；可临时用第三方库（如 zenoh）填充 |
| **trace 泄漏导致 H1 失败** | 低 | 高 | RAII guard + 覆盖率检查 + escape hatch（命令式回退） |
| **RTA 估算过保守，SLA 不可满足** | 中 | 中 | profile-guided 校准 + 经验库；必要时引入手动 override |
| **一人开发，Phase 2 周期长** | 高 | 高 | 严格优先级：M2 只做 perception 一个 mainboard，不铺开 |
| **协程实现汇编级 bug（架构相关）** | 中 | 高 | 优先用 `ucontext` / `boost.context` 起步，汇编优化延后；多架构 CI 矩阵 |
| **测试车资源紧张，集成滞后** | 中 | 中 | Phase 2 前期用仿真 + replay 验证，测试车窗口预占 |

---

## 当前进度（2026-12-11）

| 项 | 状态 |
|---|---|
| Phase 0 全部任务（0.1–0.6） | ✅ 完成（2026-08，M0 通过：双构建零警告 CI / 253 测试 / 覆盖率管线） |
| Phase 1 · 1.1 最小可跑子集 | ✅ 超额完成——L4 全栈 + DSL v0 + 血缘 + kAuto + record v2 + SLA v0 + M-C 逐消息特化均已落地（细节见 [arch/](./arch/README.md)） |
| Phase 1 · H1/H2/H3 验证 | ✅ 三假设全绿（2026-09-18）：H1 逐字节等价 14 用例；H2 正式判决 PASS（五形状同轮差值 ≤0，[compiler.md §7](./arch/modules/compiler.md) + r2-rounds/）；H3 判定 PASS（两轮预测力协议，[ADR-0038](./adr/0038-h3-verification-semantics.md) + h3-rounds/） |
| Phase 1 · M1 收尾项 | ✅ 完成（2026-12-11）：benchmark 数据公开（09-22）+ demo 套件（09-22）+ demo 录像公开（12-11）；**M1 通过，Phase 1 关闭** |
| Phase 2 锚点 | ✅ 已裁定（2026-12-11）：CARLA E2E 闭环线（e2e-ad-on-tianshu，已公开）；原 Apollo perception 锚点延后，M2 判据待修订 |
| Phase 2 / Phase 3 实施 | ⏳ |
