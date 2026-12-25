# 分账 SplitMate

> 一起花的钱，一次算清：谁垫了、谁该给谁、转几笔最省事。

周末自驾回来，微信群里躺着 10 条「我先垫了」的转账记录，Excel 里三列数字对不上，计算器按到小数点后两位还是差 1 分钱。分账 SplitMate 把这件事收进 4 个页面：记一笔自动算清每人该担多少，余额实时归零，再给出转账次数最少的结清方案——不用注册、不联网、不申请任何权限。

![分账首页：川西自驾 5 人的总支出、成员净额、谁欠谁与分类花费](screenshots/01-home.png)

`Android 8.0+` · `离线可用` · `不申请任何权限` · `零第三方依赖` · `APK 约 103 KB` · `v1.0`

---

## 一眼看懂

### 原来有多麻烦

- **谁垫了多少、谁该担多少，全靠记性**：5 个人 10 笔开销，付款人和参与人经常对不上；合租的水电燃气谁交过哪个月，翻聊天记录要翻半天。
- **尾差 1 分钱，账就平不了**：100 块 3 个人分，33.33 × 3 = 99.99，总有一分钱不知道记在谁头上；按份数分（有人带娃算 2 份）更没法心算。
- **结清方案东一笔西一笔，还不敢改账**：明明 3 笔能结清，却按人头转了 6 笔；结清后才发现有一笔记错，一动账，历史金额全乱。

### 它怎么解决

1. **记一笔，自动算清每人该担多少** → 均摊、按份数、自定义三种分法；金额全程按「分」做整数运算，尾差按确定规则补，永远不多不少正好等于总额。
2. **首页直接看「谁欠谁」** → 成员净额（已付 − 应担）、分类花费、最少转账方案一屏看全；每个人该收多少、该付多少，都有据可查。
3. **一键结清，也敢改账** → 结清生成一条带转账明细的历史快照；之后新增支出自动进入下一期，撤销结清能退回上期，编辑旧支出不改变它属于哪一期。

### 界面一览

| 画面 | 说明 |
| --- | --- |
| ![首页](screenshots/01-home.png) | **账本**：总支出 ¥4,165.50、人均 ¥833.10、5 位成员净额、谁欠谁（前 3 笔）、分类花费占比与最近支出。 |
| ![明细](screenshots/02-expenses.png) | **明细**：10 笔支出按天分组（今天 / 昨天 / 12月22日），支持「全部 / 未结清 / 已结清」和 6 个分类筛选，已结清单独标注。 |
| ![记一笔](screenshots/03-add-sheet.png) | **记一笔**：两栏弹层；预填「烤全羊 ¥680.00」，5 人均摊实时预览「共 5 人，人均 ¥136.00 · 刚好分完」。 |
| ![结算](screenshots/04-settle.png) | **结算**：本期支出 ¥3,865.50、待结清 8 笔；成员已付 / 应担 / 净额逐行列出；最少 4 笔转账与历史结算入口。 |
| ![我的账本](screenshots/05-books-sheet.png) | **我的账本**：2 个示例账本（川西自驾 5 人 / 合租 12 月）一键切换；新建账本、成员管理、重命名、删除都在这里。 |

### 30 秒上手

1. 安装 APK → 打开 → 点「载入示例数据」先逛一圈（不会自动写入；已有数据时载入前会确认）；在「账本」页点「＋ 记一笔」，填标题金额、选付款人、勾参与人、挑分摊方式，保存后余额立即重算。
2. 切到「结算」页看「最少转账方案」，复制文案发群里，线下转完点「标记已结清」，记错了就「撤销上次结清」；在「设置」里导出 xlsx、备份/恢复 JSON、切换大字模式，或从空白开始 / 清空全部数据。

### 功能清单

- **账本、成员与记一笔**：多账本切换；增删成员（参与过支出的成员不可删，防止历史失去归属）、重命名、删除账本（至少保留 1 个）；记一笔支持标题、金额、分类、付款人、参与人、日期、备注，均摊 / 按份数（1–9 份）/ 自定义金额实时预览，允许「代付」，编辑保留原录入时间。
- **明细与详情**：按天分组、当日合计；状态 + 分类双筛选；点开看分摊明细与结清状态，可编辑或二次确认删除。
- **结算**：成员余额（已付 / 应担 / 净额）、贪心转账方案、复制文案、分享、标记已结清、撤销上次结清、历史结算回看。
- **数据与隐私**：数据只存本机 `files/splitbill.json`；原子写 + `.bak` 回退；xlsx 导出（明细 / 结算 / 成员 3 个工作表）；JSON 全量备份与恢复；**不申请任何权限**（无 INTERNET、无存储、无通知）；横屏平板两栏、窄屏单列，大字模式 1.2 倍。

### 下载安装

- 下载 [`releases/SplitMate-v1.0.apk`](releases/SplitMate-v1.0.apk)（102,877 字节，约 103 KB，Android 8.0+）
- 发布签名：release 证书 `CN=GrayGhost Portfolio`（RSA 4096，SHA-256 `0805ae3e75bdb62452253a5537e5527425fed13a42b0b770a80ba95f996e863c`）；校验方式与证书详情见 [`docs/测试报告.md`](docs/测试报告.md)。
- 镜像：[AtomGit · GrayGhost/split-bill](https://atomgit.com/GrayGhost/split-bill)（GitHub 为主仓库，内容同步更新）。
- 文件管理器点开安装；首次需允许「安装未知应用」；新版本直接覆盖安装，数据保留；卸载会清空本地数据，请先在「设置 → 导出备份」保存 JSON。完整使用说明见 [`docs/使用说明.md`](docs/使用说明.md)；本仓库是作品集项目，**不包含完整源码**，关键实现以代码片段形式放在 [`docs/技术实现.md`](docs/技术实现.md)。

---

## 技术实现

> 这一层写给工程师 / 面试官：为什么这样做、数据怎么存、核心算法、怎么验证。

### 技术选型与约束

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 语言 / 依赖 | 纯 Java 8 + 原生 View，代码拼装界面；零第三方依赖 | 不引 AndroidX / Material；逻辑全在 `core/` 与共享 `kit/` 内，APK 约 103 KB、无启动初始化负担 |
| 金额 | `long` 整数「分」，禁止 `double` 算钱 | 分摊、余额、结算全程整数；只在 xlsx 数值单元格用 `cents / 100.0`，界面格式化用整数 |
| 存储 | 本机 JSON `files/splitbill.json`，原子写 + `.bak` 回退 | 单文件可备份、可读、可手工修复；无数据库 |
| 权限 | 零权限（`aapt2 dump permissions` 只有包名） | 不联网、不读写公共存储；导出/备份走 SAF |
| 构建 / 测试 | aapt2 → javac → d8 → apksigner；42 个纯 JVM 单测（`core/` 零 Android 依赖） | 无 Gradle；分摊、余额、结算、账期、xlsx 都可直接断言 |

### 架构

```
MainActivity（壳：状态 / tab / 弹层 / 演示入口 / 导出备份 / 生命周期）
 ├─ 页面（4 tab）HomePage · ExpensesPage · SettlePage · SettingsPage
 ├─ 弹层与表单  AddSheet · DetailSheet · BooksSheet · HistorySheet · BookForms
 ├─ data/Store.java   org.json 读写 files/splitbill.json（逐项容错、备份校验）
 └─ core/（纯 Java、零 Android 依赖）SplitCore · DemoData · XlsxExport · Formats · 7 个模型
 kit/  Ui · Sheet · JsonFile · Saf · Xlsx · Money · Dates · TestKit（共享工具箱）
          ↑ JVM 单测 test/TestMain.java 直接驱动同一份 core
```

关键流程：`记一笔` → `SplitCore.allocate` 得到每人应担 → `balancesFor` 汇总 `已付 − 应担`（零和）→ `settle` 贪心出转账方案 → `settleNow` 固化快照并推进账期 `settledThrough`；明细 / 首页 / 导出都复用同一组函数。

### 数据模型

```json
{
  "app": "splitbill",
  "version": 1,
  "books": [{
    "id": "b1", "name": "川西自驾 5 人", "emoji": "🏔️", "settledThrough": 1797768000000,
    "members": [
      {"id": "m1", "name": "阿哲", "color": "#0E9F6E"}, {"id": "m2", "name": "小雨", "color": "#F2B84B"},
      {"id": "m3", "name": "老周", "color": "#E86A4A"}, {"id": "m4", "name": "Mia", "color": "#6C8AE4"},
      {"id": "m5", "name": "阿杰", "color": "#C86DD7"}],
    "expenses": [{
      "id": "e1", "title": "出发前物资", "amountCents": 20000, "category": "shop", "payerId": "m1",
      "splitMode": "equal", "date": "2026-12-18", "note": "帐篷、气罐和零食，大家先垫上",
      "createdAt": 1797588000000,
      "participants": [{"id": "m1", "weight": 1, "customCents": 0}, {"id": "m2", "weight": 1, "customCents": 0},
                       {"id": "m3", "weight": 1, "customCents": 0}, {"id": "m4", "weight": 1, "customCents": 0},
                       {"id": "m5", "weight": 1, "customCents": 0}]
    }],
    "settlements": [{
      "id": "s1", "at": 1797768000000, "totalCents": 30000,
      "transfers": [{"from": "m2", "to": "m1", "cents": 6000}, {"from": "m3", "to": "m1", "cents": 6000},
                    {"from": "m5", "to": "m4", "cents": 4000}, {"from": "m5", "to": "m1", "cents": 2000}]
    }]
  }],
  "activeBookId": "b1"
}
```

> 截取账本 `b1` 的成员、旧支出 `e1` 与历史结算 `s1`；`e2..e10`、账本 `b2` 结构相同。时间戳以 2026-12-24 的示例数据为例，实际随安装当天生成；金额单位为分。

- 金额与时间：`amountCents`、`totalCents`、`cents` 为 `long` 分；`createdAt`、`at`、`settledThrough` 为毫秒时间戳；`date` 为 `yyyy-MM-dd`。`splitMode` ∈ `equal` / `weight` / `custom`，`weight` 仅按份数有效（1–99），`customCents` 仅自定义有效。
- 容错：读盘逐项校验——金额 ≤ 0、付款人不在成员里、无成员的账本会被跳过；参与人整段缺失退化为全员均摊；备份必须 `app == "splitbill"` 且含有效账本才允许恢复。

### 核心算法

**1）分摊：整数分 + 最大余数法（Hamilton）**

- 均摊：`q = T / n`，`r = T % n`；前 `r` 个参与人各 `q + 1` 分，其余 `q` 分（顺序确定）。
- 按份数：`W = Σwᵢ`，`qᵢ = ⌊T·wᵢ / W⌋`，余数分子 `fᵢ = (T mod W)·wᵢ mod W`，补差个数 `R = T − Σqᵢ`；按 `fᵢ` 降序（相同按参与者顺序）前 `R` 人各 +1 分。
- 自定义：要求每人 `cᵢ ≥ 0` 且 `Σcᵢ = T`，否则返回 `null`；边界上 `T ≤ 0`、空参与人、空/重复 id、权重越界、未知模式一律返回 `null`；合法输入都满足「人数不变、每份 ≥ 0、总和 = T」。
- 溢出处理：`T·wᵢ` 拆成 `(T/W)·wᵢ + ((T mod W)·wᵢ)/W`，大额（万亿分）不溢出。例：1:1:1 分 0.05 → 基础各 1 分、余 2 分按顺序补给前两人 → **2, 2, 1 分**；2:1 分 0.01 → 权重 2 的余数分子 2 大于权重 1 的 1 → **1, 0 分**。

**2）余额零和**：`netᵢ = paidᵢ − shareᵢ`，只统计 `createdAt > settledThrough` 的待结清支出。付款人必在成员内；参与人已不在成员或分摊失效的部分由付款人兜底承担，因此 `Σnetᵢ = 0` 恒成立（正常与坏数据都有断言）。

**3）贪心债务简化（≤ n − 1 笔）**

```
while 存在负债方与债权方:
    取金额最大的负债方 d、金额最大的债权方 c（并列取成员顺序靠前者）
    a = min(|debt_d|, credit_c); debt_d -= a; credit_c -= a; 记一笔 d → c
```

每笔至少清零一方，因此笔数 ≤ 非零余额人数 − 1；同输入同输出，完全可解释。**这不是全局最优**：最小化转账笔数的一般问题是 NP-hard；单测用暴力枚举验证 3/4 人小规模与最优一致，并保留 5 人反例——净额 `{-500, 600, -600, -300, 800}` 时贪心 4 笔、最优 3 笔，但仍满足 ≤ 4 笔、确定、可全部清零。完整说明见 [`docs/技术实现.md`](docs/技术实现.md)。

**4）账期：用时间戳切片，而不是搬移记录**

`settledThrough`（毫秒，0 = 从未结清）是当前期与历史的边界：`createdAt > settledThrough` 计入本期。`settleNow` 生成快照（`id / at / totalCents / transfers`）并把 `settledThrough` 推到结算时刻；`undoLastSettle` 弹出最后一条快照并回退到上一条 `at`。**编辑支出保留 `createdAt`**，改金额不会让它从「已结清」漂到「本期」。

### 工程细节

- **数据不丢**：`JsonFile` 原子写（临时文件 + rename）+ `.bak` 回退；读盘逐项容错，坏一条不拖垮整本账。
- **导出与备份**：导出走 SAF `ACTION_CREATE_DOCUMENT`，无需存储权限；xlsx 为手写 OOXML，3 个 sheet、首行冻结、金额 `¥#,##0.00` 数值格式；备份为完整 JSON，恢复前二次确认并校验来源。
- **宽屏 / 窄屏**：`Ui.wide()`（≥ 760dp）时首页两栏、记一笔两栏、结算左右分栏、设置两栏；窄屏单列堆叠；`configChanges` 避免旋转重建，弹层旋转时先关后重排。
- **异常与边界**：不自动塞示例数据；空账本引导「载入示例数据 / 新建账本」；标题 ≤ 30 字、金额 `Money.parse` 且 > 0、至少 1 位参与人、按份数 1–9、自定义合计必须等于总额；删除支出 / 账本 / 清空 / 恢复 / 覆盖示例均二次确认。
- **示例数据自洽**：历史结算 `s1` 不是写死的数字，而是 `DemoData` 加入两笔旧支出后调用同一 `SplitCore.settleNow` 推导（4 笔、¥300.00）；单测再用独立复算断言两边完全一致。

### 测试

- JVM 单测 **42 个全部通过**（`42 passed, 0 failed, 42 total`）：分摊/余数/非法输入、余额零和与坏数据兜底、贪心结算与暴力最优对照、账期与撤销、文案、示例数据自洽、xlsx 结构、稳定 id。见 [`docs/测试报告.md`](docs/测试报告.md)。
- 构建验证：`SplitMate-v1.0.apk` 102,877 字节；包名 `com.dsh.splitbill`、版本 1.0 / versionCode 1、minSdk 26 / targetSdk 34、`aapt2 dump permissions` 仅输出包名（零权限）；apksigner 验签通过。XLSX 校验：JVM 解析 XML + 本机 openpyxl 二次打开——3 个 sheet，明细 12 行 / 结算 15 行 / 成员 7 行，冻结 `A2`，金额格式 `"¥"#,##0.00`，明细合计 4165.5、成员净额合计 0。
- 真机验证：Yan's Pad（2880×1800）安装运行，5 张截图来自真机；首轮截图暴露的结算净额列宽问题已修复并重新构建。

### 代码片段

> 完整源码未公开；下面摘自 `app/src/com/dsh/splitbill/core/SplitCore.java` 第 230–256 行，与 App 内实际运行代码一致。最大余数法与账期片段见 [`docs/技术实现.md`](docs/技术实现.md)。

```java
    public static List<Transfer> settle(List<Balance> balances) {
        List<Transfer> out = new ArrayList<>();
        if (balances == null || balances.isEmpty()) return out;
        int n = balances.size();
        long[] debt = new long[n];   // > 0：还应再付
        long[] credit = new long[n]; // > 0：还应收回
        for (int i = 0; i < n; i++) {
            Balance b = balances.get(i);
            if (b == null || b.member == null || b.member.id == null) continue;
            if (b.net < 0) debt[i] = -b.net;
            else if (b.net > 0) credit[i] = b.net;
        }
        while (true) {
            int di = -1;
            int ci = -1;
            for (int i = 0; i < n; i++) {
                if (debt[i] > 0 && (di < 0 || debt[i] > debt[di])) di = i;
                if (credit[i] > 0 && (ci < 0 || credit[i] > credit[ci])) ci = i;
            }
            if (di < 0 || ci < 0) break;
            long amount = Math.min(debt[di], credit[ci]);
            out.add(new Transfer(balances.get(di).member.id, balances.get(ci).member.id, amount));
            debt[di] -= amount;
            credit[ci] -= amount;
        }
        return out;
    }
```

### 项目结构

```
portfolio/repos/split-bill/
  app/                       # 本地留档，不公开；无 XML layout
    AndroidManifest.xml  res/（图标/主题/字符串）
    src/com/dsh/kit/         # 共享工具箱（Ui/Sheet/JsonFile/Saf/Xlsx…）
    src/com/dsh/splitbill/   # core/（SplitCore、模型、DemoData、XlsxExport）
                             # data/Store.java · MainActivity · 4 个 Page · 5 个 Sheet/Form
  test/TestMain.java         # 42 个纯 JVM 用例，不公开
  docs/  releases/SplitMate-v1.0.apk  screenshots/（5 张真机图）
  README.md  LICENSE  .gitignore
```

仓库只公开白名单内容：`README.md`、`LICENSE`、`.gitignore`、`releases/`、`screenshots/`、`docs/`；`app/`、`test/`、`build/`、`*.properties`、`shots.txt`、`screenshot-plan.md` 由 `.gitignore` 忽略。

### 演示 / 自动化入口

`MainActivity` 支持启动 extras，便于复现截图与验收（字符串值不含空格）：

| extra | 作用 |
| --- | --- |
| `demo=true` | 数据为空时载入 2 个示例账本；已有数据不覆盖；可加 `book=b1\|b2` 切到指定账本 |
| `tab=0..3` | 直接打开 账本 / 明细 / 结算 / 设置 |
| `sheet=add` | 打开记一笔；可加 `id=e2` 编辑，或 `title=烤全羊&amount=680.00&cat=food` 预填草稿 |
| `sheet=books` | 打开「我的账本」弹层 |
| `sheet=history` | 打开最近一次结算详情（可带 `id=s1`） |

```sh
am start -n com.dsh.splitbill/.MainActivity --ez demo true --ei tab 0 --es sheet add
```

真机截图脚本见本地 `screenshot-plan.md`（按 `shots.txt` 逐张执行）。

### 已知限制与 Roadmap

- **贪心不保证绝对最少笔数**：保证 ≤ n − 1、确定、可解释；5 人以上组合可能比理论最优多 1 笔（单测反例：4 笔 vs 最优 3 笔）。示例账本「川西自驾」当前只有 1 位应收方、4 位应付方，4 笔就是下界，恰为最优。
- **不记还款流水、单机本地**：「标记已结清」是快照，实际转账在线下完成，不追踪部分还款；没有账号与云同步，换机用 JSON 备份恢复，数据合并需手动。
- **仅人民币、xlsx 只导出**：不支持多币种与汇率；导入请用 JSON 备份，xlsx 用于查看与打印。删除已结清支出时历史快照保留原记录、不重算；无收据附件、无预算提醒、无通知。
- Roadmap：小规模精确最优结算、还款流水与部分结清、按成员视角的「我的账单」、账单截图导入。

### 开发日志

需求澄清、关键决策（Hamilton 余数口径、s1 自洽修正、贪心的取舍）、真机验证与复盘见 [`docs/开发日志.md`](docs/开发日志.md)。

---

## 版本记录

| 版本 | 内容 |
| --- | --- |
| 1.0 | 首发：账本与成员管理、记一笔（均摊/按份数/自定义）、明细筛选、贪心结算与历史账期、复制/分享结清文案、xlsx 导出、JSON 备份恢复、大字模式、2 个示例账本、42 个 JVM 单测、5 张真机截图 |

## 常见问题

**为什么示例里 4 笔就能结清，不直接说「最少」？** 示例这 4 笔确实是最优（只有 1 位应收方、4 位应付方，4 笔即下界）；但算法本身是贪心近似，5 人以上存在「贪心 4 笔、最优 3 笔」的反例，所以文档如实说明非全局最优的边界。

**金额会不会差 1 分钱？** 不会。分摊与余额全程用整数分；均摊余数按参与者顺序补，按份数用最大余数法，补差规则确定，结果总和恒等于总额、余额之和恒为 0。

**结清后发现记错了怎么办？** 两种方式：① 直接编辑或删除那笔支出——编辑保留 `createdAt`，已结清归属不变；② 点「撤销上次结清」退回上一期，改完再重新「标记已结清」。撤销不会丢结算之后新增的支出。

**多人怎么一起用？** 一台设备记账、一个人维护即可；结清方案用「复制结算文案」或「分享」发到群里，大家按方案线下转账；没有账号，不要求每个人都装 App。

**会联网或上传数据吗？数据存在哪？** 不会。APK 不申请任何权限（没有 INTERNET），没有网络代码，没有第三方 SDK；数据只写在本机 App 私有目录 `files/splitbill.json`。卸载会清空本地数据，请先在「设置 → 导出备份（JSON）」保存；换机后「恢复备份」并确认替换。

## 许可证

[MIT](LICENSE)
