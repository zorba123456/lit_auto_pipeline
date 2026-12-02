# CNKI 深度抓取与 AES 更新：运行说明

## 数据链路与时间

- `prompt_cnki_web.sh` 每天 10:00、17:00 提醒；用户点「立即执行」后，有头 Edge 运行 `aes-feeds/cnki_downloader.py --mode web`，必要时人工通过滑块。代码生成 `aes-feeds/cnki_{code小写}.xml` 和供订阅使用的 `aes-feeds/cnki_{CODE大写}_cleaned.xml`，并尝试推送 `aes-feeds` 仓库。不要用 `--mode rss` 代替网页深爬，也不要用 `--reset-journal` 处理日常漏抓：后者会删除该刊历史 XML 与去重记录。
- AES 工作台的 11 本 CNKI 在 `~/coding/aes-workbench/feeds.yaml` 注册为 GitHub Raw 的 `_cleaned.xml` URL；**不是直接读取本地 `aes-feeds` XML**。`rss_aggregator.py --mode journal` 的 cron 每分钟检查是否到期，每刊成功抓取后按 `interval: 30` 分钟再次拉取；微信源才走本地 XML。Feedly/Inoreader 与 AES 独立轮询，谁先显示取决于各自刷新时间；AES 的列表日期是入库时间，不是最后巡检时间。
- 查延迟先对时：`git -C aes-feeds log -5 --format='%h %ad %s' --date=iso` 确认 XML 的实际提交（必要时 `git show --stat <sha>`），再看 AES `/api/feeds` 对应源的 `last_at`（UTC）、`last_status`、`last_new`；若已到下次抓取且仍缺条目，再查 `/api/entries?feed_id=…` 与 `~/coding/aes-workbench/data/rss_aggregator.log`。不能只看本地 XML 修改时间、Git commit 标题或工作台未读数。

## 抓取状态与补抓

- 最新一期不依赖默认网络首发页是否为空，独立点击最新期、校验期号与目录行，最多点击两次，每次等待异步加载。目录未取到时标 `INCOMPLETE`／「待复查」，保留调试 HTML；**当轮没有独立队列立即复查，下一次定时深爬才会重试该刊**。日志可能仍写「完成」且进程退出码为 0，不能只看退出码判定全刊成功。网络首发视图另行检查，不能拿正刊的等待条件判断首发是否为空。
- 「检索暂无数据」不等于没有新文献；单刊补抓用 `venv/bin/python -u aes-feeds/cnki_downloader.py --mode web --journal CODE`，它会写 XML、去重日志并尝试推送，**不是只读检测**。优先核对 `logs/cnki_web.log` 中每刊「发现 N 篇」、`待复查`、新条目数，再核对 `_cleaned.xml` 的期号/条目与远端对应文件。执行前避开定时任务及同一 Edge 会话。若持续待复查，需要人工检查网页/滑块和日志，当前没有保证自动报警或任务级非零退出。
- 2026-12-01 修复了「默认页空白导致跳过最新期并误报无新增」的旧分支，补入此前漏抓的期号；`XHYX` 与 `ZGJG` 单刊重跑分别补入 4、13 条。知网的加载行为变化或改版**可能**触发了既有漏洞，但没有前后网页快照可证明改版。单元回归测试与当日真实补抓通过，不代表每次知网网页都能返回目录。

## 网络首发误标与修复（2026-12-03）

- **故障：**12 月 2 日 17:05 的 [RSS 更新 `3187264ad`](https://github.com/zorba123456/aes-feeds/commit/3187264ad) 把《实用皮肤病学杂志》（`SYPF`）第 5 期 24 条旧文误标为「网络首发」，并换了 RSS GUID；AES 按同源 GUID 识别条目，因此将其作为新增，保留了原正刊记录。首发标签选中、列表非空不代表切换完成；例如 `401-408` 是正刊页码，不是首发日期。没有故障时的完整页面快照，无法确认是切换时残留旧目录，还是知网返回了正刊内容。
- **修复：**[代码 `86faf93a3`](https://github.com/zorba123456/aes-feeds/commit/86faf93a3a1511124327dae14026f5c80ebca5de) 已推送并同步到本机定时任务。首发视图独立校验：切换后要求目录内容变化并稳定，所读文章必须有可解析的首发日期。空页、旧目录或页码不能当作首发，记「待复查」，不阻挡已验证的正刊结果。已编期的同篇文献不被首发覆盖；真正的首发转为正刊时仍沿用原 GUID 和发布日期。
- **存量：**本次只发布代码与测试，未改 RSS、去重日志或 AES 的 24 条重复记录。先观察 Inoreader，不手动刷新；排查时先核对订阅地址和「Last crawled」/抓取日志，再看是否启用了过滤。处理 AES 存量前先核对收藏和已读状态，不清空源重建。

## 版式指纹（非整页快照）

- 成功读到当期目录时，`cnki_layout_monitor.py` 对期号树、文章行、标题链接、作者、页码等选择器记录布尔指纹到 `data/cnki_layout_snapshots.json`；同刊同日只留一条，保存最近 120 天。结构键变化会触发 macOS 通知和通知中心报告；首次记录仅建立基线。当日已在 `XHYX`、`ZGJG` 的真实页面建立基线，其余刊须等后续成功抓取后各自建立。
- 只做页面内检查，不额外抓网页、不保存整页 HTML。初始两条记录共 974 字节；按 11 刊 × 120 天估算约 0.6 MB。另有失败时的调试 HTML，由爬虫独立保存，不属于版式指纹存储限额。
- **局限：**如果页面改到目录完全无法读取，监测会跳过而不是报「结构变化」；必须同时监看抓取日志的目录条数和 `INCOMPLETE`。这不是全覆盖的改版检测/失败报警机制。

## 验证与留意

- 首发回归：在项目根目录执行 `PYTHONPATH=aes-feeds venv/bin/python -m pytest -q aes-feeds/tests/test_cnki_net_first.py`。历史 RSS 回放拦截全部 24 条误标。发布前相关测试 74 项通过，另排除 1 项已知旧断言（要求 XML 上限 30，现行为 120）。
- 人工通过滑块后用有头 Edge 只读实测：`SYPF` 第 5 期正刊 33 条，首发页为空、未误抓；`XHYX` 第 5 期正刊 39 条，首发页 20 条带日期记录均通过目录校验。实测没有调用发布入口，不等同于已完成下一轮正式深爬。
- 只读状态检查不运行 `--journal` 或 `--reset-journal`；需要实际补抓时先区分「页面能读」「XML 已写」「去重后新增」「远端推送」「AES 已摄取」五个阶段。
