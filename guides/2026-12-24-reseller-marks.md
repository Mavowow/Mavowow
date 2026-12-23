# [mavowow.com](https://mavowow.com) · 两家经销商选中同一款，商品图怎么批量加水印？ / How do you watermark a product photo that two resellers share?

## 简体中文

**两家只要统一的品牌标识，就用同一个 Logo。要从图片上看出样图给了谁，就按收件方分批加文字水印。** 两家都选中的那一款，从同一张干净原图分别做两份副本。把文件名里的 A 改成 B，图上的字不会跟着变。

[Mavowow 批量加水印](https://mavowow.com/zh/ai-tools/batch-watermark?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_reseller-marks)适合给同一批商品图加相同文字或 Logo。下面用一份假设的餐巾选款单演练。收件方代号、分批和对单由团队安排。

### 三张底稿，为什么要交四张图？

经销商 A 选了条纹和方格，B 选了方格和圆点。两家都要求在图上看见自己的代号。先把选款单写成下表，横线代表不应交付。

| 干净底稿 | 发给 A，图上应为 SAMPLE-A | 发给 B，图上应为 SAMPLE-B |
| --- | --- | --- |
| N1 条纹 | N1-A.jpg | — |
| N2 方格 | N2-A.jpg | N2-B.jpg |
| N3 圆点 | — | N3-B.jpg |

先用有权分发的定稿副本，选「文字」，给 N1 和 N2 加 `SAMPLE-A`。下一批重新取无水印的 N2 和 N3，把文字改成 `SAMPLE-B`。两批各两张。表里的文件名是保存建议。若某家选图超过每批 30 张的上限，在这家名下继续拆批，保持代号不变。

### 先看尾字母，再看花纹

挑一张浅底和一张深底试样。选单个水印，放在花纹外的留白处。缩到收件人看图的大小，确认末尾的 A 或 B 仍能看清。若只读得出 `SAMPLE-`，先调文字颜色、大小或边距。不同画幅可以参考[方图和竖图的试样表](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/guides/2026-12-16-watermark-shoe-proofs.md#简体中文)。

打开准备发送的两个文件夹，先把两张方格图并排看。**方格应当相同，水印末尾的字母应当不同。** 再逐列对表。即使 B 文件夹里两张都写着 `SAMPLE-B`，若看到的是方格和条纹，也要退回条纹图，补上圆点图。

### 收到带旧标记的底稿怎么办？

如果 `N2-B.jpg` 上仍有 `SAMPLE-A`，先暂停向 B 交付。找回干净的 N2，重新加 B 的标记，替换错图后再打开文件夹检查。工具不能自动去掉已有水印。只有旧样图时，向供图方索取无水印版本。

这张表能检查交付对象和款式是否匹配。可见水印无法阻止转发，分发权限仍需单独确认。

Mavowow 发布 · 2026-12-24 核对公开工具说明 · AI 辅助编写。已按示例选款单核对两份交付清单及错发情形，未上传、处理或发送真实图片。

## English

**Use one logo if both resellers need the same branding. If each proof must identify its recipient, apply a different text watermark to each reseller’s batch.** When both select the same design, make two copies from the clean original. Renaming a file from A to B leaves the lettering inside the photo unchanged.

[Mavowow Batch watermark](https://mavowow.com/en/ai-tools/batch-watermark?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_reseller-marks) applies a consistent text mark or logo to a group of product photos. In this sample napkin order, the team assigns recipient codes, forms batches and checks each delivery against the order.

### Why do three originals yield four proofs?

Reseller A chose stripes and checks. B chose checks and dots. Both want their code visible on every photo. Map the order before processing anything. A dash means that design stays out of that delivery.

| Clean original | Send to A with SAMPLE-A | Send to B with SAMPLE-B |
| --- | --- | --- |
| N1 Stripes | N1-A.jpg | — |
| N2 Checks | N2-A.jpg | N2-B.jpg |
| N3 Dots | — | N3-B.jpg |

Start with copies of approved photos you have permission to distribute. Select Text and mark N1 and N2 with `SAMPLE-A`. For the next batch, take clean copies of N2 and N3 and change the text to `SAMPLE-B`. That gives you two proofs per batch. The file names in the table are suggestions. If a reseller selects more than the 30 photos allowed per batch, split that order into smaller groups and keep the same code.

### Read the last letter, then check the pattern

Test one light photo and one dark photo. Place a single mark in open space outside the pattern. At the size the recipient will see, check that the final A or B is still legible. If you can only read `SAMPLE-`, adjust the text color, size or margin. For mixed aspect ratios, see the [square and portrait proofing table](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/guides/2026-12-16-watermark-shoe-proofs.md#english).

Open the delivery folders and compare the two photos of the checked napkin side by side. **The pattern should match and the last letters should differ.** Then check each column against the photos. Even if both files in B’s folder say `SAMPLE-B`, a folder containing checks and stripes still fails. Remove the striped napkin and add the dotted one.

### What if the source already carries a watermark?

If `N2-B.jpg` still shows `SAMPLE-A`, hold B’s delivery. Retrieve the clean N2, apply B’s mark, replace the incorrect proof and reopen the folder to check it. The tool cannot remove an existing watermark automatically. If you only have a marked proof, request a clean copy from the supplier.

This check matches each design to its intended recipient. A visible mark cannot prevent forwarding. Confirm distribution rights separately.

Published by Mavowow · Public tool instructions checked 2026-12-24 · Written with AI assistance. We checked both sample delivery lists and the mix-ups against the example order. We did not upload, process or send real photos.
