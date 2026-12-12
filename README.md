# cloak-detection-suite（七站检测套件）

大白话：这是一套给浏览器做“体检”的工具。七个体检项，跑一遍就知道这台机器的“浏览器 + 出口”到底能不能过反爬——每项过还是不过、用了几秒，全写进报告。

来源：CloakBrowser 破壁实验室，2026-12-08 起 101 轮实测，当前版本 v98。实验室完整报告不在这个仓库，这里只放检测脚本本身。

## 七站是什么

| 站 | 测什么 |
|---|---|
| 本地自测 | 浏览器自身一致性（brands、平台与 UA 是否一致、WebGL 有没有上下文、worker 里外是否一致、webdriver 是不是 False） |
| rebrowser | rebrowser-bot-detector：机器人检测 |
| CreepJS | creepjs：指纹隐身程度（本机天花板 44%，见下） |
| Sannysoft | bot.sannysoft.com：机器人检测，有 settle 收敛逻辑 |
| FingerprintJS | fingerprint.com/demo：能不能拿到访客 ID（0.92 这类置信度） |
| Turnstile demo | Cloudflare Turnstile：iframe 能不能穿进去、token 有没有签发 |
| BrowserScan | browserscan.net：综合检测 |

## 怎么跑

```bash
# 先装依赖（Patchright 1.64.4 + 真 Chrome 158）
python3.12 -m venv .venv && .venv/bin/pip install -r requirements.txt
# Xvfb 跑 headed，两轮
xvfb-run -a .venv/bin/python test_detection_v98.py --group v98
xvfb-run -a .venv/bin/python test_detection_v98.py --group v98 --tag-suffix=-run2
```

单站只跑一项：`--sites "Turnstile demo"`（注意站名是全名 `"Turnstile demo"`，写 `"Turnstile"` 会 0 站点空跑）。自测：`xvfb-run -a .venv/bin/python own_chromium_v98.py --selftest`。

输出：每站 raw 文本 + `summary.json`，默认落在 `rounds/r101-own-version-v98/` 下（可用环境变量 `CLOAK_OUTROOT` 改）。

## 结果怎么判

- **通过**：站点的通过条件成立（如 Turnstile 要求 `pierce_iframes >= 1` 或 token 已签发；Sannysoft 要求 passed>0 且 failed==0）。
- **部分通过**：Sannysoft 的 partial/stuck（failed>0 且 passed==0 稳定 ≥60 秒，触发一次重载后仍卡住）或 CreepJS 只拿到部分分数。
- **无有效样本**：页面根本没加载出来（两次 goto 都是 `ERR_TIMED_OUT`），不记通过也不记失败——这是出口窗口冷，不是浏览器坏了。

## 版本号进位规则

- 无实质改动也进一位版本号（v97 → v98），只为对照：own/test 两个文件的 diff 必须全是版本与轮次路径字符串，否则说明混入了行为改动。
- 落地新版本前，先 grep 核对 `OUTROOT` / `CA_HOME` 里的轮次目录写的是新轮次。
- `own_chromium_v98.py` 里 profile 常量仍叫 `PROFILE_V21`（历史名字），值是 `profile-v98`——wrapper 要设 `PROFILE_V21`，设 `PROFILE_V98` 会落空。

## 路径与环境变量（导出版已改成可配）

实验室原版写死了 `/home/hatch/...` 的绝对路径，导出版改成环境变量可配，不配就用默认值：

- `CLOAK_LAB_ROOT`：实验室根目录（默认脚本所在目录）
- `CLOAK_OUTROOT`：输出目录（默认 `rounds/r101-own-version-v98`）
- `CHROMIUM_EXE`：Chromium 可执行文件（默认 `~/.cache/ms-playwright/chromium-1255/...`）
- `CLOAK_HUMAN_DIR`：Cloak human 鼠标目录；不存在时自动回退本地 Bezier，不报错
- 代理账密只从当次环境变量 `HTTPS_PROXY` 读，绝不写进文件

## 有什么坑

1. 出口窗口分钟级翻转：同一套脚本，窗口好时 6 站全过，窗口冷时大面积未加载。跑不通先查出口。
2. Sannysoft 的 `ok` 字段只是页面里独立 `ok` 词出现次数，verdict 只看 passed/failed——`ok=0` 不是退化，别误判。
3. FingerprintJS 的 confidence 偶尔是 None，verdict 仍可能通过，只记 raw 值，不作退化定性。
4. 脱敏：输出文件自带 scrub（长 token 只留 12 位前缀）；提交前仍须按 `log-scrub-rules` 的规则复核一遍，0 残留才能公开。

## 天花板（诚实写明）

CreepJS 本机天花板 44%（worker 解锁时；worker 阻塞时 38%）。想再高要换环境（真 GPU / 真桌面 / 真实 GTK 主题），调开关没用，实验室已停调。

## 许可证

MIT，见 LICENSE。
