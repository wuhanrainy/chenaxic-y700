# chenaxic雾寒第三次修改

适配橘子系统的 chenAxic3.0

> 原作者：@ChenXluk　基于 2.6.6 版本制作

**本次新加功能：**

1. 优化了我自己的功能，并自动整合在雾寒自有功能里面
2. 输入功能可在雾寒自有功能中选择性开启，bat 转 sh 也一并加入到此
3. 新增了 sh 刷入分区删除功能 —— 专为天玑 lk 解锁设备打造，可在雾寒自有功能开启

使用 deepseekv4.1flash 修改

如有任何侵权请私信，会作下架处理。有任何问题请私信，会处理。

---

## 下载

| 文件 | 说明 |
|---|---|
| `release/ChenAxic-2.6.7-v92.zip` | 完整压缩包，解压后是下面的 APK |

压缩包内是 `chenaxic-2.6.7-v92.apk`，直接安装即可。

APK 信息：

```
包名          com.ChenXluk.org
versionCode   92
versionName   2.6.7-雾寒第三次修改
体积          约 55 MB
签名 SHA-256  fc6f9ca5dd2f5a297734cfa45012053a4da6144fe1a40175d3355a565bfe37b2
文件 SHA-256  6d6682faf375f0a454c5db236b80a48d0a1c846087a3ff040667d034e65b8e23
```

直链（不用登录 GitHub）：

```
https://github.com/wuhanrainy/chenaxic-y700/releases/download/v92/ChenAxic-2.6.7-v92.zip
```

## 安装

1. 下载 APK，允许「安装未知来源应用」；
2. 首次进入会提示授予「所有文件访问权限」，必须给，否则扫不到刷机包；
3. 进入「联想 XML 解密」→「选择 zip / 7z 包，先看再解」→ 选官方整包 → 勾分区表 → 解出。

解出的目录形如：

```
/storage/emulated/0/Download/ChenAxic解压/<包名>/TB323_ZUXOS_2.0.12.088_Tool/image
```

回到「高通 QDL → 刷机包目录」选这个目录，再点扫描。

## 本次改动（相对原包）

- **刷机包目录能选了**：QDL 和 QFIL 的「浏览」直接调系统文件选择器，选完自动填完整路径；
- **联想官方 `.x` 加密包在 App 内解**：官方整包（7z / zip）先列目录，默认只勾分区表，几十 KB 秒出；
- **`.7z` 原生支持**：`commons-compress` + `xz`，固实压缩顺序读一遍，不是逐条重解；
- 首页自带「所有文件访问权限」引导，Android 13+ 不用再手动翻设置。

## 注意

- **国行与国际版固件不能混刷**：国行 `ZUXOS 2.0.12.088` 与国际 `ZUI 18.0.12.104` 的 img / XML 不通用；
- 只解分区表只能让 QFIL「扫描出分区」，真正线刷还需要 `super.img`、`boot.img` 等镜像，得整包解压；
- 刷机有风险，自行承担。请先备份数据，电量保持 60% 以上。

## 文档

- `release/ChenAxic-自有功能说明.md`
- `release/ChenAxic刷卡指南-Y700五代.md`
