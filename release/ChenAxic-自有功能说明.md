# ChenAxic 2.6.7-雾寒第三次修改

版本：versionCode 80 / versionName `2.6.7-雾寒第三次修改`（必须 root 版）
签名与原包一致（SHA-256 `fc6f9ca5…37b2`），可直接覆盖安装。

## Root 模式（已恢复）

上一版试过免 root，这一版按要求**全部回退**，root 门禁、`su` 调用、引导页文案都恢复原样：

| 项目 | 现状 |
|---|---|
| `su -c 命令` | 恢复，`x31` `h3` `co` `iu0` `yn` `x8` 共 8 处 |
| shell 执行器的 su 候选路径 | 恢复 5 条：`/sbin/su` `/system/bin/su` `/system/xbin/su` `/su/bin/su` `/debug_ramdisk/su` |
| root 检测 | 恢复 `su -c id`、`adb shell su -c id` |
| 引导页 Root 项 | 恢复真实检测，不再强制通过 |
| Root 强制对话框 | 恢复，未授权时仍然拦在引导页 |
| 文案 | 恢复「Root 权限 · 系统底层访问」 |

`USB 直刷` 页面保留：它本来就不依赖 root，属于额外多一个工具，不影响「必须 root」的行为。
不需要的话说一声，我把它从清单里摘掉。

所有依赖 root 的功能都按原逻辑工作：停用 / 卸载系统应用、写分区、刷 KernelSU、改系统属性等。

## 页面结构

首页卡片「雾寒版自有功能」→ 一页清单，顶栏同名，**每项一张独立卡片**：

| 条目 | 右侧 | 行为 |
|---|---|---|
| bat转sh | › | 选线刷包 → 转换 → 逐个**保存 .sh** 或**写回原包另存**（都先选位置） |
| USB 直刷 | › | OTG 连目标机，直接把镜像写进去；支持单文件和整个 images 文件夹批量，**不需要 root** |
| 联想 XML 解密 | › | 选刷机包 image 目录，把加密的 `.x` 就地解成 `.xml`，之后 QDL 页能扫到分区表 |
| 分区脚本清理 | › | 选包 → 勾掉不想刷的分区（可搜索）→ 生成**直接写回原包所在文件夹**，文件名带「（已修改分区）」 |
| 输入功能 | 开关 | 关掉后悬浮条上的「输入」按钮**直接消失**（不是弹提示） |
| 关于 | › | 版本与修改说明 |

## 一、bat转sh

### 保存：先选位置，文件名带前缀

每个转换结果卡片下面有 **保存 .sh**；底部有 **写入原包并另存为…**。两者都会先弹出系统保存框，
让你确认目录和文件名，**默认目录是原包所在文件夹**（从「下载」里选的包会落到 `内部存储/Download`）。

| 动作 | 默认文件名 |
|---|---|
| 保存 .sh | `（bat转换）flash_all.sh` |
| 写入原包并另存为 | `（bat转换）原名.zip` |

写入原包是把转好的 `.sh` 作为**新条目追加**进包里，原包**不做任何修改**；
包内镜像条目按字节直拷，不解压不重压，5 GB 的包耗时约等于一次文件读写。
包内已有同名 `.sh` 时不会覆盖，列表里会标出来。

另外保留一个 **全部 .sh 存到 下载/BAT2SH** 的批量入口，文件名同样带「（bat转换）」前缀。

### 生成结果不含复合语句

之前一条 `fastboot flash x x.img || @echo 出错 & exit /B 1` 会变成
`flash_one ... || @echo 出错` 这种带 `||` 的复合行，结尾还会漏出一个**无条件执行的 `exit 1`**，
脚本刷完第一个分区就退出了。现在：

- `||` 失败分支整段丢弃（失败由 `flash_one` 记录、`finish_check` 统一收口）；
- 同一失败分支里的 `exit /B 1` 一并丢弃，只在末尾保留一个 `exit 0`；
- 不再把连续同构分区合并成 `for p in ...; do` 循环——**一个分区一行**，清理工具才能逐条列、逐条删；
- A/B 双槽仍是 `flash_pair boot boot.img` 一条命令（刷 boot_a + boot_b），
  清理时删这一行等于两个槽都不刷；
- `findstr /r /c:"..."` 以前会被当路径展开成 `"$PKG_DIR/r"`，现在按开关原样保留；
  `getvar product` 的机型校验改写成 `case` 块，仍然是简单语句、不带 `||`。

实际产出长这样：

```sh
_product=$(fbq getvar product 2>&1)
case "$_product" in
    *taro*) ;;
    *) die "设备与刷机包不匹配：$_product" ;;
esac
flash_one "crclist" "$PKG_DIR/crclist.txt"
flash_pair "boot" "$PKG_DIR/boot.img"
flash_one "dtbo" "$PKG_DIR/dtbo.img"
if [ -e "images/cust.img" ]; then
    flash_one "cust" "$IMG/cust.img"
fi
```

单测里直接跑 `sh -n` 校验语法。

### 读取更快 + 进度条

以前用 `ZipInputStream` 从第一个条目顺序读到最后一个，5 GB 的包要读完 5 GB 才出结果。
现在改成读 zip 中央目录 + 按 offset 随机取出 `.bat`（和「分区脚本清理」同一套），
只解需要的那几个脚本；只有 provider 给的 fd 不可定位（网盘、管道）时才退回顺序扫描。

页面顶部有进度条：读取按脚本字节数走，写包按已拷贝字节走（`已拷贝 / 总大小`）。

## 二、分区脚本清理

流程是三步，页面上也按这个顺序排：

1. **第一步 · 选择刷机包**；
2. **第二步 · 勾选要删掉的分区**：点一下行就打勾（**立即变色**，不再需要退出重进）；
   顶部搜索框按分区名 / 镜像名 / 原文实时筛选，旁边有 `勾选匹配`、`清空`；
3. **生成**：**不弹保存框**，直接写到原包所在的文件夹，
   文件名前面加「（已修改分区）」。先写 `.tmp` 再改名，中途失败不会破坏原包和上一次的成品。

   路径怎么来的：从所选的 uri 反推真实文件（外部存储 / 下载 / 文件管理器三种来源都支持）。
   推不出来（云盘、SFTP）才退回系统保存框；目录在但没「所有文件访问权限」时，
   直接跳到该权限页，开完回来点一次即可。

其它细节：

- 多个脚本时先选脚本（顶部横向标签）；
- 每行显示分区名、行号、命令原文；`封装函数`、`复合语句` 会单独标黄提醒；
- 包内脚本按原编码写回（GBK 的 `.bat` 不会乱码），其余条目按字节直拷。

支持 `.zip` 和 `.tgz`（tgz 走流式重写），原包始终不动。

> 勾选状态放在 Compose 的 `Set` 里，不再依赖 `PackageScanner.Line.removed` 这种普通可变字段——
> 后者改了不会触发重组，表现就是「点了没反应」。写包时由 `PkgTool.buildReplaced` 统一把
> 勾选集合翻译成「哪些脚本要重写、重写成什么」，UI 和写包只有一份逻辑。

删掉 `if ... then` 块里唯一一条命令时会自动补一个 `:` 占位，避免生成
`if ...; then fi` 这种语法错误的脚本。

## 三、输入功能开关

关掉后，原包主界面悬浮条上的「输入」按钮**整个消失**（`FloatBtn.applyTab()` 先读
`Prefs.inputEnabled()`，关闭时把悬浮条设为 GONE）。悬浮条每 100 ms 自检一次，
在工具箱里拨开关，回到桌面 0.1 秒内就生效，不用重启。

## 四、小米线刷（MiFlash）

原包「小米线刷」解压完会调 `com.chenfix.bat2sh.MiWrap.apply(解压目录)`，把目录里的
`.sh` 改名成 `xxx.real`，再生成同名壳脚本：跑完（退出码 0）自动删掉解压目录，失败则保留。
这个类原来只存在于独立的 bat2sh dex 里，上一版把旧 dex 换掉后一起没了，
表现为**选完文件就 `NoClassDefFoundError: com.chenfix.bat2sh.MiWrap`**。

现在用 Java 重写回 `com/chenfix/bat2sh/MiWrap`（编进 `classes2.dex`），行为与原版一致：
只处理路径含 `/miflash` 的目录、只处理 `.sh`、已有 `#CHENFIX-WRAP` 标记的跳过（幂等）、
`.real` 命名沿用 `原名去 .sh + .real`。

## 五、USB 直刷（OTG）

### 为什么不用 root 也能发 fastboot

fastboot 本身就是 USB 批量端点上的几行 ASCII 命令：

```
download:00001000
<1024 字节数据>
flash:boot
```

原来 `su -c fastboot flash ...` 之所以要 root，不是协议需要，而是 fastboot 这个可执行文件
要自己 `open("/dev/bus/usb/001/002")`，普通应用没有这个权限。

现在改用 Android 自带的 `UsbManager`：系统替应用打开设备、把 fd 交过来，之后用
`bulkTransfer` 收发。权限来自系统弹出的「允许访问 USB 设备」，与 root 无关。

实现要点：

- 接口按 fastboot 规范识别：class `0xFF` / subclass `0x42` / protocol `0x03`，取两个 bulk 端点
- 命令回 `OKAY` / `FAIL` / `INFO` / `DATA`；`DATA` 后面跟 8 位十六进制额度
- 数据按 16KB 一块发（和 AOSP fastboot 一致，超过 16KB 在部分机型会直接失败）
- flash 的应答最长等 300 秒，因为设备要真正写进闪存
- A/B 设备先 `getvar current-slot`，自动把 `boot` 变成 `boot_a`

### 两种用法

| 模式 | 适合 | 操作 |
|---|---|---|
| 单文件 | 刷一个 boot / init_boot / recovery | 选镜像 → 分区按文件名自动推断（可改）→ 刷入 |
| 文件夹批量 | 整包线刷 | 把线刷包解压，选中 `images` 文件夹，自动列出所有 `.img` 并按文件名匹配分区，勾选后一次刷完 |

批量模式会逐个分区刷、每个分区记一行日志；中途失败就停下，并告诉你已经成功几个。

### 限制（必须知道）

- **手机只能刷另一台设备**。手机是 USB host，用 OTG 线连目标机；刷本机物理上做不到。
- 目标机要**已解锁 Bootloader**，否则 fastboot 直接拒绝写。
- `system` / `product` 这类**逻辑分区只在 fastbootd 里有**，普通 bootloader 下刷会报
  `partition not found`。页面底部有「fastbootd」按钮，切过去再刷。
- 单个镜像超过设备 `max-download-size`（通常 256MB ~ 1GB）会提示暂不支持，`super.img` 一般会超。
- OTG 供电不足的机型可能识别不到设备，换带供电的 OTG 线或扩展坞。

## 六、联想 XML 解密

联想从 ZUI 15 起把 QFIL 的分区表脚本加密了：官方包里叫 `rawprogram*.x`、`patch*.x`、
`contents.x`，正文是高熵密文，只是套了个 ZIP 本地文件头，所以解压工具和 `qdl` 都读不了。
这就是「QDL 页选官方包 → 扫描 → 未找到 xml 文件」的真正原因，不是扫描逻辑的错。

这一页把它就地解开，**进页面就自动扫，不用手点目录**：

1. 用 `MANAGE_EXTERNAL_STORAGE` 直接遍历 `/storage/emulated/0` 和外置 SD，
   找所有放着分区表的目录（深度上限 7 层，跳过 `Android/`、`DCIM/`、`Tencent/` 等大目录）；
2. **两种目录都能认**：
   - 有加密 `.x` 的 → 标「N 个 .x 待解密」，点一下就地解；
   - 已经是 `rawprogram*.xml` 的 → 标「N 个分区表 · 已解好，可直接用」，点一下只提示去 QDL 页；
3. 结果带完整路径、是否含 `.img`，含镜像的目录排在最前；
4. 每个文件解完都校验内嵌 SHA-256，解出乱码不会当成功。

> **如果你的包里本来就只有 `.xml` 没有 `.x`**：那说明这个包的分区表是明文（第三方重打包，
> 或者之前已经解过），**不需要跑这个功能**，直接「高通 QDL → 刷机包目录 → 扫描」就能刷。
> 页面上这类目录会显示成绿色的「已解好，可直接用」。

底部还有「手动选择文件」兜底：走 `OPEN_DOCUMENT` 选一个文件，和「bat转sh」同一套，
靠 `/proc/self/fd` 反查出真实路径再解它所在目录。包放在扫描没覆盖到的位置时用它。

> **为什么能自动扫**：App 本来就申请了 `MANAGE_EXTERNAL_STORAGE`（分区脚本清理写回原包目录也在用），
> 普通 `File.listFiles()` 就能读。先在「关于」页确认这个权限是开着的；没开时页面会提示并给开启入口，
> 从设置页回来会自动重扫，不用再点一次。

算法（与开源工具 LTBox 的 `crypto.rs` 一致）：

```
容器 = [ZIP 本地头] [IV 16] [Salt 16] [AES-256-CBC 密文]
Key  = PBKDF1-SHA256(password = "OSD", salt, 1000 次, 32 字节)
明文 = [原长 i64le] [签名 CF 06 05 04 03 02 01 FC] [数据] [SHA-256 32]
```

`contents.x` 没有 ZIP 头，正文从 0 开始；带 ZIP 头的从 `30 + nlen + elen` 开始。
代码不写死偏移：先按头算，再试 0，最后盲扫前 512 字节（每次只解两个块比对签名，很快）。

解完直接「高通 QDL → 刷机包目录」选同一个目录，扫描就能列出 `rawprogram*.xml`。
真刷前先开「模拟刷写」跑一遍；`Storage Type` 必须是 **UFS**。

> programmer 不用自己准备：`assets/Loader/Config.xml` 里已有
> `TB323FU_联想AI平板拯救者Y700五代`，`prog_firehose_ddr.elf`（315,384 B）随包内置，
> QDL 页选机型就会自动取。这一步只补 XML，别把 `.elf` 随便改名丢进 `image/`。

> 只处理 `.x → .xml` 这一步，不碰镜像、不改包结构。国行 `ZUXOS` 包和国际 `ZUI` 包
> 用的是同一套加密，都能解；但**两边的镜像不要混刷**。

## 七、文件 / 目录选择器

原包所有选择动作都收在同一个合成类 `m81`（`ActivityResultContract` 的 `createIntent`），
一个 `packed-switch` 分发三件事：

| case | 分支 | 用途 | 覆盖的界面 |
|---|---|---|---|
| 2 | `pswitch_2` | `OPEN_DOCUMENT_TREE` 选目录 | QDL 线刷、QFIL 线刷、欧加真全量包、分区脚本清理、小米线刷解压目录 |
| 1 | `pswitch_3` | `OPEN_DOCUMENT` 选文件（多类型） | 小米线刷选 `.tgz`、bat转sh 选包、AVB 签名等 |
| 0 | `pswitch_4` | `OPEN_DOCUMENT` 选文件（可持久授权） | 同上，带 `0x41` 权限标志 |

三个分支末尾都接了 `PickerIntent.prefer(Context, Intent)`，全 App 走同一套逻辑。

### 选目录：走「选择文件」界面，回调里折算父目录

系统的 `OPEN_DOCUMENT_TREE` 界面是纯文件夹列表，根目录受限、看不到 `Android/data`；
而「选择文件」（`OPEN_DOCUMENT`，小米线刷选 `.tgz` 用的就是它）那个界面能正常浏览。

所以 `PickerIntent.prefer` 在 `OPEN_DOCUMENT_TREE` 分支改成直接返回一个
`ACTION_OPEN_DOCUMENT` + `*/*` 的 Intent —— **和小米线刷同一个界面、同一条取路径逻辑
（`le1.F` → `PathFix.fix`）**，不再经过任何中转 Activity。

回调侧（`r30`，QDL / QFIL 两块共用）在拿到路径后插入一步 `PickPath.asDir`：

| 选中的是 | 填进「刷机包目录」的是 |
|---|---|
| 文件（如 `rawprogram0.xml`） | 它的父目录 |
| 目录 | 目录本身（ROM 自家 picker 支持选目录时的结果） |

这样调用方拿到的仍是纯目录路径，后续扫描 `rawprogram*.xml`、调 qdl 完全不变。

用法：点「浏览」→ 在文件列表里点开刷机包目录 → 随便点一个文件（比如 `rawprogram0.xml`）
→ 目录自动回填，点「扫描」即可。

> 上一版用 `PickDirViaFileActivity` 中转、靠 `realFileOf` 反推路径，在 OriginOS 上
> `_data` 列拿不到，路径为 null 就静默取消（表现为「输入框没变化」）。这一版去掉了中转，
> 直接用和小米线刷完全相同的解析链，并把目录折算放进回调里。

### 选文件：ROM 优先，最后交给系统

按同一份候选表探测；全不命中时扫描设备上所有处理 `OPEN_DOCUMENT` 的组件，跳过 AOSP 的
`com.android.documentsui` / `com.google.android.documentsui`，取第一个接管；仍然没有就原样
交给系统（不会 `ActivityNotFoundException`）。

> **Android 11+ 的坑**：`queryIntentActivities` 受包可见性限制，不声明就永远返回空。
> Manifest 里补了 `<queries>`：逐个列出候选包，并额外声明
> `OPEN_DOCUMENT_TREE` / `OPEN_DOCUMENT` / `GET_CONTENT` 三个 intent
> （**不能带 `<data mimeType>`**，带了就会按类型过滤，查 `OPEN_DOCUMENT` 反而永远是空）。

真机排查：`logcat -s ChenAxic`
- `picker -> 包名 (action)`：命中 ROM picker
- `picker -> file-picker (android.intent.action.OPEN_DOCUMENT_TREE)`：走「选择文件」界面
- `pick path=… -> dir=…`：选完折算出的目录
- `picker -> 包名 (action, scanned)`：二级扫描命中
- `picker fallback`：交给系统默认

**关于页自检**：「关于」卡片显示 `版本 …（build N）`，下面「本机可用的选择器」列出设备上
真正注册了「选目录」「选文件」的组件（`包名/类名`），可直接确认 ROM 有没有自家 picker。


## 校验结果

| 项 | 结果 |
|---|---|
| 全包方法 / 字段解析 | 0 缺失 / 0 缺失 |
| **全包整类缺失（NoClassDefFoundError）** | **0**（新增检查项，之前是盲点） |
| 被覆盖类新增缺失（对比基线） | 方法 0 / 字段 0 |
| 全包 `invoke-custom` | 0（6 个 dex 全查过） |
| 生成脚本 `sh -n` | 通过 |
| zip 写回（追加 .sh） | 条目数/内容/CRC 全部正确（ZipFile 读取校验） |
| 扫描→删行→写回 | 目标行删除、其余保留、条目数不变 |
| 写回原包目录（端到端） | `.tmp` → 改名成功、原包字节完全一致、无残留临时文件 |
| 勾选集合→写包 | 只删勾选的行，未勾选的原样保留（4 条断言，含跨脚本同号不串） |
| 文件名前缀 / 默认目录 | `（已修改分区）…`、`（bat转换）…`；原包目录能推出时精确定位 |
| 联想 .x 解密 | 解密核心用编译产物（`aar_main_jar` 的 `LenovoX`）在 JVM 上跑真实样本：`rawprogram_unsparse0.x` → 11055 B、`contents.x` → 89307 B，内嵌 SHA-256 全部通过；截断样本正确判负；目录批量模式 3 个文件全部落地 .xml |
| USB 直刷类进入 dex | `UsbFastboot` / `UsbFlashActivity` 在 `classes2.dex`，Manifest 已注册，`usb.host` 声明 required=false |
| 目录选择改道 | 选目录：`PickerIntent` 返回「选择文件」界面，`r30` 回调经 `PickPath.asDir` 折算父目录（`dexdump` 全包仅 1 处调用）；选文件：`PickerIntent` 被 `m81.q0` 引用 3 次；`<queries>` 12 包 + 3 intent（不带 data 过滤）；无中转 Activity |
| 签名 | 与原包同证书 |

## 构建

```sh
cd /workspace/chenaxic-portal
sh build_apk.sh
# 产物：/workspace/chen-2.6.7-雾寒第三次修改.apk
```

dex 顺序：`我们运行时 2 + R 1 + 原包 3 = 6`。

构建期两道门禁，任何一条不过就直接失败：

1. d8 之后检查 `invoke-custom`，有就失败（Android 不支持 Java 21 的 typeSwitch）；
2. 签名后对成品跑 `check_members.py`：除了成员级解析，还会拿 `android.jar` 的类表比对，
   凡是「引用了、包里没有、也不是系统类」的整类缺失（`NoClassDefFoundError`）都报错。

## 回滚

`/workspace/chen-2.6.7-雾寒第二次修改.apk`（versionCode 58）是基线，可直接覆盖安装回去。
