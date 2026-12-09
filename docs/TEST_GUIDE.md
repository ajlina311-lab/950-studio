# 950 Studio — Public Beta Hardware Testing Guide / 公测真机测评指南

[Project home / 项目首页](../README.md) · [中文首页](../README.zh-CN.md) · [Releases / 版本下载](https://github.com/ajlina311-lab/950-studio/releases) · [Feedback / 反馈说明](../CONTRIBUTING.md)

**Target / 测试基准:** [v1.3.30 Public Beta (Build 45)](https://github.com/ajlina311-lab/950-studio/releases/tag/v1.3.30-beta.1). The README also links to v1.3.21 (Build 36); if using another build, test only its documented features. / README 仍提供 Build 36；使用其他版本时，只测试该版本明确支持的功能。

[English](#english) · [简体中文](#简体中文)

## English

### 1. Before you start

**Warning:** The app can cause the S950 to freeze. Back up your Programs **and their samples** to your usual working storage before testing, and confirm the backup is readable. Use disposable material and spare names only. Save at checkpoints. A Program on the sampler or an offline app project is not necessarily a persistent hardware backup. Never remove media or power off during a storage write. If the sampler freezes, restarting the S950 is the only recovery method currently documented.

- Use an Apple Silicon Mac running macOS 13 or later, an Akai S950, your supported MIDI/data connection and the S950 audio outputs connected to a mixer/interface. Follow the selected release's installation and connection guide; check the download checksum where provided. Close other apps using the same ports. Start at a low monitoring level.
- Record app version/build, Mac model/chip, exact OS, S950 OS/firmware and RAM if known, interface/adapter models, connection type, MIDI ports/channel and serial baud rate (if applicable). Check available sample memory. Verify that an existing sound can be triggered on the S950 before changing anything.
- Prepare three short, non-private mono PCM WAV or AIFF files at 44.1 kHz/16-bit as suggested test inputs: `TSTKICK` and `TSTHAT` (0.2–0.5 s, with distinguishable sounds), `TSTTONE` (about 1 s of steady tone). Use unique variants if names already exist. These are test inputs, not a statement of native S950 format or all supported formats.

### 2. Core test — build and play a small kit

Allow roughly 15–25 minutes, excluding setup, backups and troubleshooting. Run T01–T06 in order, or choose a relevant subset if short on time. Stop on unsafe or uncertain results. Record each result as **PASS / FAIL / BLOCKED / SKIP**. PASS requires observing the stated result; if an earlier failure prevents a later test, mark it BLOCKED. No S950? Report offline tests only; mark all hardware checks SKIP.

| ID | Action | Expected result |
| --- | --- | --- |
| T01 — Sample import & send | Import `TSTKICK` and `TSTHAT`. Check their waveforms, trim a small part of the kick tail and record the original/new values. Send one sample, wait for completion, then send the other using a supported connection. Check the S950 sample list and audition each from the sampler where possible. Record transfer time and connection settings. | Both distinct samples exist on the S950 with the intended names and audible content; no unexpected overwrite, transfer error or freeze. App-only preview is not proof of transfer. |
| T02 — Program mapping | Create a new disposable Program named `TSTKIT`. Assign kick to MIDI note 36 and hat to note 42 in separate keygroups, each restricted to its intended note. Send the Program after the samples are available. Select it on the S950 and check its mapping on the hardware where possible. | Program exists on the S950; 36 plays kick and 42 plays hat. Adjacent unmapped notes (37, 41, 43) are silent if no other keygroups cover them. No missing or wrong sample assignment. |
| T03 — Hardware triggering | In Sequencer, use the same MIDI channel and note numbers. Set 100 BPM, a one-bar 4/4 pattern on a 16-step grid (or equivalent): kick on steps 1/9, hat on 5/13. Play four bars, then stop. Listen to the S950's audio output. | Correct alternating sounds for four bars, no obvious missed/extra notes; stopping prevents new note triggers (natural tails may finish). |
| T04 — Start / End | Stop Sequencer. Open the kick sample for editing. Record its initial Start/End values. Change Start to about 10% of its original playable span, apply through the supported hardware workflow and retrigger. Restore Start; move End earlier to about 70% of the original span, apply and retrigger. Keep Start < End, and restore original values after testing. | Each change can be heard on the S950; the start shift alters the attack/timing and the earlier end shortens playback. If the effect cannot be heard, report uncertainty rather than PASS. Verify values on hardware if available. |
| T05 — Loop | Import and send `TSTTONE`. Add it to `TSTKIT` on note 60; send the updated Program. With a long held MIDI note and a sustaining playback/envelope setting, compare loop off and loop on using an interior loop region (e.g. 25–75% of the sample if supported). Release the note, restore loop off and confirm playback. | With loop on, the tone continues past its original duration while held; with loop off, it ends naturally. No stuck playback or freeze; clicks are worth reporting separately. If a sustained trigger or supported loop mode is unavailable, mark SKIP. |
| T06 — Safe save & reload | Stop playback and wait until transfers finish. Save the test Program **with its samples** using your usual S950-supported storage workflow, under a new name/medium. Reopen or reload the saved kit only when it is safe to do so and original data is backed up; verify notes 36, 42 and 60 if added. | Saved data can be reopened and plays correctly. Record storage method and whether verification occurred after a reload. A successful save message alone is not a verified reload. |

Save checkpoints after T02 and after parameter changes if retaining them. Use separate test names where supported; do not overwrite an existing production kit. If no verified storage is available, stop before hardware changes that could put original data at risk.

### 3. Optional public features — Build 45

Only run these after the core workflow is stable. Record separate results.

| ID | Action and expected result |
| --- | --- |
| E01 — Sequencer | While the test pattern plays, mute the hat row, unmute it, then solo the kick and clear solo. The hardware output should follow the active rows. Stop; use Copy to next bar and check the second bar matches. If using saved device Clips, reopen the test Clip and compare its pattern. |
| E02 — Program slots | Assign or use a disposable Program in slot A; select a different safe Program, then manually recall A. Verify which Program/mapping the S950 actually uses. B–D are optional separate checks, not assumed hardware-verified. |
| E03 — Offline project | Save the kit, its available local sample audio and Clip as an offline project. Reopen it in Edit Program, with no hardware write, and check mapping, available audio and pattern. Note any audio that was not available locally. This does not replace the hardware backup in T06. |
| E04 — Sample readback | If your supported serial setup works at 38,400 baud, read back one disposable sample. Check its identity, approximate duration and audio; record elapsed time and settings. Do not assume a successful read proves write reliability. |
| E05 — Recovery | Only if a whole-kit transfer, Disk operation or Memory Tools operation is naturally left pending or uncertain, reconnect after the device is safe/responsive and use the documented recheck workflow. Compare the actual hardware contents with the intended result before retrying. Record whether the app correctly resolves or retains the uncertain state. Otherwise SKIP. Do not deliberately interrupt writes. |

### 4. Public availability is not hardware validation

The README documents sample import/trim, sending samples and Programs, note mapping, Sequencer triggering and Start/End/Loop editing. Build 45 also exposes the optional workflows above and other features such as high-density disk-image Program import, adding a verified Record take to a draft and opening Soft/Loud sample layers. These additional functions and Disk/Memory Tools are not part of this short core test.

The Build 45 release notes report hardware checks on macOS 15.8.3 for MIDI triggering, Mute/Solo, slot A and sample readback at 38,400 baud. The tested 55,555 baud connection failed to read back; whole-kit high-speed transfers and macOS 26/27 still require hardware verification. Treat those as separate maintainer-led compatibility tests, not prerequisites for a successful public test. If already using macOS 26/27, identify that environment and report observations separately; do not assume compatibility or incompatibility.

Windows x64 is a technical preview: the published checks cover the package/UI, not actual Windows startup or MIDI/SysEx on hardware. Built-in MIDI routing, RS232 and audio return are unavailable there. Do not apply this Mac hardware checklist to Windows as an acceptance test.

### 5. Stop safely if anything goes wrong

- On an error, no progress beyond the usual transfer time, unexpected mapping/audio or uncertain completion: stop issuing new commands. Note the last action, elapsed time, error/status and S950 display; capture a screenshot if safe. Stop Sequencer if responsive. Do not repeatedly send, delete or overwrite anything.
- If an operation offers a documented safe Cancel/Stop action, use it only when appropriate; wait for a confirmed idle state. Do not disconnect cables, force-quit during an active write or intentionally freeze the sampler. For abnormal-stop testing, a normal Sequencer stop is enough; report natural failures rather than inducing them.
- If the app remains responsive but the S950 is not, check the hardware panel without initiating another transfer. If the S950 is genuinely frozen, restarting it is the currently documented recovery; avoid interrupting any active storage write. Unsaved RAM data may be lost. Once safe, restart/reconnect as required, verify hardware state and restore the backup if necessary. If the app alone is frozen, close/reopen it only after the hardware is safe and idle. If the state is uncertain, end the session and report it rather than guessing. Never treat a timeout as proof that a write did not happen.

### 6. Submit your feedback

Use [GitHub Issues](https://github.com/ajlina311-lab/950-studio/issues/new/choose) (User test for the session; Bug report for a specific defect) or [Discord](https://discord.gg/AunScWHVu). Submit once, in either language. One defect per issue; add to an existing matching issue if possible. Attach only shareable screenshots, short recordings or relevant logs if available.

## 简体中文

### 1. 测试准备

**风险提示：** 本软件可能导致 S950 死机。测试前请将原有 Program **连同采样**备份至平时使用的可靠存储介质，并确认备份可读。使用可丢弃素材和不重名的测试名称，分阶段保存。真机内存中的 Program 或软件离线工程不一定等于持久化的真机备份。写盘过程中不要拔出介质或断电。若采样器死机，目前公开文档给出的恢复方式为重启 S950 本机。

- 使用 Apple Silicon Mac（macOS 13 或以上）、Akai S950、受支持的 MIDI/数据连接，并将 S950 音频输出接至声卡或调音台。按所选版本指南安装、连接，有校验文件时核对下载完整性。关闭占用同一端口的软件，监听音量从低开始。
- 记录软件版本/Build、Mac 型号及芯片、系统完整版本、S950 系统版本及内存（如知道）、接口/转接器型号、连接方式、MIDI 端口及通道、串口波特率（如适用）。检查剩余采样内存；改动前先确认真机已有音色能够正常触发。
- 建议准备三个可公开的单声道 PCM WAV 或 AIFF，44.1 kHz/16-bit：`TSTKICK` 和 `TSTHAT`（0.2–0.5 秒，声音易区分），`TSTTONE`（约 1 秒的稳定持续音）。如名称已存在，改用不重名的名称。上述为建议测试输入，并非 S950 原生格式或完整格式支持声明。

### 2. 核心测试 — 制作并播放一套小鼓组

建议预留约 15–25 分钟，不含安装、备份与排障。依次执行 T01–T06，时间有限也可选择实际需要的部分。发现风险或状态不明时立即停止。每项标记 **PASS（通过）/ FAIL（失败）/ BLOCKED（受阻）/ SKIP（跳过）**。只有观察到预期结果才能标记通过；前置步骤失败导致无法继续时记为受阻。无 S950 的用户只报告离线测试，真机项目记为跳过。

| 编号 | 操作 | 预期结果 |
| --- | --- | --- |
| T01 — 采样导入与传输 | 导入 `TSTKICK`、`TSTHAT`，检查波形，裁掉底鼓尾部一小段并记录前后数值。用受支持的连接先发送一个采样，完成后再发送另一个。检查 S950 采样列表，条件允许时从真机试听。记录耗时和连接设置。 | 真机存在两个名称及声音正确的采样，无意外覆盖、传输错误或死机。软件内试听不代表真机传输成功。 |
| T02 — Program 映射 | 新建可丢弃的 `TSTKIT` Program。将底鼓、镲分别分配至 MIDI Note 36、42，使用独立 Keygroup，每组仅覆盖指定音符。采样到位后发送 Program，在真机选中它，条件允许时检查真机映射。 | 真机存在该 Program；36 播放底鼓，42 播放镲。没有其他 Keygroup 覆盖时，相邻未分配音符 37、41、43 应无声。无采样缺失或映射错误。 |
| T03 — 真机触发 | 在 Sequencer 使用相同的 MIDI 通道及音符编号，设 100 BPM、4/4、一小节 16 步（或等效网格），底鼓置于第 1/9 步，镲置于第 5/13 步。播放四小节后停止，监听 S950 的音频输出。 | 四小节交替播放正确，无明显漏音或多余触发；停止后不再产生新触发（允许自然尾音结束）。 |
| T04 — 起止点参数 | 停止 Sequencer，打开底鼓采样编辑，记录原始 Start/End。将 Start 后移约原播放区间的 10%，按支持的真机更新方式应用后重新触发。恢复 Start，将 End 提前至原区间约 70%，应用后再触发。确保 Start 小于 End，完成后恢复原值。 | 真机可听到起点变化对起音/时间的影响，以及终点提前导致的播放缩短。无法听辨时报告不确定，不记通过。有条件时核对真机参数。 |
| T05 — 循环参数 | 导入并发送 `TSTTONE`，在 `TSTKIT` 中分配 Note 60 并发送更新后的 Program。用长按 MIDI 音符、可持续发声的播放/包络设置，对比 Loop 关闭与开启；选取采样内部循环区间（如支持可用 25%–75%）。松开音符，恢复 Loop 关闭并确认播放。 | 开启循环时，长按音符的持续音超过原始长度；关闭时自然结束。无卡音或死机，循环爆音可另行反馈。若不支持持续触发或所需循环模式，记为跳过。 |
| T06 — 安全保存及重载 | 停止播放，确认传输完成。按平时 S950 支持的存储方式，将测试 Program **连同采样**保存至新名称或独立介质。在原始数据已备份、重载安全的情况下重新载入测试鼓组，验证 Note 36、42，以及已添加时的 60。 | 保存内容可重载且播放正确。记录存储方式及是否实际重载验证；仅看到保存成功提示不能视为通过重载测试。 |

T02 完成后以及需要保留的参数修改完成后，应分阶段保存。支持时使用独立测试名称，不覆盖生产鼓组。没有可靠的备份介质时，不执行可能危及原始数据的真机修改。

### 3. 可选公开功能 — Build 45

仅在核心流程稳定后进行，分别记录结果。

| 编号 | 操作与预期结果 |
| --- | --- |
| E01 — Sequencer | 播放测试节奏，依次静音镲、解除静音、Solo 底鼓、解除 Solo；真机声音应与启用的行一致。停止后执行 Copy to next bar，核对第二小节是否一致。使用设备已保存 Clip 的功能时，可重开测试 Clip 核对节奏。 |
| E02 — Program slots | 在 A 槽分配或使用可丢弃的 Program，切换至另一个安全 Program 后手动召回 A，核对真机实际 Program/映射。B–D 可另行测试，不预设已有真机验证。 |
| E03 — 离线工程 | 将鼓组、已有本地采样音频及 Clip 保存为离线工程，在不写真机的情况下重新打开至 Edit Program，检查映射、可用音频及节奏。记录本地缺失的采样。此项不替代 T06 的真机备份。 |
| E04 — 采样读回 | 支持的串口连接能在 38,400 baud 工作时，读回一个可丢弃的采样，核对名称、大致时长和声音，记录耗时及设置。读回成功不代表写入可靠。 |
| E05 — 异常恢复 | 仅在整套传输、Disk 或 Memory Tools 操作自然处于待确认或结果不明状态时，确认设备安全、可响应后重连，使用文档所述的重新核对流程。重试前检查真机实际内容是否与预期一致，记录软件能否正确处理待确认状态。未遇到则跳过，不主动中断写入。 |

### 4. 公开功能与待验证功能

README 已公开采样导入/裁剪、采样及 Program 发送、键位映射、Sequencer 触发及 Start/End/Loop 编辑。Build 45 还公开上述扩展流程，以及高密盘镜像 Program 导入、将已核实的 Record take 加入草稿、打开 Soft/Loud 层采样等功能。后面这些功能及 Disk/Memory Tools 不纳入本次简短核心测评。

Build 45 发布说明记载：在 macOS 15.8.3 上，已进行 MIDI 触发、Mute/Solo、A 槽召回及 38,400 baud 采样读回的真机核对；55,555 baud 在该次连接中未读通，高速整套鼓组传输及 macOS 26/27 仍待真机验证。将后者留作维护者主导的专项兼容性测试，不作为普通公测通过条件。如果本身使用 macOS 26/27，请单独标明环境及现象，不预设兼容或不兼容。

Windows x64 为技术预览，发布记录仅确认安装包及包内界面，实际 Windows 启动及 MIDI/SysEx 真机通信仍待实测；该预览不提供内置 MIDI 直通、RS232 和音频回传。不要将本 Mac 真机清单作为 Windows 验收标准。

### 5. 异常时安全终止

- 报错、超过正常传输耗时仍无进展、映射或声音异常、结果不明确时，停止发送新指令。记录最后操作、已耗时间、错误/状态及 S950 屏幕；安全时截图。Sequencer 仍响应则先停止播放。不要反复发送、删除或覆盖。
- 如果当前操作提供文档明确支持的安全 Cancel/Stop，可在适用情况下使用，等待确认空闲。不在写入期间拔线、强退软件或故意制造死机。异常终止测试可通过正常停止 Sequencer 完成基础检查；故障恢复只记录自然发生的故障。
- 软件响应而 S950 无响应时，先检查真机面板，不发起新传输。若确认 S950 死机，当前文档给出的恢复方式为重启 S950；避免中断仍在进行的存储写入，未保存的内存数据可能丢失。安全后按需重启/重连，核对真机状态，必要时恢复备份。若仅软件卡死，在真机确认安全、空闲后退出并重开。状态无法确认时结束测试并反馈，不凭猜测继续。超时不等于写入未发生。

### 6. 提交反馈

通过 [GitHub Issues](https://github.com/ajlina311-lab/950-studio/issues/new/choose)（User test / 使用测评用于整次体验，Bug report / 问题反馈用于单个故障）或 [Discord](https://discord.gg/AunScWHVu) 提交。任选一个入口、任意一种语言提交一次即可。一条 Issue 尽量只记录一个故障；已有相同问题时可补充至原 Issue。可附公开的截图、短录屏或相关日志（如有）。

## Feedback template / 反馈模板

Copy this block and fill in either language. / 复制以下模板，使用中文或英文填写即可。

```text
App version / Build（软件版本）:
Computer / chip / OS（电脑/芯片/系统）:
S950 OS / RAM（采样器系统/内存，如知道）:
Interface / adapter / connection（接口/转接器/连接）:
MIDI ports / channel / baud if applicable（端口/通道/波特率）:
Storage / backup method（存储与备份方式）:
Test file format / duration（测试素材格式/时长）:

Results / 结果（PASS / FAIL / BLOCKED / SKIP）:
T01:   T02:   T03:   T04:   T05:   T06:
E01:   E02:   E03:   E04:   E05:
Transfer / total active time（传输/实际操作耗时）:

For a problem / 如遇故障:
Test ID + last action（编号及最后操作）:
Exact steps（具体复现步骤）:
Expected / actual（预期/实际结果）:
App status / S950 display / audio（软件/真机屏幕/声音状态）:
Frequency（自然发生次数/尝试次数；不必冒险复现）:
Recovery / data loss（恢复方式/是否丢失数据）:
Screenshot / recording / log if available（截图/录屏/日志）:

Usual workflow vs 950 Studio（与原工作流程比较）:
Most useful feature（最有用功能）:
Biggest obstacle（最大阻碍）:
One priority improvement（最希望优先改善的一项）:
```

Thank you for testing with real hardware. A partial, accurately reported test is more useful than an unverified pass. / 感谢参与真机公测。准确记录的部分测试，比未经验证的全部通过更有价值。
