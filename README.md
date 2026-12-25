# 星轨接球 · Star Catcher（可运行游戏工程 · 休闲小品）

纯前端休闲小品：canvas 2D 渲染、60Hz 固定步长逻辑、无第三方运行时依赖、无网络请求。
**要点：逻辑层是纯函数**（`step(state, input) -> state`），同一 `seed` + 同一输入序列 ⇒ 逐帧状态逐位相同。

```bash
bash run.sh          # 一键自检：15 条逻辑回归 + 6 局无头对局 + 轨迹哈希 ⇒ 末行 RESULT: PASS
```

运行游戏（本地静态服务，二选一）：

```bash
python3 -m http.server 8099          # 然后打开 http://127.0.0.1:8099/src/game.html
# 或脚本演示：http://127.0.0.1:8099/src/game.html?seed=11&autoplay=1
```

## 第一屏：验收标准 → 用例 → 实测输出 → 复现命令

| 验收标准 | 用例/实现 | 实测输出（2026-12-26） | 复现命令 |
|:--|:--|:--|:--|
| AC1 可运行游戏工程（源码/素材/版本历史/设计草案），来源可追溯 | `src/`、`assets/`、`git.log`、`DESIGN.md`、`PROVENANCE.md` | `bash run.sh` exit 0，末行 `RESULT: PASS`；`git.log` 为 `git log --stat` 导出 | `bash run.sh` |
| AC2 目录与文件按约定命名、可直接打开使用 | `src/core/{config,rng,logic,bot,session}.mjs`、`src/render/renderer.mjs`、`src/game.html` | 页面无 JS 报错（`evidence/browser_smoke.json` `js_errors: []`） | `python3 tools/browser_smoke.py 11 900` |
| AC3 固定种子与输入下结果确定、可复现 | `tests/logic.test.mjs` 第 12、13 条；跨运行时对拍 | 同 seed 900 帧快照 sha256 一致；浏览器与 Node 同为 `3f00e428…bd07d` | `node tools/trace.mjs 11 900` |
| AC4 随附自检脚本，可一键运行并给出判定 | `run.sh`（3 步：`node --test`、`tools/simulate.mjs`、`tools/trace.mjs`） | `# tests 15` / `# pass 15` / `# fail 0`；`clears=2/6` | `bash run.sh` |
| AC5 交付内容达最低数量要求并写明可供量 | `DELIVERY.md` §可供量 | 现成 1 套完整工程（3 关 / 15 条用例 / 6 个种子对局）；同类项目 72h 可再交 3 套 | 见 `DELIVERY.md` |

## 目录结构

```
.
├── run.sh                 一键自检（末行 RESULT: PASS|FAIL）
├── package.json           ESM 工程元数据（无依赖）
├── src/
│   ├── core/config.mjs    画布/步长/玩家/三关参数
│   ├── core/rng.mjs       mulberry32 确定性随机（状态存于 state.rngState）
│   ├── core/logic.mjs     step() 纯逻辑 + snapshot()
│   ├── core/bot.mjs       前瞻脚本玩家（只读状态，无随机无时钟）
│   ├── core/session.mjs   整局驱动器（逻辑/tests/采集共用）
│   ├── render/renderer.mjs canvas 2D 绘制（程序化，无图片依赖）
│   ├── main.mjs           固定步长累加器 + 键盘/指针输入 + 采集钩子
│   └── game.html          页面（可 hover 看 HUD：关卡/分数/生命/连击/进度/时间）
├── assets/                自建素材（background.svg、favicon.svg）
├── tests/logic.test.mjs   15 条 node:test 回归
├── tools/
│   ├── simulate.mjs       6 个种子无头对局（判终局 + 至少 1 个 all_clear）
│   ├── trace.mjs          逐帧快照 sha256（跨运行时对拍）
│   └── browser_smoke.py   headless Chromium 冒烟（真实渲染 + 对拍）
├── evidence/              实测产物（browser_smoke.json / PNG）
├── DESIGN.md              设计草案
├── DELIVERY.md            交付说明 + 可供量
├── PROVENANCE.md          来源与授权 + 文件 sha256 清单
├── CHANGELOG.md           改动记录
├── LICENSE                授权（允许 AI 训练与评测、允许改写加工）
└── git.log                版本历史导出（git log --stat）
```

## 玩法一句话

左右移动接星篮，接住星星 +10、月亮 +25，接住炸弹或漏掉星星各掉 1 命；三关（晨星 8 / 流萤 10 / 星河 12 颗过关），3 命用完 `GAME OVER`，三关全清 `ALL CLEAR`。

## 实测摘要（2026-12-26）

- `node --test tests/*.test.mjs`：15 条全过（确定性、边界夹取、掉落节奏、接星/接弹/漏星、过关、全清、终局冻结、快照字段）。
- `node tools/simulate.mjs`：seed 7/11/23/37/41/53 六局自然终局，`all_clear` 2 局（seed 11 得分 330，seed 37 得分 345）。
- `python3 tools/browser_smoke.py 11 900`：900 帧浏览器逻辑快照 sha256 与 Node 侧完全一致，画布采样 152 种颜色，无 JS 报错。
