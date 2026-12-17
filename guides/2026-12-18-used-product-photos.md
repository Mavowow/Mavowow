# [mavowow.com](https://mavowow.com) · 二手商品图该用 AI 生成、编辑，还是精修？ / Generate, edit or retouch a used product photo?

## 简体中文

**只有文字，先用图片生成试构图。有实拍，换布景用图片编辑，清理拍摄污点用商品精修。** 买家要看这台机器的实际成色，就从这台机器的实拍开始。原图没拍清的地方要补拍。

### 一台二手收音机，三种不同的任务

假设收音机有两个银色旋钮，右上角掉漆。摄影台上还有一粒灰尘。先把「能改的拍摄痕迹」和「必须保留的商品特征」分开。

| 手头的材料与目的 | 选择入口 | 交给同事前看什么 |
|---|---|---|
| 只有一句「浅木桌上的老收音机」，想试布景 | 在[工作台](https://mavowow.com/zh/workbench?kind=image&utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_used-radio)选「图片生成」，确认模型支持文生图 | 标为构图草案。不能用它证明在售机器有几个旋钮。 |
| 已有清楚的正面照，想换掉杂乱背景 | 选「图片编辑」，把实拍作为参考，确认模型支持图片编辑和目标比例 | 对照原图，数旋钮，检查刻度方向和掉漆的位置。 |
| 构图已经合适，只想清掉桌面灰尘 | 用[商品精修](https://mavowow.com/zh/ai-ecommerce/product-retouch)，写清清理范围和保留项 | 放大对照桌面与机身交界处。如果连掉漆也一起消失，就退回。 |

### 给修图人的一条具体要求

> 只清理收音机左侧桌面上的灰点。保留机身右上角的掉漆、两个银色旋钮、刻度数字和网罩纹理。不要把机身翻新。

**验收时先看实物差异，再看画面。** 假设原图有一处刻度看不清，精修后却出现了清楚的数字。先补拍刻度近照核实。放大后看起来清楚，仍然不足以证明数字正确。

如果要比较两种布景，固定实拍、比例和商品说明，只调整背景明暗。先淘汰改变成色、文字或结构的版本，再缩到列表图大小看哪张更容易辨认。可把「右上角掉漆仍可见」写入[审图表](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.csv)的通过条件，附上原图文件名。

Mavowow 发布 · 2026-12-18 · AI 辅助整理，已核对公开工作台与精修说明。收音机为假设案例，未实际生成或修改照片。

## English

**Use Generate to explore a composition from text, Edit to change the setting of a real photo, and Product retouching to clean up photographic blemishes.** To show buyers the condition of a particular unit, start with photos of that unit. Reshoot details the source photo doesn't resolve.

### One used radio, three jobs

Suppose the radio has two silver knobs and chipped paint at the top right. There's also a speck of dust on the table. Decide which marks belong to the item and which belong to the shoot.

| What you have and what you need | Where to start | What to check before handoff |
|---|---|---|
| Just a brief to try a vintage radio on a pale wood desk | In the [workspace](https://mavowow.com/en/workbench?kind=image&utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_used-radio), choose Generate and check for text-to-image support. | Label the result as a composition draft. It cannot establish how many knobs the unit for sale has. |
| A clear front view with a cluttered background | Select Edit, supply the actual photo as the reference and check model support for editing and the target aspect ratio. | Count the knobs. Compare the direction of the dial scale and the location of the chip with the original. |
| An otherwise usable photo with dust on the table | Open [Product retouching](https://mavowow.com/en/ai-ecommerce/product-retouch) and specify what to remove and what to keep. | Zoom in where the case meets the table. Reject the edit if it also removes the chipped paint. |

### A brief for the retoucher

> Remove only the speck on the tabletop to the left of the radio. Keep the chipped paint at the top right, both silver knobs, the dial numbers and the grille texture. Leave the finish as it is.

**Check condition before judging the composition.** Suppose a number on the dial is unreadable in the original but crisp in the retouched version. Take a close-up of the dial to verify it. A sharp digit alone cannot establish that it is correct.

To compare two settings, keep the source photo, aspect ratio and product description fixed. Change only the background brightness. Discard versions that alter the item's condition, lettering or structure, then compare the remaining shots at thumbnail size. In the [review sheet](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.en.csv), enter “Chip at top right still visible” under Acceptance criteria and add the source filename as the reference.

Published by Mavowow · 2026-12-18 · Prepared with AI assistance and checked against the public workspace and retouching instructions. The radio is a hypothetical example. No photos were generated or edited.
