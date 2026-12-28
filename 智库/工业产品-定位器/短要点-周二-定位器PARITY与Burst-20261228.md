# 短要点：周二定位器 PARITY/FRAMING 与 Burst（2026-12-28）

对照 origin/main `44d6edd57440270a980d16acf86420ee84c1b2c1`（#328）。`.cursor/skills/domain-think-tank/SKILL.md` 第 164 行：周二（2026-12-29）优先补 **PARITY/FRAMING ≠ NO RESPONSE** 或 **Burst 突发 ≠ 请求-应答**（缺逐步则 skip）。两条分列。本稿只取证，不落仓。

## 仓内只读

取证落盘 2026-12-28 17:43:23 Asia/Shanghai。来源均为 `git show 44d6edd57440270a980d16acf86420ee84c1b2c1:path`。

- SKILL.md：34703B，208 行，SHA256=`557ccd32dd09a8aa1d359fe1c4c6ce09c14b857bad4c8bd12e36125713387b0e`。
- 手册摘录 `AI研发产品/研发仿真视频/_study_FY301ME_EN.txt`：138377B，5636 行，SHA256=`36a6e0a364d249cf54269567151d9330d34f9cda976d98c6330537df06150247`。
- 手册 PDF `AI研发产品/FY301ME.pdf`：4234972B，82 页，SHA256=`bfda4275d437ad02d3fade97a2596c4eba6d294d34392ba674e2d2565236a8b5`。PDF 二进制里的换行计数不是正文行数，不拿来当行号。
- `智库/工业产品-定位器/事实与坑.md`：160394B，675 行，SHA256=`676f5128b09156692bd816b886dcff602d313c0d926cc6d624be8d120b008bfe`。

## 1. PARITY/FRAMING ≠ NO RESPONSE

结论：可补记表 5.2 的分格对照。不能补成逐步排故，也不能把共用原因格拆给 FRAMING、OVERRUN、CHECK SUM 各自一行。

出处：摘录第 2119 行 `===== PAGE 40 =====`，表在第 2156–2174 行。PDF 第 40 页，页脚 `5.2`。PDF 页面渲染后核对了表格线。

摘录原文顺序（第 2156–2174 行）：

- `PARITY ERROR`
- `- The line resistance is not according to the technical characteristics.`
- `- Excessive noise or ripple.`
- `- Low level signal.`
- `- Interface damaged.`
- `- Power supply or battery voltage of the configurator lower than 9 V.`
- `OVERRUN ERROR`
- `CHECK SUM ERROR`
- `FRAMING ERROR`
- `NO RESPONSE`
- `- Positioner line resistance is not according to technical characteristics.`
- `- Positioner not powered.`
- `- Positioner not connected or damaged.`
- `- Positioner configured in multidrop mode being accessed by ON LINE SINGLE UNIT.`
- `- Positioner reversibly powered (polarity is reversed).`
- `- Interface damaged.`
- `- Power supply or battery voltage of the configurator lower than 9 V.`

摘录把五条原因写在 PARITY ERROR 下面，OVERRUN ERROR、CHECK SUM ERROR、FRAMING ERROR 紧挨着，下面没有各自的原因行。这是纯文本抽出后的顺序。

PDF 与摘录的差异：第 40 页表 5.2 左栏 PARITY ERROR、OVERRUN ERROR、CHECK SUM ERROR、FRAMING ERROR 之间有横线，分成四行。右栏这四行之间没有横线，是一个合并格。合并格里仍是上述五条：线电阻不合技术特性、噪声或纹波过大、信号电平低、接口损坏、组态器电源或电池低于 9 V。右栏在 FRAMING ERROR 与 NO RESPONSE 之间才有横线。因此这五条是四个报错共用的潜在原因格，不是 PDF 上只属于 PARITY 的原因，也不能按版面把某一条横着对到 FRAMING。按能打开的 PDF 版面写：共用格，不拆给单个报错。

NO RESPONSE 是单独一格，原因七条，与共用格不同：定位器线电阻、定位器没电、没接上或损坏、已配成 multidrop 却用 ON LINE SINGLE UNIT 访问、极性接反、接口损坏、组态器低于 9 V。两边都有接口损坏和组态器低于 9 V。共用格另有 Excessive noise or ripple、Low level signal。NO RESPONSE 另有没电、没接上或损坏、多点却用单机访问、极性接反。

和 NO RESPONSE 差在哪里：表上是两组原因格。四个报错共用一格；NO RESPONSE 自己一格，并写出没电、没接上、扫描方式、极性。手册没有写逐步操作，也没有写「收到了但帧坏了」。2026-12-22《事实与坑》第 644 行写：NO RESPONSE 是 HART 没有应答；「PARITY / OVERRUN / CHECK SUM / FRAMING 是收到了但帧坏了，本轮不拆，留给以后。」后半句是仓内旧述，不是表 5.2 原句，本轮不把它当成手册原文。

能否补记：可补记「表 5.2 中 PARITY / OVERRUN / CHECK SUM / FRAMING 共用原因格，≠ NO RESPONSE 的单独原因格」。缺逐步，不补逐步排故。不把共用五条分派给 FRAMING。

## 2. Burst 突发 ≠ 请求-应答

结论：skip。

摘录全文检索 Burst：未见。PDF 用 pdftotext 的 layout 文本和默认文本检索 Burst：未见。中文摘录 `_study_FY301ME_CN.txt` 在同一提交上也未见 Burst 或「突发」。没有 Burst 的逐步说明，也不发明步骤。

摘录 §3.1 第 1365–1366 行只写：「Even though Hart® is a master-slave type of protocol, it is possible to work with up to two masters in a bus.」这是主从协议和最多两个主站，不是 Burst，也没有写出请求-应答与突发的逐步差别。

《事实与坑》第 24 行、第 143 行有 FieldComm 口径「默认请求–应答」「Burst 可选」。第 655 行写「Burst 突发模式本轮不写。」这些不是 FY301ME 手册里的 Burst 逐步原文，不用来补第 2 条。

## 仍缺

- FRAMING、OVERRUN、CHECK SUM 没有各自的原因行。PDF 右栏是四行共用一格。
- 表 5.2 没有逐步排故。
- FY301ME 摘录和 PDF 都没有 Burst。

不标纸面齐，不写阶段 0 毕业。

## 本文件哈希
正文 SHA256=`fe29652304ca5d44bf8775036c6f4c116ecacc4d94cf3e2a7d19d138d256b2fb`（「## 本文件哈希」之前全部字节，含标题前空一行）。
