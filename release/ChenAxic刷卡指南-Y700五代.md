# 用 ChenAxic 刷拯救者 Y700 五代（TB323FU）

## 先说结论

| 场景 | ChenAxic 能不能做 | 走哪条路 |
|---|---|---|
| 刷 boot / init_boot / recovery / dtbo / vbmeta | **能** | 首页「Fastboot 功能 → 刷写分区」或「USB 直刷」 |
| 打 Magisk / KernelSU | **能** | 首页「KernelSU 一键修补」→ 自动刷入 |
| 整包回刷（官方包） | **能，但要先解密 XML** | App 内「联想 XML 解密」→ QDL 页（或直接用 `TB323FU_解密XML/` 的明文脚本） |
| 整包回刷（不解密） / 救砖 | 只能电脑 QFIL | QFIL + `prog_firehose_ddr_TB323FU.elf` |

为什么以前说整包不行：**联想把分区表脚本加密了**。官方包里那些 `rawprogram*.x` /
`patch*.x` / `contents.x` 不是 XML，而是 AES-256 加密容器，`qdl` 读不了。

现在已经解开了——算法是公开的（LTBox 开源实现）：

```
文件 = [IV:16][Salt:16][AES-256-CBC 密文]
Key  = PBKDF1(SHA-256, "OSD", salt, 1000 次, 32 字节)
明文 = [长度 i64LE][签名 cf060504030201fc][数据][SHA-256:32]
```

`TB323FU_解密XML/` 里是国际 ROW 12.104 那 16 个 `.x` 的明文，每个都校验过内嵌 SHA-256。
把它们和 `prog_firehose_ddr_TB323FU.elf` 一起放进官方包的 `image/` 目录，QDL 页就能扫描到并真刷。

---

## 零、官方包在哪下

联想的 QFIL 包不单独发布，只能整包下。下面三个都是原厂签名固件（lolinet 镜像站，2026-08 上传）：

| 版本 | 区域 | 大小 | 格式 |
|---|---|---|---|
| `ZUXOS_2.0.12.088_ST_260610` | **国行** | 10.16 GB | 7z |
| `ZUI_18.0.12.104_ST_260711` | 国际 | 6.41 GB | **zip** |
| `ZUI_18.0.10.084_ST_260421` | 国际（旧） | 5.19 GB | 7z |

- 国行：https://mirrors.lolinet.com/firmware/lenowow/2026/Legion_Y700_Gen5_2026/TB323FU_CN/TB323FU_CN_OPEN_USER_Q00020.0_A16_ZUXOS_2.0.12.088_ST_260610.7z
- 国际 12.104：https://mirrors.lolinet.com/firmware/lenowow/2026/Legion_Y700_Gen5_2026/TB323FU_ROW/TB323FU_ROW_OPEN_USER_Q00020.0_A16_ZUI_18.0.12.104_ST_260711.zip
- 国际 10.084：https://mirrors.lolinet.com/firmware/lenowow/2026/Legion_Y700_Gen5_2026/TB323FU_ROW/TB323FU_ROW_OPEN_USER_Q00020.0_A16_ZUI_18.0.10.084_ST_260421.7z

手机下载建议选 **zip 那个**：7z 解压要额外 20 GB 空闲，zip 系统文件管理器就能解。国行机器最终还是得用国行包，注意别拿国际版 boot 刷国行系统。

## 一、准备

1. **解锁 Bootloader**（只需一次）
   - 设置 → 关于平板 → 连点版本号进开发者选项 → 打开「OEM 解锁」
   - 关机，按住 **音量下 + 电源** 进 fastboot，电脑执行 `fastboot flashing unlock`
   - 平板屏幕按音量键选「YES」确认，**这一步会清空数据**
2. **让目标平板进 fastboot**
   - 关机后按住 **音量下 + 电源**，看到 fastboot 界面松开
   - 已经在系统里的话，也可以 `adb reboot bootloader`
3. **连线**
   - 手机当主机：OTG 线接目标平板，手机端会弹「允许访问 USB 设备」，选允许
   - 平板电量 50% 以上，用能传数据的线，别用只能充电的
4. **手机端**
   - ChenAxic 装上并授予 root（App 的启动门禁要 root，但 USB 直刷本身不调 `su`）

---

## 二、方法一：首页「Fastboot 功能 → 刷写分区」（推荐）

首页那张卡的副标题是「刷入 boot/dtbo/init_boot/recovery，校验镜像头并自动识别 A/B 槽位」，点进去就是「刷写分区」页。

1. 先把镜像放进手机存储（下载目录就行）
2. 首页点那张 Fastboot 卡 → **刷写分区**
3. 选 **刷入 boot**（或 dtbo / init_boot / recovery）
4. 选文件 → App 会先校验镜像头，不是合法 boot 镜像会直接拒绝
5. 点刷入，日志里能看到 `Sending 'boot_a'`、`Writing 'boot_a'`、`OKAY`

要点：

- App 会自动 `getvar current-slot`，A/B 设备写的是**当前槽**，不会碰另一个槽
- 刷 `init_boot` 时有「一键刷入 init_boot (a+b)」选项，两个槽一起刷，切槽也不会掉 root
- 刷完点「重启到系统」，或手动 `fastboot reboot`
- 想刷别的分区，用 **自定义分区刷入**，自己填分区名

## 三、方法二：「USB 直刷」（不依赖 root 授权）

入口：**雾寒版自有功能 → USB 直刷**。这条路走 Android 自带的 `UsbManager`，全程不发 `su`。

1. 等设备列表出现你的平板（显示 VID:PID 和「已授权」）
2. 右上切到 **单文件**
3. 选镜像，分区名会按文件名自动填（`boot.img` → `boot`），可以手改
4. 点「刷入 boot」

如果列表是空的，多半是 OTG 供电不够或线材问题，换带供电的 OTG 线/扩展坞；页面会显示识别到的设备名，拿这个对照 `lsusb` 就能判断是没识别还是识别错。

## 四、方法三：批量刷（谨慎）

把官方包解压，选里面的 `image` 文件夹，App 会列出所有 `.img`。

**注意：进页面时默认是全选。先点一次「全不选」，再按下面的表勾。**

### 可以勾的

| 文件 | 分区 | 说明 |
|---|---|---|
| `boot.img` | boot | 96 MB，内核 + ramdisk |
| `init_boot.img` | init_boot | 8 MB，Magisk 补丁就在这 |
| `vendor_boot.img` | vendor_boot | 96 MB，vendor ramdisk |
| `dtbo.img` | dtbo | 22 MB |
| `recovery.img` | recovery | 100 MB |
| `vbmeta.img` | vbmeta | 12 KB |
| `vbmeta_system.img` | vbmeta_system | 4 KB |

### 绝对不要勾的

| 文件 | 原因 |
|---|---|
| `super_1.img` ~ `super_8.img` | EDL 分段，fastboot 里没有名为 `super_1` 的分区，勾了必失败；真刷 `super` 得先合并再进 fastbootd |
| `userdata_1~12.img`、`metadata_*.img`、`dataext_*.img` | 同上，都是按物理偏移切的段 |
| `gpt_main*.bin`、`gpt_backup*.bin`、`gpt_both*.bin` | 分区表本身，刷错直接变砖 |
| `xbl*.elf`、`abl.elf`、`tz.mbn`、`aop.mbn`、`hypvm.mbn`、`uefi*.elf` | bootloader 链，顺序错（尤其 xbl 必须最后）就开不了机 |
| `lenovocust.img`、`lenovoraw.img`、`elabel.img` | 联想校验分区，动了可能触发校验失败 |

批量是**按文件名顺序逐个刷**的，中途失败会停下并告诉你成功了几个。刷完建议再单独刷一次 `vbmeta`，避免 AVB 校验不过。

---

## 四点五、关于「高通 QDL」那个页面

页面里「QDL 线刷 · 刷机包目录」的命令就是：

```
qdl --storage=ufs <prog_firehose_ddr_TB323FU.elf> '<rawprogram*.xml>'
```

卡点只在分区表脚本：官方包给的是 `.x` 加密文件。两条路选一条：

**A. 用 App 自带的解密页（推荐，不用电脑）**

1. 官方包解压，得到 `.../image/`（有 `boot.img`、`super_1.img` 等）
2. ChenAxic → 雾寒版自有功能 → **联想 XML 解密** → 选择文件 → 点 `image/` 里的 `boot.img`
3. 页面把 16 个 `.x` 全部解成同名 `.xml`，就写在旁边
4. QDL 页 → 机型选 `TB323FU…Y700五代`（programmer 已内置）→ 浏览 → 选 `image` 目录 → 扫描

**B. 用已经解好的文件**

把 `TB323FU_解密XML/*.xml` 复制进 `image/`，效果和 A 完全一样。

5. 能列出 `rawprogram1~5`、`rawprogram_unsparse0`、`rawprogram_save_persist_unsparse0` 就对了
6. **先开「模拟刷写」**（`qdl --dry-run`，不碰设备）跑一遍，确认没有 XML 解析错误
7. 关掉模拟，平板进 9008（关机 → 按住音量上 + 下插线），真刷

**保数据**：默认的 `rawprogram_save_persist_unsparse0.xml` 会写 `metadata_*` 和 `userdata_*`，
也就是清空用户数据。想保留就用 `TB323FU_解密XML/保数据版/` 里的同名文件覆盖。

真刷时 Storage Type 一定要是 **UFS**，中途不能拔线。`super` 分 8 段、`userdata` 12 段，
脚本里的数值一个都不要改。

## 五、整包 / 救砖：电脑 QFIL（不想解密时）

1. 装 QFIL 和高通 9008 驱动
2. 平板关机，按住 **音量上 + 下** 插 Type-C，设备管理器出现 `Qualcomm HS-USB QDLoader 9008`
3. QFIL 选 **Flat Build**：
   - Programmer Path 选 `prog_firehose_ddr_TB323FU.elf`
   - **Storage Type 必须选 UFS**
   - Load Content 选包里的 `contents.xml`（没有就选 `rawprogram*.x` + `patch*.x`）
4. 点 Download，中途**不能拔线**

如果 QFIL 报 Sahara 握手失败，换 `prog_firehose_lite_TB323FU.elf` 再试一次。

---

## 六、常见报错对照

| 现象 | 原因 | 处理 |
|---|---|---|
| `FAILED (remote: 'not allowed')` | Bootloader 没解锁 | 先 `fastboot flashing unlock` |
| `FAILED (remote: 'partition not found')` | 分区在 fastbootd 才有（`system`、`product` 这类逻辑分区） | 先 `fastboot reboot fastboot` |
| 设备列表一直空 | OTG 供电不足 / 线只能充电 / 平板没进 fastboot | 换线、换带供电的 OTG、确认屏幕在 fastboot |
| 刷完卡 logo | 镜像版本和系统不匹配（比如拿 ROW 的 boot 刷国行） | 用**自己这台机器同版本固件**里的 img，或整包 QFIL |
| 刷 `init_boot` 后 Magisk 掉了 | 只刷了当前槽，切槽后另一个槽是原厂 | 用「一键刷入 init_boot (a+b)」 |
| `Sending` 卡住不动 | 镜像太大 / USB 掉线 | 换线，重进 fastboot 再试 |
| QDL 页报「未找到 xml 文件」 | 官方包的分区表是 `.x` 加密文件 | 先跑「联想 XML 解密」选一次 `image/` 里的文件，再扫描 |

---

## 七、本次已备好的文件

- `TB323FU_解密XML/`（16 个明文 XML + `说明.md`）— 官方包的分区表脚本，放进 `image/` 即可
  - `保数据版/rawprogram_save_persist_unsparse0.xml` — 覆盖同名文件可保留数据
  - `prog_firehose_ddr_TB323FU.elf` 已一起放进该目录
- `TB323FU_xml解密包.zip`（179 KB）— 上面整个目录的压缩包，方便传手机
- `prog_firehose_ddr_TB323FU.elf`（315 KB）— QFIL 用，主选
- `prog_firehose_lite_TB323FU.elf`（259 KB）— DDR 训练失败时备用
- `TB323FU_分区镜像/` 下已取出 `boot.img`、`init_boot.img`、`dtbo.img`、`vbmeta.img`、`vbmeta_system.img`，可直接拷进手机用 ChenAxic 刷

**版本提醒**：XML 和这几个 img 都来自 `ZUI 18.0.12.104_ST_260711`（国际版 ROW）。国行是 `ZUXOS 2.0.12.088_ST_260610`，两者的 `super` 分段不一定一致。国行机器请用国行包解出来的 XML，或者直接电脑 QFIL，别混刷。
