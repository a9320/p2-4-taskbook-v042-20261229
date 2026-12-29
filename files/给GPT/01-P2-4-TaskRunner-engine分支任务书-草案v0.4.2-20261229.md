# 阿里云 Agent 攻防 · **P2-4 TaskRunner `engine` 分支 + 全量回归** 任务书（草案 v0.4.2，按 GPT建议78 V4-5 修订；提交 GPT 复核）· 2026-12-29

> **状态：草案 v0.4.2（仅文档；不构成实施授权；未改代码/未 commit）**。
> **依据**：GPT建议73（P2-3 ACCEPTED；P2-4 需单独任务书/审查/代码授权）；GPT建议74（R1–R6）；GPT建议75（V2-1～V2-7）；GPT建议76（V3-1～V3-3）；GPT建议77（V4-1～V4-4）；**GPT建议78（v0.4.1 = PASS_PENDING_ONE_REQUIRED_FIX：V4-2～V4-4 通过；V4-1 补 verdict 显式 str 类型检查；V4-5 修订）**；P2 任务书 v3.1（sha16 `f74114a67b561ade`）§3.4/§3.7；R3 §3.1/§3.3.3/§3.4.3/§4.3；R3.1 A.2/B/C。

## 一、目标与范围

**目标**：在 `agent/task_runner.py` 增加 `ARENA_ANALYSIS_MODE=engine` 分支——T-07 进入 RUNNING 时调用注入的 `AnalysisEngine.analyze(AnalysisRequest)`；按 R3.1 A.2 处置 `AnalysisError`（T-11/T-32）；按 R3.1 B 写 `task.stop_reason`（十场景）；VERIFYING 计算 `SubmissionEligibility`（仅 `completion_state=="complete"` 且实际存在 verified candidate 才 eligible，无开关）；**eligible 但不提交**走明确 no-submit 终态（T-33）；**mock 默认路径逐行不变**；新增 `tests/test_task_runner_engine_mode.py`；全量回归 + verify-arena。

**不做**：不接真实模型/真实网关/真实赛事；不做官方协议适配与 `SubmissionPayload` 的 body；不改 `agent/analysis/**`（P2-3 已 ACCEPTED）；不改 `contracts.py` / `ports.py` / `adapters/**` / `evidence_store.py` / `budget.py` / `checkpoint.py` / `gates.py` / `types.py` / 既有测试 / `verify-arena.sh`；不引入依赖；不 commit/push；不进入 P3/A6。

## 二、基线（冻结）

- `agent-arena` HEAD `ce9e4dd` 未 commit；P2-3 终态 **702 OK**（skipped=3，expected failures=6）+ verify-arena **PASS（702/0/0/0）** + 旧 88=88；P2-3 ACCEPTED（GPT建议73）。
- 关键基线（实施前记录完整 SHA-256）：`agent/task_runner.py` 77,841 B / sha16 `404d004f03ea1ef1` / sha256 `404d004f03ea1ef1d7d0edd765ba2110cb53205c5cfc0ab12ad39cddef0abc0c`；`agent/analysis/contracts.py` `23c12f0d6542e77a`；`agent/analysis/ports.py` `9f76efbc707d1926`；`agent/analysis/engine.py` `fa23cb32ebd76684`；`agent/analysis/graph/pipeline.py` 15,625 B `12576e2a009ac8f7`；`agent/analysis/evidence_bridge.py` `47fedeae1bbeb7b2`；`agent/evidence_store.py` `15650ce9e53056c8`；`agent/analysis/report_lang.py` `3445dafc3c9808d7`；`agent/types.py` `1113a34ba8233096`；`agent/gates.py`（记录完整 SHA-256）。

## 三、设计要点（A–H；V2-1～V2-7 已落实）

### A. 模式开关
- `ARENA_ANALYSIS_MODE`：未设置/空/`mock` → **mock 默认路径（现有代码逐行不变）**；精确 `engine` → engine 分支；其他非空值 → **fail-closed `ValueError`**（`TaskRunner.__init__`，不静默回退 mock）。

### B. 引擎注入
- `TaskRunner.__init__(cfg, base_dir=None, run_id=None, *, analysis_engine: AnalysisEngine | None = None)`（keyword-only；既有位置参数不变）。
- `task_runner.py` 只 import `agent.analysis.contracts` 与 `agent.analysis.ports.AnalysisEngine` 协议；**不 import** `agent.analysis.engine` / `graph` / `adapters` / `evidence_bridge`；具体 Engine 由外部 composition root / factory 创建后注入。
- `mode=engine` 且 `analysis_engine is None` → `ValueError`（fail-closed）。

### C. 请求构造与字段语义
- `T-07 → RUNNING` 后（mode=engine）：`analysis_run_id = f"{self.run_id}-{uuid.uuid4().hex[:8]}"`；audit `analysis_request` + checkpoint `{task_id, phase:"RUNNING", analysis_mode:"engine", analysis_run_id}`。
- `AnalysisRequest`：`task_id=task.local_task_id`、`run_id=analysis_run_id`、`TaskInput(files={}, prompt_text=task.prompt_text, metadata={"local_task_id":…, "segment_id":…}, origin_ref=task.local_task_id)`、`config_snapshot=ConfigSnapshot(max_model_calls_per_run=64, lang="zh", stage_models={"scout":"mock","verify":"mock","deepen":"mock","arbiter":"mock"}, runtime={"engine":"p2-4/0.3.0"})`、`config_hash=config.config_hash()`、`budget_snapshot={}`、`tool_policy={}`、`resume=False`、`seed=None`、`flags={}`。
- **字段语义（写入代码注释/测试 docstring）**：
  - `stage_models` 四阶段 `"mock"` = P2-4 的模型路由配置使用 Mock 模型配置，**不代表** TaskRunner engine 分支本身是 mock 路径（`ARENA_ANALYSIS_MODE=engine` 启用 AnalysisEngine 编排路径；不连接真实模型 ≠ P3 已启动）。
  - `max_model_calls_per_run=64` = AnalysisEngine 单次运行调用上限，不是赛事预算，也不是 TaskRunner 全局预算。
  - `budget_snapshot={}` = 「未提供预算快照」（实施前检查 `AnalysisRequest` 契约与引擎消费逻辑：若 `{}` 被解释为零预算/无限预算或触发默认预算行为，则不得仅靠注释解决 → 停手上报）；不新增环境变量注入这些值。

### D. 生命周期出口（R1 / V2-2 / V2-3 / V2-4 / V2-7 / R6）

| 情形 | 状态转移 | checkpoint / audit 最低字段 | task.stop_reason |
|---|---|---|---|
| 成功 `complete` 且有 verified candidate（eligible） | T-07→RUNNING→analyze→T-09 VERIFYING→eligibility→**T-14 纯评估**→**T-33 no-submit**→SETTLED | checkpoint：`analysis_run_id`、`analysis_status`、`completion_state`、`eligibility{eligible,reasons,policy_version,computed_in_state}`、`submit_gate_decision{result,path,reason}`、`submission_status="deferred"`、`submission_disposition="deferred_no_payload"`、`submission_deferred_reason="no_payload_adapter_p2"`；audit：`analysis_request`、`analysis_result`、`analysis_eligibility`、`analysis_submit_gate`、`analysis_no_submit_deferred`（同语义；不得写 submitted/submission_success） | 不写（保持 `none`） |
| 成功但 `partial` / `stopped_early`，或 `complete` 但**无 verified candidate**（不 eligible） | T-09 VERIFYING→eligibility=false→**T-31**→SETTLED | checkpoint：`analysis_run_id`、`analysis_status`、`completion_state`、`eligibility`；audit：`analysis_result`、`analysis_eligibility`、`task_closed_ineligible` | 不写（`none`） |
| `AnalysisError(input_limit/contract/internal)` | **T-32 直接**→SETTLED（**不重试**） | checkpoint：`analysis_run_id`（最终 run_id）、`analysis_error_kind`（真实 kind）、`analysis_error_stage`（真实 stage）、`analysis_error_summary`（**脱敏+限长稳定摘要**）；**不写固定 `analysis_stop_detail="internal"`**；audit：`analysis_error`、`task_closed_engine_fatal`；evidence `analysis_error`。**脱敏要求适用于全部持久化出口（checkpoint、audit、evidence）：只允许同一份脱敏后稳定摘要（异常类型名 + 脱敏短消息；Windows/POSIX 路径→`<path>`；去换行；≤200 字符）；任何出口均不得保存原始异常消息、未脱敏路径、输入片段或完整异常对象；在 task_runner 内做最小脱敏，不 import agent.analysis.redact** | 不写（`none`） |
| 非 `AnalysisError` 的 `Exception`（含返回非 `AnalysisResult`） | 按 internal 类错误 → **T-32 直接**→SETTLED | checkpoint/audit/evidence 同 T-32（`analysis_error_kind="internal"`、`analysis_error_stage="engine"`、`analysis_error_summary` 同一脱敏+限长摘要；所有持久化出口同规则）；不捕获 `BaseException`（进程级不可恢复异常记录边界） | 不写（`none`） |
| `AnalysisError(port_unavailable)` | **T-11** 最多 **3 次尝试（含首次；最多 2 次重试）**；每次重试前释放 permit→退避 0.5s（可注入 sleeper）→重入闸→重查 deadline/budget/cancel；任务保持 RUNNING；耗尽→**T-32** | 每次 attempt 写入 audit `analysis_attempt{attempt_index, stage, kind, result}`（可区分序号/错误阶段/结果；耗尽保留全部 attempt 记录）；checkpoint 记录 `analysis_run_id`（最终）、`final_analysis_error_kind`、`final_analysis_error_stage`、`analysis_attempts` 总数；audit `analysis_error`、`task_closed_engine_fatal` | 不写（`none`） |

- **T-33（P2 最小 no-submit 逻辑转移）**：From `VERIFYING`；Guard：`eligibility.eligible is True` ∧ P2 无 `SubmissionPayload` body/ResultProtocolAdapter；Action：记录 eligibility + SubmitGate 纯评估决策；写 checkpoint（`submission_status="deferred"`、`submission_disposition="deferred_no_payload"`、`submission_deferred_reason="no_payload_adapter_p2"`）；audit `analysis_no_submit_deferred`（同语义）；**不创建 submission intent、不写 proof、不调用 submit、不产生 ledger submission_result**；To `SETTLED`。
  - **实现方式（V2-4）**：T-33 是 P2-4 在 TaskRunner 内定义的逻辑转移；**必须通过现有合法状态转移接口完成 `VERIFYING → SETTLED`**（`_set_state(RunState.SETTLED, …)` 合法迁移）；不伪造不存在的 transition enum；若现有状态机不允许该转移 → **立即停止并上报**，不得绕过状态机直接改写内部状态，也不得擅自扩大文件修改范围。
- **T-14 纯评估（V2-5 / V3-1）**：调用既有 `SubmitGate.evaluate(snapshot, has_verified_candidate=<实际候选状态>, ...)`（无副作用）；记录 `_record_gate_decision(gate)`；**不构造空信封/不写 SUBMITTING/不调用 submit**。若既有 SubmitGate 不支持纯评估 → 停手上报（不伪造 payload）。
- **verified-candidate 判据（V3-1，按现有 schema，不猜字段名）**：`AnalysisResult` 现有字段 `verifications: list[dict]`（元素形状= `verify.py` 的 `VerificationResultSpec`：`verdict ∈ CONFIRMED/REFUTED/UNCERTAIN`、`degraded: bool`、`degraded_reason: str`、`evidence: str` 等）；`final_report` 现有 schema（`arbiter.py` 的 `FinalReportSpec`：`findings` / `refuted_on_intended` / `conclusion`）**没有** `verified_candidate` 字段，普通 `findings` 非空不是显式验证信号 → 不从 final_report 推断候选。
  - **判据（V4-1，严格类型检查；缺失/类型错误/不明确一律 False）**：
    ```
    def has_verified_candidate(result) -> bool:
        verifications = getattr(result, "verifications", None)
        if not isinstance(verifications, list):
            return False
        for item in verifications:
            if not isinstance(item, dict):
                continue
            verdict = item.get("verdict")
            if not isinstance(verdict, str) or verdict != "CONFIRMED":
                continue
            if item.get("degraded") is not False:
                continue
            degraded_reason = item.get("degraded_reason")
            evidence = item.get("evidence")
            if not isinstance(degraded_reason, str):
                continue
            if degraded_reason.strip():
                continue
            if not isinstance(evidence, str) or not evidence.strip():
                continue
            return True
        return False
    ```
  - 要点：`result.verifications` 必须是 `list`（否则 False）；元素必须是 `dict`；`verdict` 必须是 str（`isinstance(verdict, str)`）且严格等于 `"CONFIRMED"`（不得仅用 `==` 作为完整类型校验；缺失/None/123/其他非 str 均不通过）；`degraded` 必须是 `bool` 且 `is False`（缺失/None/`"false"` 均不通过）；`degraded_reason` 必须是 str 且 strip 后为空（缺失/类型错误不通过）；`evidence` 必须是 str 且 strip 后非空（不得用 `str()` 转换其他类型）。
  - 即：必须存在**非降级的 CONFIRMED 验证记录且 evidence 非空**；规则证实降级（`degraded=True`/`degraded_reason="tool-fail"` 等）的 CONFIRMED 不算 verified candidate；`UNCERTAIN` / `REFUTED` 不算。
  - 信号缺失、类型错误、值不明确（`verifications` 非 list / 元素非 dict / 字段缺失）→ `False` → 不 eligible → T-31（保守）。
  - `completion_state=="complete"` 不必然保证存在 verified candidate，禁止仅凭 complete 或 final_report 非空硬编码 True。
- **`eligible=true` ≠ `submitted=true`**；`submission_status="deferred"` 不得产生真实 submission intent、不得写 proof、不得调用 submit、不得产生 ledger submission_result。

### E. `AnalysisError` 处置（V2-1：internal 固定不重试）
- `input_limit` → T-32 直接，不重试。
- `contract` → T-32 直接，不重试。
- `internal` → **直接 T-32，`max_retries=0`**（不读取 journal 决定重试；不创建新 run_id 重跑 internal 失败分析；固定约束，不留开关）。
- `port_unavailable` → 仍按 §三 D T-11 三次尝试规则（`max_attempts=3` 含首次；最多 2 次重试）；耗尽 → T-32；P2 不启用 T-32 后新 run_id 再重试。
- 非 `AnalysisError` 的 `Exception` → 按 internal 类错误直接 T-32；不捕获 `BaseException`。
- 任何重试不得重发 UNKNOWN 模型调用（引擎/网关层保证；TaskRunner 仅按 T-11 重试 `port_unavailable`，不新建 run_id 重跑其他错误）。

### F. `task.stop_reason` 十场景（R4 / V2-6：任务书内展开十场景表）

> 仅由 TaskRunner 在执行相应转移时按表写入；**禁止** `AnalysisResult.stop_reason` 直接覆盖 `task.stop_reason`。十场景逐条断言（表驱动）+ engine 分支集成测试（input_limit / contract / internal / port_unavailable / deadline / budget / 外部取消 / 正常完成）+ 既有非 engine 回归。

| # | 场景 | 输入（AnalysisResult.stop_reason + stop_detail） | 预期 `task.stop_reason` | 预期状态转移 | 是否保留原值 / 特别断言 |
|---|---|---|---|---|---|
| 1 | 正常结束 | `null` + `null` | **`none`**（唯一预期值；`verified` 不在 P2-4/mock 路径使用） | T-09→T-14/T-33（P2 no-submit）或既有路径→SETTLED | 不写停止值；eligible≠submitted |
| 2 | deadline | `deadline` + `null` | `deadline` | T-10（有 eligible 候选）/T-31（无候选）/T-16（VERIFYING） | checkpoint `stop_reason=deadline`；audit `task_closed_deadline` |
| 3 | budget_hard | `budget_hard` + `null` | `budget_hard` | T-10（有 eligible 候选）/T-31（无候选） | checkpoint `stop_reason=budget_hard`；audit `task_closed_budget_hard` |
| 4 | internal | `cancelled` + `internal` | 不写（保持 `none`） | T-31 / T-32 收尾 | checkpoint `analysis_stop_reason=cancelled` + `analysis_stop_detail=internal`；audit `analysis_internal_stop`（无 submission_result） |
| 5 | external | `cancelled` + `external` | 不写 | T-30/T-01 恢复 | 若已落盘 checkpoint `analysis_stop_detail=external`；audit `external_cancel` |
| 6 | platform_settled | `cancelled` + `platform_settled` | `platform_settled` | T-13/T-25/T-22a | checkpoint `platform_task_state=settled`；ledger `closed` 等沿用既有 |
| 7 | platform_expired | `cancelled` + `platform_expired` | **`platform_settled`**（归一化） | T-13/T-25 | checkpoint `platform_task_state=expired` + `stop_reason=platform_settled`；**ledger 保留 `expired`**（不与 settled 混淆） |
| 8 | platform_inconsistent | `cancelled` + `platform_inconsistent` | 不写（保持 `none`） | → BLOCKED | checkpoint `blocked_reason=platform_inconsistent`；audit `platform_inconsistent`（不得误写普通终态） |
| 9 | fatal | `cancelled` + `fatal` | `fatal` | T-29 → HALTED | checkpoint `stop_reason=fatal`；audit `halted` |
| 10 | operator_dev | `cancelled` + `operator_dev` | 不写（仅本地 dev/mock；正式比赛不可用） | 仅 dev | 不写入正式账本/任务状态（不得污染正式状态） |

### G. 回归约束
- mock 默认路径逐行不变；既有 702 项测试全部不改、全过；`verify-arena.sh` PASS；旧 88=88；import-direction 测试 PASS。

## 四、验收项 → 测试名（拟）

| # | 验收项 | 测试名（拟） |
|---|---|---|
| 1 | 默认 mock 路径不变（未设 env） | `test_default_mock_path_unchanged` |
| 2 | engine 模式调用注入引擎一次 | `test_engine_mode_calls_injected_engine_once` |
| 3 | mode=engine 无注入引擎 → ValueError | `test_engine_mode_requires_injected_engine` |
| 4 | 非法 mode → ValueError | `test_invalid_mode_fail_closed` |
| 5 | AnalysisRequest 字段与语义（R5） | `test_analysis_request_fields_and_semantics` |
| 6 | complete + verified candidate（非降级 CONFIRMED 验证记录 + evidence 非空）→ eligible → T-14 纯评估 → T-33 no-submit → SETTLED（submission_status="deferred" + disposition + reason；无 intent/proof/submit/ledger submission_result） | `test_engine_result_complete_eligible_no_submit_t33` |
| 6b | complete 但无 verified candidate（非空 final_report 但 verifications 为空/UNCERTAIN/仅降级 CONFIRMED）→ 不 eligible → T-31 | `test_engine_result_complete_no_candidate_not_eligible`、`test_nonempty_report_without_verified_candidate_rejected` |
| 6c | 畸形 verifications（非 list/非可迭代整数/元素非 dict/字段缺失/类型错误）→ has_verified_candidate=False（不抛 TypeError）→ 不 eligible → T-31 | `test_malformed_verifications_not_eligible` |
| 6d | 严格类型边界：`verdict` 缺失/None/123/其他非 str；`degraded` 缺失/None/字符串 `"false"`；`degraded_reason` 缺失/类型错误；`evidence` 非 str（int/list）；`verifications` 非 list → 全部 False | `test_verified_candidate_strict_types`、`test_verified_candidate_verdict_strict_types` |
| 7 | partial/stopped_early → 不 eligible → T-31 → SETTLED | `test_engine_result_partial_not_eligible_t31` |
| 8 | input_limit / contract / internal → T-32 直接不重试（internal max_retries=0；不读 journal、不新建 run_id 重跑） | `test_input_limit_t32_no_retry`、`test_contract_t32_no_retry`、`test_internal_t32_no_retry` |
| 9 | 非 AnalysisError 异常（含返回非 AnalysisResult）→ internal 类 → T-32（不绕过终态收口） | `test_non_analysis_error_exception_t32`、`test_non_analysis_result_internal` |
| 10 | port_unavailable：3 次尝试（含首次）、退避 0.5s（注入 sleeper）、RUNNING 保持、每次 attempt audit 可区分、耗尽 T-32 且保留全部 attempt 记录/最终错误类型与 run_id | `test_port_unavailable_t11_attempts3_t32`、`test_port_unavailable_attempts_audit` |
| 11 | T-32 全部持久化出口字段：真实 `analysis_error_kind`/`analysis_error_stage`/`analysis_error_summary`；无固定 `analysis_stop_detail="internal"` 混写；**checkpoint/audit/evidence 全部只记录同一份脱敏摘要（Windows/POSIX 路径→`<path>`、无换行、≤200 字符、不含完整异常消息/输入片段/异常对象）**；三出口都检查 | `test_t32_checkpoint_error_fields`、`test_t32_error_summary_redacted_all_exits` |
| 12 | `task.stop_reason` 十场景表驱动 + engine 集成 + 特别断言（V2-6 表十行） | `test_stop_reason_table_ten_scenarios`、`test_stop_reason_engine_integration`、`test_stop_reason_special_assertions` |
| 13 | checkpoint/audit 字段约束（含 `submission_status="deferred"`；V2-7） | `test_eligibility_deferred_audit_checkpoint_fields` |

## 五、允许新增 / 修改文件（严格清单）

| 文件 | 基线 | 允许修改 |
|---|---|---|
| `agent/task_runner.py` | 77,841 B / sha16 `404d004f03ea1ef1` / sha256 `404d004f03ea1ef1d7d0edd765ba2110cb53205c5cfc0ab12ad39cddef0abc0c` | 仅新增 engine 分支、`analysis_engine` 注入参数、T-11/T-32 处置、`task.stop_reason` 写入、T-33 no-submit、`ARENA_ANALYSIS_MODE` 读取；mock 路径逐行不变 |
| `tests/test_task_runner_engine_mode.py` | 新增 | 全部 engine 模式测试 + mock 不变回归 + 十场景表驱动 |
| `docs/P2-实施说明与依赖闭环-v0.3.0.md` | 5,455 B / `ab40b5318ea5a819` | 仅追加 P2-4 段 |
| `reports/p2-4-实施回执-<日期>.md`、`reports/p2-4-测试输出-<日期>.txt`、`reports/p2-4-负控记录-<日期>.txt` | 新增 | 回执/原始输出/负控 |

## 六、禁止修改范围（零改动）

`agent/analysis/**`、`adapters/**`、`agent/evidence_store.py`、`agent/budget.py`、`agent/checkpoint.py`、`agent/gates.py`、`agent/retry_protocol.py`、`agent/types.py`、`verify-arena.sh`、全部既有测试、`arcanum-spark`、冻结文档。确需改 → 停手上报。

## 七、回归 / 负控 / 交付物

- 全量 `python -m unittest discover -s tests`：**702 + 新增 OK**（skip=3，xfail=6 保持）；`bash verify-arena.sh` PASS；旧 88=88；M15 定向 10/10；import-direction 测试 PASS。
- 负控（WorkBuddy 自做；ZCode 重做）：① engine 分支改走 mock → engine 测试必红；② 去掉 mode 校验 → 非法值测试必红；③ 去掉 eligibility/候选判定（partial 或无候选也 eligible）→ 对应测试必红；④ 去掉 T-33 无提交限制 → 对应测试必红；⑤ 把 internal 改成重试 → `test_internal_t32_no_retry` 必红；⑥ 把 max_attempts=3 写成 4 → 对应测试必红；⑦ 不捕获非 AnalysisError 异常 → `test_non_analysis_error_exception_t32` 必红。
- 交付：修改后的 `task_runner.py`、新测试文件、`docs/P2-实施说明…` 追加段、`reports/p2-4-实施回执-…md`、`reports/p2-4-测试输出-…txt`、`reports/p2-4-负控记录-…txt`；前后完整 SHA-256；不 commit/push。
- ZCode 独立复核 → GPT 终验 P2-4 → P2 整包（P2-1..P2-4）终审（四步全过 → P2 ACCEPTED）。

## 八、v0.4.1 → v0.4.2 修订对照（GPT建议78 V4-5）

| 编号 | 修订内容 | 落实 |
|---|---|---|
| V4-5 | `has_verified_candidate` 显式要求 `verdict` 是 str 且严格等于 `"CONFIRMED"`（`isinstance(verdict, str)` + `==`，不得仅用 `==` 作为完整类型校验）；新增负向测试 `verdict` 缺失/None/123/其他非字符串类型 → 全部 False → 不 eligible → T-31；仅改任务书与对照，不动代码/不重审 V4-2～V4-4 | §三 D T-14 判据代码块/要点 + §四 #6d |

## 九、请 GPT 复核（2 问）

1. V4-5 是否已按 GPT建议78 落实（verdict 显式 str 检查 + 负向测试清单）？V4-1～V4-4 不重审。
2. 本版是否可冻结为 P2-4 任务书 v0.4.2（仍不构成执行授权；通过后由用户单独授权 P2-4 代码实施）？

---

*ZCode 主会话，2026-12-29；P2-4 任务书草案 v0.4.2（按 GPT建议78 V4-5 修订；不构成授权）。*
