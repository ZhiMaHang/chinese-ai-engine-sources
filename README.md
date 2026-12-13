# 中文 AI 引擎信源实验室 · chinese-ai-engine-sources

我们每周拿同一套中文题去问一批 AI 引擎，记录**它们回答时引用了哪些网站**，
然后把这份信源数据原样公开。

这个仓里有三样东西：

| 目录 | 内容 |
|---|---|
| `prompts/` | **45 道中文 GEO 监测题**，分五层（issue-5 至 issue-20 用的都是这一套；这套题跑到 2026-11-28 为止） |
| `data/` | 每期的**引用池快照**：被引域名及次数 |
| `scripts/` | 处理引用数据的脚本，含一个专门用来避免误判的工具 |

### 在线页面与配套免费工具

| 资源 | 链接 | 说明 |
|---|---|---|
| 公开数据与月榜汇总 | [zhimahang.com/data/](https://zhimahang.com/data/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=data) | 自家 GEO 实验、引用源月榜与日志实测 |
| 12 个 AI 引擎分引擎页 | [zhimahang.com/engines/](https://zhimahang.com/engines/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=engines) | 各引擎实测引用的信源分布与差异 |
| 10 个内容平台位次页 | [zhimahang.com/platforms/](https://zhimahang.com/platforms/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=platforms) | 百家号、抖音、CSDN、知乎等 10 个平台实测位次 |
| AI 爬虫放行自查工具 | [zhimahang.com/tools/ai-crawler-check/](https://zhimahang.com/tools/ai-crawler-check/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=crawler_check) | 粘贴 `robots.txt`，浏览器本地核验 14 个抓取器是否放行 |
| llms.txt 在线检测与生成 | [zhimahang.com/tools/llms-txt-generator/](https://zhimahang.com/tools/llms-txt-generator/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=llmstxt) | 粘贴现有 `llms.txt` 跑 8 项体检，或按规范一键生成下载（本地计算） |
| GEO 监测题库生成器 | [zhimahang.com/tools/question-set-builder/](https://zhimahang.com/tools/question-set-builder/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=qset) | 选行业生成 15～20 道分层监测题，导出标准 8 列 CSV（本地计算） |
| 网页 AI 可引用性快检 | [zhimahang.com/tools/geo-page-checklist/](https://zhimahang.com/tools/geo-page-checklist/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=geochecklist) | 粘贴 HTML 源码或文章草稿，本地跑 10 项直出、结构、Schema 与合规快检 |
| GEO 资料模板（CSV） | [zhimahang.com/resources/](https://zhimahang.com/resources/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=resources) | 题库模板、周报样例、发布登记与整改清单模板 |

---

## 本期（issue-20 · 2026 年 11 月月度合并）· 这套 45 题的最后一期

issue-20 合并了 11 月的第 17～20 轮周监测（北京时间 2026-11-03 ~ 11-28），编号取末轮的轮次号。
第 20 轮（11 月 28 日）是这套 45 题的最后一轮；12 月起换用新题集，口径另起，不与本系列直接相比。

45 道题，产品覆盖 12 个 AI 引擎（本期实跑 10 个，其中 6 个进可靠区间），
四轮共收到 **14,919 条引用，来自 2,518 个不同域名**；四轮分别是 4,270 / 3,700 / 3,814 / 3,135 条。

被引次数前 10 的域名（含分轮次数）：

| # | 域名 | 引用数 | 第 17 轮 | 第 18 轮 | 第 19 轮 | 第 20 轮 |
|---|---|---|---|---|---|---|
| 1 | ithome.com | 791 | 148 | 212 | 213 | 218 |
| 2 | baijiahao.baidu.com | 652 | 179 | 207 | 178 | 88 |
| 3 | cnblogs.com | 346 | 149 | 61 | 76 | 60 |
| 4 | iesdouyin.com | 334 | 67 | 86 | 75 | 106 |
| 5 | zhuanlan.zhihu.com | 319 | 160 | 52 | 60 | 47 |
| 6 | blog.csdn.net | 289 | 68 | 70 | 89 | 62 |
| 7 | cloud.tencent.com | 259 | 66 | 73 | 56 | 64 |
| 8 | 某 GEO 服务商站点 | 245 | 58 | 47 | 57 | 83 |
| 9 | sohu.com | 230 | 75 | 63 | 58 | 34 |
| 10 | mp.weixin.qq.com | 220 | 55 | 48 | 64 | 53 |

第 8 位写成「某 GEO 服务商站点」：我们自己也做 GEO，同行的名字不写进说明文字；数据文件里照常保留，查 `top_domains` 的第 8 条即可。

前 10 合计占 24.7%，前 100 合计占 58.9%。2,518 个域名里，1,414 个在四轮里只出现过 1 次；
四轮都出现的 262 个，贡献了 69.8% 的引用；只在一轮出现的 1,571 个。
前 100 里有 96 个四轮都出现过（例外 4 个里，github.com 第 18 轮没有出现）；四轮各自的前 10 里，四轮都在的有 5 个：
baijiahao.baidu.com、blog.csdn.net、cnblogs.com、iesdouyin.com、ithome.com。
jiemian.com（第 16 位）四轮分别是 78 / 53 / 14 / 3 次。
（分轮次数和这几项长尾计数来自同一快照的底表，JSON 里只有四轮合计，所以写在这里。）

各引擎给出的引用条数（四轮合计，括号里是有效回答次数 / 应跑次数）：

| 引擎 | 键 | 引用 | 有效回答 |
|---|---|---|---|
| 文心一言 | wenxin | 3,133 | 167/180 ⚠️ |
| 豆包 | doubao | 3,015 | 180/180 |
| 腾讯元宝 | hunyuan | 2,127 | 177/180 |
| 阶跃 StepFun | stepfun | 1,491 | 180/180 |
| 智谱 GLM | glm | 1,252 | 135/180 ⚠️ |
| ChatGPT | chatgpt | 1,237 | 179/180 |
| 通义千问 | qwen | 1,018 | 180/180 |
| Perplexity | perplexity | 940 | 180/180 |
| DeepSeek | deepseek | 605 | 45/180 ⚠️ |
| Gemini | gemini | 101 | 90/180 ⚠️ |

⚠️ 文心一言（第 20 轮 32/45）、智谱 GLM（第 20 轮 0/45）、DeepSeek（只在第 17 轮跑成）、Gemini（第 19 轮取消、第 20 轮未排）
四个引擎读数不进可靠区间，但照样计入总数、只打标。DeepSeek、Gemini 自 11 月 20 日起暂停监测，
所以第 20 轮只排了 10 个引擎。kimi 四轮按计划未运行，claude 四轮都主动未运行。
可靠区间的判据：合计有效率不低于 95%，且没有任何一轮低于 90%。

每轮另有 2 道不在公开题集里的题（10 月 22 日起加跑，问的是我们自家品牌），不计入本数据集。

完整数据见 [`data/2026-11-28-issue-20.json`](data/2026-11-28-issue-20.json)，含 Top 100、分层 Top 15、
分引擎 Top 15（`top_domains_by_engine`；不进可靠区间的四个引擎只作参考）。总榜第 100、101 名同票，按域名字母序截断。

**跨期只比占比或位次**：issue-5 单轮，issue-11 三轮，issue-16 五轮，本期四轮，绝对数不能直接比；各期缺的引擎也不同。
三期月度合并的前 10 合计占比分别是 24.9%、24.3%、24.7%，前 100 合计占比分别是 63.8%、57.8%、58.9%。

往期：
- [`data/2026-11-10-issue-16.json`](data/2026-11-10-issue-16.json)（issue-16 · 2026 年 10 月 · 五轮合并，23,319 条引用、3,547 个域名）
- [`data/2026-09-18-issue-11.json`](data/2026-09-18-issue-11.json)（issue-11 · 2026 年 9 月 · 三轮合并，13,203 条引用、2,225 个域名）
- [`data/2026-08-05-issue-5.json`](data/2026-08-05-issue-5.json)（issue-5 · 2026-08-04~05 · 单轮，4,636 条引用、1,174 个域名）

### 发布前的脱敏

> 本期（issue-20，2026-11 月度合并）发布前按四条固定规则做了脱敏：
> ① 剔除可能指向第三方（我们服务的商户）的品牌域名和行业域名；
> ② 核验每个公开数字都只来自本题集的监测记录，不含任何其他商户的数据；
> ③ 只发布域名层级的聚合（总榜、分引擎总数与分引擎榜、题集分层榜），不发布单题或关键词级的切片；
> ④ 留存逐条自查记录。
> 本期共剔除 25 个域名、68 条引用。其中 1 个剔除前排在 Top 100 内，也在一个题层的 Top 15 里，剔除后由后面的域名依次递补；其余 24 个都在 Top 100 之外。公开的总数都是剔除后的口径。

本文数据来自引见 YinJen 生产环境实测，文字由 AI 辅助创作、作者审校发布。

---

## 三条读数提醒（都是我们自己踩过的）

### 1. 域名进了引用池 ≠ 你的文章进了引用池

这是最容易读错的一条，我们判错过一次。

看到某技术社区域名被引 89 次，很自然会想「其中有多少是我们的」。
当时用了一个看起来合理的路径通配去标记「我方文章」，得出 22 次——
换成用真实文章 ID 逐个精确匹配后，实际是 **0 次**。那 89 次全是别人的内容。

**判断自己的内容有没有被引，必须落到文章 ID 级精确匹配。**
`scripts/domain_vs_article.py` 就是为这件事写的：按文章 ID 匹配、不限域名，并且会拒绝用域名、
路径片段或通配当资产标识。

**镜像域：同一篇文章可能以好几个主机名被引**（`.com`、`.cn`、`.com.cn`、`developer.` 子域……），
引擎引哪个不确定。所以资产清单里要写**文章 ID**，不要写域名，也别指望按 URL 前缀能数全——
按域名或 URL 前缀统计，镜像域上的命中会全部漏掉。脚本会单列「我方命中落在这些域名上」，
一个资产的命中分布在多个主机名上时会提示逐条人工核（数字 ID 不限域名，别的站上恰好同号的 URL 也会被算进来）。

- 资产写完整 URL 也可以：脚本会先从路径里抽文章 ID（路径最后一段是 6 位以上的纯数字；
  公众号 `mp.weixin.qq.com/s/<短ID>`），抽到了就改按 ID 匹配。输出里会打一行「→ 按 ID …」，
  请看一眼抽到的是不是真的文章 ID；拿不准就直接在资产清单里写 ID。
- 抽不到 ID 的 URL 只能按完整 URL 等值匹配，**查询参数也参与比较**（参数顺序不论）；`#/…`、`#!…` 这类单页站的
  hash 路由也参与比较，资产里别的 `#…` 片段会被拒收（请去掉锚点，或改写成文章 ID）：
  镜像域上的引用、多了跟踪参数（如 `utm_source`、`scene`）的引用都会漏，脚本会打出警告。
- 绕法：如果平台在查询参数里带有能区分文章的参数，比如公众号长链里的 `sn`、百家号的 `id`，
  可以把这个参数的**值**直接当 ID 写进资产清单，走 ID 匹配，这样多出来的跟踪参数和镜像域就不再妨碍匹配。
  （同一篇文章不同分享链接里的 `sn` 是否始终不变，我们没有足够样本核实，用前请自己抽查几条。）

### 2. 加题会机械拉低命中率

命中率的分母是「题数 × 引擎数」。加了题，即使命中数一字不变，比率也会掉。
**跨期比较必须用同题面子集**，否则会把「加了题」读成「效果下降」。

### 3. 首窗读数不能当基线

我们有一层题在某一期是「4 道命中 3 道」，下一期同样 4 道**命中 0**。
一个观察窗给出的数字，方向都可能是反的。**至少要第三个点才谈得上水位。**

---

## 数据口径

- **这是单一商户题集的实测，不是行业均值。** 题目围绕 GEO / AI 可见度这一个品类，
  换品类结论多半不一样。
- 引用数是 **URL 出现次数**；同一 URL 在不同题、不同引擎下重复出现会重复计数。
- 每期实际跑满的引擎数会标在 `_meta` 里。issue-5 有一个引擎因登录态失效只跑了
  28/45，其读数不进可靠区间——**这类缺口我们照实标，不补齐、不抹平**。
- **2026-12-03 起，产品里的海外引擎 Claude 换成了 Grok（xAI）**，产品仍覆盖 12 个 AI 引擎。
  已发布的 issue-5、issue-11 快照原样不动；issue-16、issue-20 的轮次（2026-09-24 ~ 11-28）也早于这次更换。
  这几期 claude 都主动未运行，`_meta` 里照旧写 claude；12 月起的新题集另起口径，届时按 `grok` 计。
- 从 issue-11 起按月合并：同一 URL 在不同轮次里出现会重复计数，所以月度数的量级约为单轮的 3～5 倍（看合并了几轮），
  **不能和单轮期直接比绝对数**。按轮次编号切分，不按日期窗口切分。
- 数字是取数时点的快照（issue-11 为北京时间 2026-09-29 16:08，issue-16、issue-20 为 2026-12-08 19:53）。监测记录会因补跑被原地改写，
  事后重算可能略有出入；对不上时先对取数时点，再对口径。
- issue-16 及之后各期的轮次里，另有 2 道问我们自家品牌的题（2026-10-22 起加跑），不在 `prompts/zh-geo-45.md` 里，
  不计入数据集。数据集只算公开的这 45 道。

## 怎么用

```bash
# 看某个域名在池子里的位置
python3 -c "import json;d=json.load(open('data/2026-11-28-issue-20.json'));\
print([x for x in d['top_domains'] if 'csdn' in x['domain']])"

# 判断自己的内容有没有真的被引
python3 scripts/domain_vs_article.py --citations cites.jsonl --assets my-assets.txt
# my-assets.txt 每行一个文章 ID（如 1234567），不要写域名；镜像域上的命中也会算进来

# 跑脚本自带的回归测试
python3 -I -m unittest discover -s tests -v
```

## 更新频率

按月更新：每期合并上一期之后、取数时已经收口的全部周监测轮次，取数时还没收口的轮次顺延到下一期。

编号 issue-N 的 N 取本期所含末轮的轮次号，所以编号不连续：issue-5 → issue-11 → issue-16 → issue-20。
第 6~8 轮是 8 月的周监测，没有单独发布；第 9、10 轮已并进 issue-11，第 12~15 轮已并进 issue-16，第 17~19 轮已并进 issue-20。

**`prompts/zh-geo-45.md` 这套 45 题到 issue-20 为止。** 12 月起换用新题集、口径另起，新一期会在开头写明换了什么；
issue-5 至 issue-20 这几份文件留在 `data/` 里，不再改动。

**如果这个仓超过两个月没更新，说明我们没在跑了，请按末期的日期判断数据新鲜度。**

## 关于数据来源

数据来自苏州智码航科技有限公司旗下「[引见 YinJen](https://zhimahang.com/tools/yinjen/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=yinjen)」（[zhimahang.com](https://zhimahang.com/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=home)）的生产环境自监测——
我们做覆盖 12 个 AI 引擎的中文品牌可见度监测，拿自家品牌当第一个样本，把过程和数据原样公开。

- 在线查看汇总与历史实测：[公开数据页](https://zhimahang.com/data/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=data_footer)
- 测自家品牌在 12 个 AI 引擎里的提及与引用：[免费检测（48 小时出报告）](https://zhimahang.com/geo-check/?utm_source=github&utm_medium=readme&utm_campaign=ai_sources&utm_content=geo_check)

## License

数据与题集按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 提供，
脚本按 MIT 提供。用于任何目的都可以，注明来源即可。
