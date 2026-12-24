# [mavowow.com](https://mavowow.com) · 批量抠图时，单卖的徽章和两枚套装怎么分别保留？ / How do you cut out single pins and a two-pin set in one batch?

## 简体中文

**三张照片里都有月亮和太阳，分别要交月亮单品、太阳单品和双枚套装，就用「批量抠图」的「单独指定」。** 逐张写清要留哪几枚。即使套装图要保留画面里的全部商品，也写上两枚的名称。留空会让 AI 自动识别主体。

### 先看清单里一行代表什么

- 每行是一张已有实拍，要交透明 PNG，选 [Mavowow 批量抠图](https://mavowow.com/zh/ai-tools/batch-cutout?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_pin-cutouts)。每张图只有一个明显主体时可试「自动识别」。整批都要保留同样的东西时，用「全局指定」写一次即可。
- 每行是同款商品的一个在售变体，要生成统一排版的选款图，选 [SKU 批量图](https://mavowow.com/zh/ai-ecommerce/sku-batch)。每个完整的款式标签对应一个单图结果项。比如给月亮徽章的两种镀色做选款图，可按实际款式分别填「月亮／金色」和「月亮／银色」。

### 三张实拍怎么填

假设店铺有三张获准使用的实拍。每张照片里，两枚徽章都完整可见，平放在灰卡上，彼此留有空隙。先在「出图设置」里把整批默认比例设为 1:1，单独把 C 设为 4:5。再按下表逐张填主体要求。

| 照片与用途 | 单独指定 | 验收目标 | 比例 |
| --- | --- | --- | --- |
| A 月亮单品 | 只留左侧蓝色月亮徽章，去掉太阳和灰卡。 | 月亮 1 枚 | 1:1 |
| B 太阳单品 | 只留下方金色太阳徽章，去掉月亮和灰卡。 | 太阳 1 枚 | 1:1 |
| C 套装海报素材 | 保留蓝色月亮和金色太阳两枚徽章，去掉灰卡，包括两枚之间的灰色。 | 月亮、太阳各 1 枚 | 4:5 |

**比例和主体有不同的默认规则。** B 沿用整批的 1:1 就行。若 B 的主体说明也留空，工具会自行识别，无法从 A 的要求推断 B 要留太阳。C 改成竖版，也仍要点开它填写两枚徽章的要求。

### 为什么三张图一共出现四枚徽章，仍可能退回？

试着把 A 和 B 的结果对调。总数仍是四枚，月亮和太阳也各出现两次，但两张单品图都配错了。对照上表逐行核对图案、件数和画幅。再把 C 放到深色和浅色底上，两枚之间的空隙应随底色变化。若始终是一块灰色，退回 C。

若只有 C 漏掉一枚，先核对原片和主体要求，再选中 C 点「重新生成」。若任务显示生成失败，选「重试」。其他图片的结果会保留。AI 可能改变位置、大小或细节。需要把素材精确叠回原图时，先试一张，放大对照月牙尖和太阳的每根光芒。轮廓对不齐就转人工修边，按[审图表](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.csv)记录退回原因。

Mavowow 发布 · 2026-12-25 核对公开工具说明 · AI 辅助编写。已离线核对示例清单和 A、B 对调情形。未上传照片或生成 PNG。

## English

**If three photos each show a moon and a sun, use Per image in Batch background remover to deliver the moon alone, the sun alone and the pair.** Name the pins to keep in each photo. Even when the set includes every product in the frame, name both pins. A blank description triggers automatic subject detection.

### What does one row in your brief represent?

- For one transparent PNG per existing photo, choose [Mavowow Batch background remover](https://mavowow.com/en/ai-tools/batch-cutout?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_pin-cutouts). Try Automatic when each photo has one clear subject. If the same instruction works for the entire batch, enter it once under All images.
- For one consistently styled selection image per variant of the same product, use [SKU batch images](https://mavowow.com/en/ai-ecommerce/sku-batch). Each complete variant label corresponds to one image item. For a moon pin sold in two finishes, you could enter “moon / gold” and “moon / silver” on separate lines.

### Set up the three photos

Assume you have permission to use three photos. Each shows both pins in full on a gray card with a gap between them. In Output settings, set the batch ratio to 1:1 and change only C to 4:5. Then open each photo and enter its subject instructions.

| Photo and use | Per image instruction | Expected contents | Ratio |
| --- | --- | --- | --- |
| A Moon listing | Keep only the blue moon pin on the left. Remove the sun and the card. | 1 moon | 1:1 |
| B Sun listing | Keep only the gold sun pin at the bottom. Remove the moon and the card. | 1 sun | 1:1 |
| C Poster asset for the set | Keep both the blue moon and the gold sun. Remove the card, including the gray area between the pins. | 1 moon and 1 sun | 4:5 |

**Aspect ratio and subject selection have different defaults.** B inherits the batch ratio of 1:1. Leaving B’s description blank also turns on automatic detection for that photo. The instruction for A cannot tell the tool that B needs the sun. Choosing a portrait ratio for C still leaves you with two pins to specify.

### How can four pins across three images still fail review?

Swap the results for A and B. You still have four pins in total, with two moons and two suns, yet both single-item listings show the wrong product. Check the design, quantity and aspect ratio against each row. Place C on a dark background and then a light one. The gap between the pins should change with the background. Send C back if the gap stays gray.

If only C is missing a pin, check its source photo and instructions, then select C and choose Regenerate. If the job failed, choose Retry. The other results stay in place. AI can shift, resize or alter details. If the cutout needs to fit precisely over the original, test one photo first. Zoom in on the tips of the crescent and each ray of the sun. If the outlines do not line up, arrange a manual edge correction and log the issue on the [review sheet](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.en.csv).

Published by Mavowow · Public tool instructions checked 2026-12-25 · Written with AI assistance. We checked the sample list and the A/B swap offline. We did not upload photos or generate PNGs.
