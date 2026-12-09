# 更新记录

只记「看得见的变化」和「踩过的坑为什么这么改」。代码里的注释负责细节。

---

## 进行中（未发版）

### 换到 .NET 8

17 个工程从 `net48`（.NET Framework 4.8）全部迁到 `net8.0-windows`。
界面、模块、行为都没变，变的是底座。

**为什么要换**：4.8 是 2019 年的运行时，跟着 Windows 更新走、不会再有新东西；
而且它是「框架依赖」的另一种形态——用户机器上装的是哪一版就不归我们管。
换到 .NET 8 之后能拿到新语法、更快的启动、以及我们真正能控制的目标框架。

**代价（必须说清楚）**：.NET Framework 是 Windows 自带的，.NET 8 不是。
所以要么让用户装运行时，要么把 163 MB 的自包含运行时塞进安装包。
选了前者——安装包只从 653 KB 涨到 **0.68 MB**，但**首次使用要先装一次
.NET 8 桌面运行时**。

为此加了三道保险：

| 保险 | 做法 |
| --- | --- |
| `RollForward=Major` | 装了 9 / 10 的机器直接能跑，不必为了一个启动器去装旧版 |
| 安装器先查运行时 | 没装就**不装**，直接把主按钮变成「去下载 .NET 运行时」（避免用户点成 SDK） |
| 打包带上 `.json` | `PCV.runtimeconfig.json` 少一个字节都启动不了 |

**路上踩的坑**（都是「编得过、装得上、跑不起来」那种）：

1. **打包白名单漏 `.json`** —— `build_installer.py` 只挑 `.exe/.dll/.config`，
   这是 net48 时代的正确做法，换到 .NET 8 后装出来的程序直接报
   `Failed to run as a self-contained app`。安装包看起来正常，双击没反应。
2. **共享输出目录 + 并行构建** —— `AppendTargetFrameworkToOutputPath=false` 让
   17 个项目共用一个 `bin/Release`，并行时 A 在写 `Pcv.Modular.Abstractions.dll`、
   B 同时在读它当引用，随机报 `being used by another process`。
   全部构建调用改成 `-m:1`。
3. **`SuppressIldasmAttribute` 在 .NET 8 上已经失效** —— 编译器会给 32 个
   `SYSLIB0025`。属性保留（留给还在跑 net48 的场景），但注释里写明
   **它不是反编译保护**，别自欺欺人。
4. **`build_installer.py` 的路径还是旧的** —— `installer/PCV.Setup` 早搬到了
   `modular/installer/`，照着旧路径跑直接 `FileNotFoundError`；顺带发现
   包名和 PACKAGES 列表硬编码 `1.0.0`，升到 3.x 后全部「跳过（包不存在）」，
   装出来一个本地框架都没有。改成从 `Installer.cs` 读版本。

顺带把 `Pcv.Api` 的 `HttpWebRequest` 也换成 `HttpsV4` —— 和上次那个 IPv6 黑洞
同一个病根，之前只是市场走了缓存没暴露。

**闸门**：新增「工程目标框架必须是 net8.0-windows」和「打包白名单必须含 .json」，
`--inject-fault` 到 13 类。其中打包那条是手工注入验证的——`build_installer.py`
在 `modular` 之外，自动注入器跨目录做不到，注释里写明了别假装覆盖。


_暂无。_

---

## 3.3.0 — 2026-12-09

_暂无。_

---

## 3.3.0 — 2026-12-09

_暂无。_

---

## 3.3.0 — 2026-12-09

_暂无。_

---

## 3.2.1 — 2026-11-23

### 修复：IPv6 不通的网络上维护模式永远解不开

上一版把凭证校验改成联网之后，冒出一个会让**部分网络下维护模式彻底打不开**的故障。

症状：点「解锁」后等半天，报「连不上服务器：操作超时」，看着像服务端挂了。
实测才发现是客户端这一侧的问题：

| 检查 | 结果 |
| --- | --- |
| DNS 解析 | 返回 2 个 IPv4 + 2 个 IPv6 |
| `HttpWebRequest` 默认 | **8 秒超时失败**（它先挑了 IPv6）|
| 同一个 URL 强制 IPv4 拨号 | **2.5 秒 200 OK** |
| 同一时刻 curl | 正常 |

这台机器到 Cloudflare 边缘的 IPv6 路由是黑洞。浏览器和 curl 没事，因为它们有
Happy Eyeballs 回退；`HttpWebRequest` 没有，它按 DNS 顺序死磕第一个地址。

修法：新增 `HttpsV4`（在契约层，纯 BCL），自己拨号——

- Socket 只建 `InterNetwork`，从根上不走 IPv6；
- TLS 的 SNI 与证书校验仍用**域名**（`AuthenticateAsClient(uri.Host)`），
  **不放松任何校验**，没有关掉证书回调；
- 多个 IPv4 地址**并发抢连**，谁先回来用谁（串行试会累加等待，实测一次拖到 16 秒）；
- 记住上次连通的地址，下次优先；
- 手写 HTTP/1.1 解析，支持 chunked 与 gzip。

凭证模块从 `HttpWebRequest` 换成它，重试 2 次 → 3 次（这个网络偶发首包丢失）。

闸门新增：凭证模块不许出现 `(HttpWebRequest)WebRequest.Create`；`HttpsV4` 必须
把 Socket 钉在 IPv4、必须用域名做 SNI、不许出现证书回调。`--inject-fault` 到 12 类。

实测：同一个凭证，修复前每次超时，修复后点解锁约 20 秒内变成「维护模式已开启」。


_暂无。_

---

## 3.2.0 — 2026-11-09

### 客户端不再持有任何密钥（凭证改为服务端校验）

用户原话：「你把管理员密码直接贴在 PCV 客户端里，这不就相当于掩耳盗铃吗？」
说得对，而且实际情况比这句话还糟。

**以前的链路（四处都错）**：

1. `pcv-api/catalog.json` 里有 `accessKey: "pcv-admin-2026"`，明文躺在**公开仓库**里；
2. 它被 `build_pcv_api.py` 写进 `interfaces.json`，**内嵌进 exe**；
3. 客户端拿它去 `/pcv-api/admin-key` 换维护凭证 —— 谁 clone 一下就能换到；
4. 换到之后还是**本地比对**（`input == info.Key`），程序自己知道答案，
   「输入凭证」纯属表演。

更糟的是线上 `PCV_ADMIN_SECRET` 从来没配过，跑的是代码里的默认值
`pcv-local-admin-secret`。我离线复刻 Worker 的 HMAC 算出凭证，和线上**完全一致**
——等于不需要任何密钥也能算出任意时刻的码。

**现在的形状**：

- 删掉 `/pcv-api/admin-key`（那条「用共享密钥换凭证」的路），实测线上返回 404；
- 新增 `POST /pcv-api/verify`：客户端把用户输入的 6 位数发过去，服务端判对错。
  **客户端一行秘密都不留**；
- 客户端侧删掉 `accessKey` 概念：`IApiGateway.AccessKey`、`SetAccessKey`、
  `X-PCV-Api-Key` 头、API 页那块「② 接入密钥」UI，全部移除；
- `catalog.json` 不再有 `accessKey`，`build_pcv_api.py` 也不再生成它，
  发现旧格式会直接报红；
- 线上 `PCV_ADMIN_SECRET` 换成了 32 字节随机值（production + preview 两套环境都设）；
- 老版本留在用户机器上的 `PCLData/frameworks/pcv.api/interfaces.json` 缓存里
  带 `accessKey`，加载时发现就删掉重拉 —— 光忽略不够，文件还躺在那里谁都能看。

**代价（有意的）**：解锁维护模式必须联网。断网解不开。

`/pcv-api/verify` 加了失败限流（同 IP 连错 8 次锁 10 分钟）：
6 位数字只有 100 万种，不限流是能被枚举的。允许「上一格」的码也算对，
照顾跨格子抄写的情况。

`check_security.py` 加第 11 条闸门：客户端源码里出现
`pcv-admin-2026` / `X-PCV-Api-Key` / `pcv-local-admin-secret` 直接报红。

**验证**：线上旧接口 404；旧 secret 算出的码被拒；新 secret 算出的码通过；
未登录调管理员接口仍 401（后台那条路没被弄坏）。

---

### 入口收拢成 API 页 + 解锁手势收紧

原来「服务设置」是单独一页，市场、更新、接口、外观四张卡竖着堆，一屏看不到底；
进它还得先知道「版本号连点」这件事。这轮把它改成 **API 页**：

- 四段切换：状态 / 市场 / 接口 / 更新，一次只看一段，页面不再拉成长条。
- 页名从「服务设置」改成「API」——它管的本来就是接口、市场、更新这几件事，
  叫「服务设置」反而像个不该存在的地方。
- 解锁手势从「1.5 秒连点 5 下」收紧到 **「1 秒内连点 7 下」**。次数抬高、窗口收紧，
  手滑撞不进去。

顺手堵了一个口子：`IHostControl.Navigate` 的白名单里原来有 `admin`，
意味着**任何第三方模块都能把用户直接推到维护页**，绕开「藏起来」这件事。
现在维护页不在白名单里了 —— 它只能靠连点进。

`check_security.py` 把这三条钉成闸门（连点次数 ≥7、时间窗 ≤1 秒、
模块导航白名单里不许有维护页），`--inject-fault` 加到 10 类。

---

_暂无。_

---

## 3.1.1 — 2026-11-09

_暂无。_

---

## 3.1.0 — 2026-11-09

### 界面按 TRM UI 重写

**口径**：[Turing-Mirror/TRM-UI](https://github.com/Turing-Mirror/TRM-UI)（MIT）是
React + Tauri 的 Web 设计系统，PCV 是 WPF，所以搬的是**设计令牌与外壳布局**，
不是把 React 组件塞进来。

- `src/Pcv.Shell/Styles/TrmTheme.xaml` / `TrmTheme.Dark.xaml`：把上游 `tokens.css`
  的颜色、七档字号、两档圆角、字体栈、8px 外壳间隙翻成 WPF 资源，两份字典
  63 个 key 一一对应。界面统一用 `DynamicResource`，换主题不用重开窗口。
- 外壳改成 TRM Nexus：白色标题栏与侧栏，内容区向内收 8px、带 14px 圆角的米白
  工作区，两块靠底色分区、不画分隔线。七个窗口（主 / 构建 / 框架 / 进程 / 脚本 /
  自检 / 服务）全部换成令牌配色，原来两个黑底终端窗口也一并收进来。
- 标题栏的小按钮可切浅色 / 深色；`--dark` 供截图，`--switch-dark` 供自动化验证
  「窗口已经加载完再换主题」——正是靠它抓到导航选中态仍留在旧主题色的 bug
  （一次性赋 Brush 不会跟着变，改成 `SetResourceReference` 才对）。
- `tools/check_trm_theme.py` 把「颜色只从变量取」变成闸门：闸裸色值、闸
  `StaticResource`、闸不存在的令牌、闸两份字典 key 不对齐；`--inject-fault`
  注入 5 类故障确认它自己会报红。`repo-check.yml` 加了这两步。

**已知边界**：各模块自带的 `IFrameworkSurface` 里还有写死的深色字，尚未全部
纳入令牌。框架窗口用 `TrmModulePane` 浅色画布承载，两套主题下都可读，但模块
界面本身不随主题变。要它们全跟着变，得改各模块自己的 Surface。

### 服务设置、在线接口与自动更新（补完上一轮）

上一轮被中断，XAML 画好了但 `MainWindow.xaml.cs` 的 13 个事件处理没写，
编译报 13 个 `CS1061`。这轮补齐并跑通。

- 服务设置：可开关本机市场、查服务状态、强制刷新清单、清缓存，以及逐个
  停用 / 测试 API 接口。凭据由服务器按时间片签发，轮换或断网会自动退出维护模式；
  市场关闭是本地设置，这台机器一次线上请求都不发。
- `pcv.api` 模块：接口清单只有一份真相源 `pcv-api/catalog.json`，由
  `tools/build_pcv_api.py` 生成线上 `interfaces.json`（并内嵌进程序集断网兜底）。
  已有的接口（如博客原有的激活码验证）登记进清单即可用，新在线功能通过 API 接入。
- 轮换凭据模块 `pcv.adminkey`：站点与接入密钥都向 `IApiGateway` 要，不另存一份常量；
  每 30 秒走一次计时器，到点才真发请求，不会十分钟里一直打扰服务器。
- 自动更新：同时问博客 `version.json` 与 GitHub `releases/latest`，取更新的那个，
  只在桌面顶上挂一条提示并给下载链接，不静默下载；两个通道各自独立。
- 博客服务端新增 `/pcv-api/status.json`、`version.json`、`interfaces.json`
  与 `/pcv-api/admin-key`、`/pcv-api/echo`；`_routes.json` / `_worker.js` 放行静态直出。

### 维护入口不外露 + 网页服务设置

- 侧栏不再出现维护入口，改成标题栏版本号连点 5 次才进得去；页面标题改「服务设置」，
  界面文案统一用「凭证 / 维护模式」。普通用户在界面、公开文档、宣传片里都看不到它。
- 浅色 / 深色切换移到标题栏的小按钮，不再藏在服务设置里 —— 这是所有人都能用的功能。
- 凭证**每 10 分钟轮换一次**；网页管理台与桌面端共用同一个 `pcvCredential()` 实现，
  线上实测两边在同一时间片给出的 6 位数字完全一致。
- 博客服务端新增网页管理台 `/_admin/pcv` 与 4 条 `/api/pcv-admin/*` API
  （状态 / 凭证 / 市场开关 / 接口启停），只认博客管理员会话；开关写进 KV 的
  一个键，桌面端读的 `status.json` / `interfaces.json` 当场叠加，不用重新发版。
- 修「用户管理页一直转圈」：接口本身返回 200，但本机到 CF 边缘约一半请求
  **完全无响应**，而浏览器 `fetch` 没有默认超时。后台 `admin.js` 的 `api()`
  加 8 秒超时 + GET 自动重试 2 次；POST 默认不重试（超时不代表没执行，
  盲重发会重复提交）。`verify-pcv-admin.cjs` 带反向注入闸住这两件事。

### 新 UI 宣传片

- 按 TRM 新壳重截 5 张镜头（桌面 / 框架 / 安装 / 市场 / 深色），7 帧 32 秒静音版
  与约 57 秒有声版；封面加了一张新 UI 真截图。
- 三支脚本共用 `tools/promo_style.py`：色值从 `TrmTheme.xaml` 解析、版本号从
  `Installer.cs` 读、帧名单由 `make_promo.frame_names()` 统一生成，不再各抄一份。
- `make_bili.py` 改出 `PCV-B站静音版.mp4`，不再和 `make_narrated.py` 抢同一个文件名。
- 字幕、旁白、投稿信息全部重写，不出现维护相关字样。

### 社区市场：GitHub 当存储 + 创作者工具

市场从「只有博客那份」变成两个来源，默认官方，切到 GitHub 才发请求。

- **模块不再需要 PCV 存**：创作者把模块发在自己的 GitHub 仓库里，约定三条 ——
  仓库打 topic `pcv-module`、根目录有 `pcv-module.json`、包里是 `.pclpkg`。
  市场按模块名搜 topic、逐个读清单；读不到 / 字段不全 / 号对不上的一律跳过。
  这样「存储问题」就不存在了：每个人的仓库就是他的存储。
- **模块数字**：每个模块有个 `PCV-XXXX-XXXX-XXXX`，从
  `sha256(id + 版本 + 包的 sha256)` 算出来，不是谁分配的。同样的字节在任何机器
  上都是同一个号，改一个字节就变。用 Crockford Base32（去掉 I L O U），
  手抄不会把 `1` 认成 `I`。凭这个号能核对「拿到的是不是创作者发的那一份」。
  两端各一份实现（C# / Python），金标准向量把两边钉死。
- **创作者工具**（市场页右上角，随安装包分发，`CreatorWindow`）：
  选包或选目录 → 算出模块数字 → 填仓库和令牌 → 一键上传。
  上传只做三件事：传包、写 `pcv-module.json`、打 topic。令牌只在本机用一次，
  不写文件、不进日志。
- 发布前走**和安装时同一套校验**（`PackageInstaller.Inspect`），不另写规则 ——
  能通过发布检查的包，别人一定装得上。只加了一个开关：
  发布检查不要求前置框架装在作者本机。
- 下载双路兜底：`raw.githubusercontent.com` 在部分网络下会「握手过了但正文零字节」，
  所以社区模块的清单与包都走 raw → `api.github.com` 两条路，任一条通就算成功。
  这是实测出来的，不是预防性设计。

**验证**：真发了一个模块到 `150311-ma/pcv-community-demo`，PCV 从 GitHub 搜到了它，
下载后 sha256 与模块数字都对得上（`PCV-2WRM-CMN2-24WT`）。

### 安全系统与减逆向成本

**先把话说清楚**：这不是「反编译保护」，也没有这种东西。.NET 程序集能被
反编译是语言本身的属性，谁来说都一样。这里做的是把「顺手就能改」的门槛抬高，
让随手抓一份 IL 出来改改、或者往进程里塞点东西的做法失效。

- `src/Pcv.Shell/SecurityGuard.cs`：启动时先记一份「干净时进程里有哪些模块」，
  之后查四件事 —— 有没有调试器挂着（`Debugger.IsAttached` / 远程调试 /
  PEB 的 `NtGlobalFlag`）、进程里有没有冒出不属于 Windows 也不属于 PCV 目录的
  模块、运行环境里有没有被塞 CLR profiler 或启动钩子（`CORECLR_PROFILER`、
  `DOTNET_STARTUP_HOOKS` 这类变量能在不改任何文件的前提下改变整个进程走向）、
  以及自己的文件指纹对不对。10 秒复查一次。
- 检出后只有一个出口：弹 `SecurityAlertWindow` 说清楚检出了什么，用户点
  「确定」就 `Process.Kill()` 强制结束进程。窗口没有「忽略」按钮，
  `WindowStyle=None` 没有关闭叉 —— 不给「关掉就当没事」留路。
- `src/Pcv.Shell/IntegrityManifest.cs` + `tools/build_integrity.py`：发布时给
  主程序与随包模块算 sha256，出 `integrity.json` 一起分发；启动时逐个对。
  **清单必须对着最终装出去的 stage 目录算**，对着 `bin/Release` 算会让用户
  第一次启动就看到「文件被改过」；壳这边也会跳过「比清单还新」的文件，
  否则本地重新编译一次就自己拦自己。这两条都是踩了才知道。
- 减逆向成本两层：`Directory.Build.props` 给所有程序集加
  `SuppressIldasmAttribute`（`ildasm.exe` 见到它直接拒绝出 IL，实测报
  「受保护的模块——无法进行反汇编」）；Release 全部 `DebugType=none`，
  不再发 `.pdb` —— 符号文件里写着原始行号、局部变量名和源文件路径，
  留着等于把工程地图一起发出去。
- `tools/check_security.py` 把上面这些变成闸门，`--inject-fault` 注入 7 类故障。
  反向验证抓到过它自己的三个漏洞：注释里提到属性名被当成证据、`DebugType`
  只查了「有没有」没查「是不是 none」、以及故障注入本身没真改坏文件。
  修掉之后 7/7 全中。

**已知边界**：值钱的东西根本不在客户端 —— 凭证怎么算、密钥是什么都在服务端，
本地被看穿也拿不到什么。这个系统挡的是「顺手改一下」，不是专业逆向。

### 流程

- 纯流程与界面改动，按约定**不升版本号、不重打安装包**，记在这一段。
- `market/index.json` 的 `updated` 因跨日重算过一次；条目 / size / sha256 都没变。

---

## 3.0.0 — 2026-11-07

### 新增：市场（博客当服务端）

**口径**：市场要精简，就是几个静态文件，不做账号、数据库、上传接口。
服务端是博客的 Cloudflare Pages，客户端在 PCV 里。

- 博客侧 `/market/` 放 `index.json` + 6 个 `.pclpkg`。
  `_routes.json` 把 `/market/*` 排除给静态层直出，`_worker.js` 入口再加一条直出分支
  兜底 —— 否则 Worker 会把 `.json` 当文章索引改写，访问密码门禁也会拦住不带
  cookie 的桌面程序。
- PCV 侧新增「市场」页：拉清单 → 点安装 → 下载 → 比 `size` / `sha256`
  → 交给 `PackageInstaller` 完整体检 → 装上并刷新桌面。
  清单里的 `file` 只认纯文件名，拼不出任意 URL。
- 清单真相源是 `market/catalog.json`，`size` / `sha256` / `version` 由
  `tools/build_market.py` 现场从 `dist/` 算出来 —— 手抄一次就会在下一次重新打包后
  变成「校验和不匹配，装不了」。`index.json` 同时内嵌进壳程序做断网兜底，
  断网时退「本地缓存 → 内置清单」，能看条目但安装提示联网。
- 实测本机到 Cloudflare 那段会偶发返回**截断正文**（HTTP 200、Content-Length 对，
  只收到几百字节）。清单和包都按「必须能完整解析 / 校验通过」判定并重试 3 次，
  不靠状态码自欺。

### 新增：三个官方包上架

`pcv.official.guide`（入门指南）、`pcv.official.notes`（随手记）、
`pcv.official.dock`（快捷面板），每个都是几 KB，不随安装包分发，只走市场。
顺带把 `pcv.stat` / `pcv.cleaner` / `pcv.diagnostics` 也列进市场，一共 6 条。

### 新增：框架能用的宿主能力（`IHostControl`）

框架以前只能被宿主调用，现在能通过 `context.Services.TryGet(out IHostControl)`
请求宿主切页、打开模块、刷新列表、装包 / 卸包、读模块清单、状态栏提示、
写剪贴板、开外链、订阅变化。实现在 `Pcv.Shell/HostControl.cs`，在模块 `OnLoad`
之前注册、窗口建好后再 `Attach`。

**边界**：框架拿到的是接口和纯数据 DTO，不是 WPF 窗口对象 ——
改不了标题、遍历不了视觉树、碰不到宿主私有字段；装包仍走完整校验，
基础模块卸载会被拒。`pcv.official.dock` 就是这份能力的可执行说明。

### 界面与启动

- 软件页改成**安卓桌面式圆角图标网格**，图标色由清单的 `accent` 决定，
  没写就按 id 哈希生成（同一模块每次颜色一样）；`order` 控排序。
  保留「图标 / 列表」切换，列表视图用来卸载。
- 初次启动自动停在**新手引导页**，讲清 PCV 是什么、软件与框架谁管谁、怎么装、
  装不上怎么办；点「开始使用」记进 `ISettingsService`，之后默认回桌面页。
- **启动即显示主窗口**（以前是 Show 完立刻 Hide 缩进托盘，用户以为软件没开）。
  想后台常驻加 `--tray`。
- 侧栏加「新手引导」随时重看；自检按钮与导航项不变。

### 校验器继续加厚（并修了一个自己的假阳性）

- `tools/check_repo.py` 新增第 11 项：市场清单与 `dist/` 逐字段比对（复用
  `build_market.build()`，不另写一套解析）。
- `tools/build_market.py --inject-fault` 注入 3 类故障（哈希、大小、外部 URL），
  3/3 被抓到；`check_repo.py --inject-fault` 也加了市场清单场景。
- **反向验证自己抓出一个真盲点**：文档引用检查的路径正则只认 ASCII，
  而注入的恰好是一个**中文文件名的假脚本**（放在 tools 目录下）—— 这个场景
  一直显示「通过」，其实从没验证到报红能力。正则改成 `\w`，
  判据从「检查项名字」收紧到「具体缺失路径」，并补一条英文路径场景；
  现在 6/6 真实通过。
- 反向验证的临时副本原本忽略 `dist/*.pclpkg`，会让市场检查因为「包不在」
  永远报红（假阳性），已改为带上。

### 协作流程收紧：每次更新都必须有 Issue 和 PR

**为什么**：2.10.0 是一次全量 squash、标题又很长，GitHub 文件列表右侧那一列
被同一句被截断的 commit 标题刷屏；而「以后走 PR」只写在了文档里，没有机器拦。

**改法**：

- 新增 `.github/workflows/pr-guard.yml`，并把 `pr-guard` 设为 `main` 的必需状态检查。
  查四件事：正文关联了 Issue、编号是本仓库真实存在的 Issue（不是 PR）、
  标题有类型前缀、标题 ≤ 60 字。**没有豁免标签**——本项目要求「每次都必须」。
- `CONTRIBUTING.md` 与 PR 模板改成「先 Issue → 再 PR → 检查绿 → squash 合并」。
- 发布脚本改为**增量提交**：只提交真正变化的文件，文件列表右侧不再整列刷新；
  并自动建 Issue、补 `Closes #N`、等检查通过、再合并。

### 新增：仓库体检与 CI 检查

`tools/check_repo.py`（纯标准库，Linux 也能跑）查 10 项：写死版本号的位置是否等于
`Installer.Version`、各 `module.json` 版本、`PACKAGES` 与 `dist/` 产物名、README 模块表、
文档引用的仓库内文件是否真实存在、清单字段（区分程序集型 / 进程型）、
模块表与 `PACKAGES` 是否对得上、源码里有没有绝对路径或硬编码令牌、两个闸门在不在。

`--inject-fault` 会在临时副本上注入 4 类故障（版本改错、引用不存在的脚本、id 不合法、
塞绝对路径），确认体检器真的会红。`.github/workflows/repo-check.yml` 在每个 PR 上
把两件事都跑一遍；和 `pr-guard`（管 Issue / 标题）分工，两个都是必需检查。

### 新增：软件内一键自检

左侧栏底部「运行一次自检」打开 `SelfCheckWindow`：模块图、清单、入口文件、依赖关系、
目录与 id、排队中的更新、最近日志报错、目录可写、契约 dll，共 9 项，
分「通过 / 注意 / 失败」，可一键复制成能直接贴进 Issue 的报告。
命令行 `PCV.exe --selfcheck`（配 `--render` 可离屏出图）开的是同一个窗口。

用的是**启动时那次加载的快照**，不为了刷新把模块重新跑一遍——那才是真副作用。
和 CLI 的 `--inject-fault` 分工：那边验证加载器，这边排查用户当前这套安装。

### 修掉一批「看起来正式但已过期」的东西

- README 的安装包名、随包模块表还停在 2.0.0，表里还漏了 `pcv.rel.demo` 一行。
- README / CONTRIBUTING / PR 模板原来都写着 `tools/` 下的桌面部署脚本，**仓库里根本没有这个文件**
  （它只在开发机上）→ 改成仓库内真实可跑的 `tools/check_repo.py`。
- 开发机上的 `deploy_desktop.py` 硬编码了 1.0.0 的三个包，版本一升就全部「包不存在，跳过」，
  桌面那份悄悄少三个模块还没人发现 → 改成从 `build_installer.py` 的 `PACKAGES` 现场读，
  不再抄第二份名单。
- `build_installer.py` 文档字符串还写着 `PCV-Setup-1.0.0.exe`。
- `MainWindow` 顶部注释还写着「两页、没有设置页」（实际四页）；CLI help 首行还叫「PCL 模块加载器」。
- 细滚动条样式从 `MainWindow.xaml` 挪到 `App.xaml`，主窗口和自检窗口共用一份。

---

## 2.10.0 — 2026-11-06

### 修复：程序开着时装不上框架

**现象**：PCV 正在跑的时候覆盖安装框架（或升级），报「对路径 ... 的访问被拒绝」。
根因是程序集已被加载，dll 被进程锁住，`Directory.Move` 挪不动旧目录。

**改法**：不再硬碰，改成**排队安装**——新版本解压到 `modules/.pending/<id>`，
返回「已排队，下次启动时生效」；下次启动时在加载器扫目录之前换上去（那时还没有 dll 被加载）。

顺带修掉一个会误导人的提示：排队时不再谎报「旧版本已备份到 xxx」（那次备份并没有成功）。

### 文档

- README 重写：从"工作日志"变回"给人看的说明"，历史挪进 CHANGELOG。
- ARCHITECTURE 重写：之前还写着"本体 vs 骨架"两条线、`PCL.UI.*` 仓库——那些早就不存在了。
- **每个目录都有 README 了**：`src/` / `tools/` / `samples/` / `installer/` / `docs/` / `assets/` / `dist/`。
- `docs/` 重新归档：截图进 `screenshots/`、宣传物料进 `promo/`，删掉 9 张过期截图。

### 协作流程

- 新增 issue 模板（问题反馈 / 功能建议 / 包相关）与 PR 检查单。
- 新增 `CONTRIBUTING.md`：三条硬规矩、代码约定、升版本号的四处清单。
- **以后所有改动走 PR**，`main` 分支开了保护。

---

## 2.0.0 — 2026-11-06

### 界面

- 重做整套视觉：左侧图标导航（软件 / 安装 / 框架 / 版权）、白卡片 + 1px 描边、圆角统一、
  细滚动条、状态按运行情况染色（运行中绿 / 未运行灰 / 失败红）。
- **修掉最大化时右上角按钮被顶出屏幕**：`WindowChrome` 在最大化时窗口会比屏幕大出"缩放边框"那一圈，
  内容跟着外扩。改为在 `OnStateChanged` 里按 `SystemParameters.WindowResizeBorderThickness` 收回，正常状态归零。
- 补了最大化按钮；关闭按钮悬停变红。

### 装东西

- **粘贴 AI 输出 → 构建 → 自动安装**：粘贴窗口分「构建并安装」和「直接运行」两个按钮。
  前者落成临时脚本、在隔离目录里跑、产物自动装，和拖文件完全同一条链路。
- 自动剥掉 markdown 代码围栏（```` ```python ````），AI 的输出不用手动删那三行。
- 新增「从剪贴板粘贴」。

### 分类

- `category` 从"只能 framework / software"放开为**任意字符串**（≤24 字）。
  界面按类别分组显示，例如「游戏 / Minecraft 启动框架」。

### 代码

- 全部模块重写为 C#，**代码库里不再有上游 PCL 的源码**：
  - `PCL.Core`（VB）→ `Pcv.Core`
  - `PCL.Theme`（VB）→ `Pcv.Theme`
  - `PCL.Launch.Microsoft`（VB）→ `Pcv.Launch.Microsoft`
- 程序集与命名空间统一去 `PCL.` 前缀：`Pcv.Modular.*` / `Pcv.Shell`。
- 许可正式定为 **MIT**；上游许可改名 `LICENCE-PCL` 作为来源记录（GitHub 才认得出这是 MIT 项目）。

### 发布物料

- 宣传片按新界面重录；加旁白（edge-tts）与原创配乐（numpy 合成），响度归一 -16 LUFS。
- B 站投稿包：1080p30 / H.264 High / AAC 静音轨补齐 / 1146×717 封面 / 投稿信息。

---

## 1.0.0 — 2026-11-05

第一版能用的壳。

- 加载器 + 契约 + `.pclpkg` 包格式：模块按 `module.json` 描述，加载器按依赖排序装配。
- 两种框架形态：`.NET` 程序集（进程内）与**任意语言进程**（python / node / exe，自带窗口）。
- 单文件安装程序：自解压、桌面/开始菜单快捷方式、HKCU 卸载项，不需要管理员权限。
- 拖 `.py` 构建脚本进来 → 隔离目录里跑 → 产物自动装。
- 修掉子进程输出乱码：根因是读的一方硬按 UTF-8 解（Java 在中文 Windows 上吐 GBK），
  改为 UTF-8 严格优先、失败退系统编码。
- Java 按版本自动挑（扫 `JAVA_HOME` / `PATH` / 各厂商安装目录）。
- 框架分类规矩：软件必须依赖至少一个框架、必须有界面；基础框架不许卸载。

---

## 更早的取舍（写在代码注释里，这里只留结论）

- **不需要"把文件搬进新工程"**：模块在 `modules/<id>/` 目录里就地加载，靠 `module.json` 自描述，
  所以装卸就是增删目录，不需要注册表、不需要重编译宿主。
- **契约程序集不引用 WPF**：`IFrameworkSurface.CreateView` 返回 `object`，
  非 UI 的框架不必为此拖一个 WPF 依赖进来。
- **进程型框架的协议是"一行一条 JSON"**：任何语言都能实现，不用绑定我们的 SDK。
- **内存分配不共享**：进程型框架的隔离边界是"不能碰宿主对象"，不是"碰不到你的硬盘"，
  这一点在 README 和 OPEN-SOURCE 里都写明了，不做营销式夸大。
