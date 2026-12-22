# [mavowow.com](https://mavowow.com) · 两款双面帽正面一样，选哪种 AI 做商品图？ / Which AI image tool helps shoppers tell two reversible hats apart?

## 简体中文

**买家要选款，用 SKU 批量图，把能区分两款的反面露出来。买家想看同一顶帽子的两种戴法，用商品套图。要解释翻面前后收到几顶帽子，用 A+ 详情页图片。** 如果已经有两张清楚展示差别的实拍，先试着直接用在选款位置。

### 两张图都拍对了，买家仍可能选错

假设店里卖两款均码双面渔夫帽，每单一顶。两款都有藏蓝面。A 翻过来是沙色，B 翻过来是橄榄绿。若选款小图都只展示藏蓝面，即使两张图与实物完全一致，买家也很难凭图决定点哪一张。

先对照货号和实物，分别拍下每顶帽子的两面，再拍一张能看清帽檐翻边的照片。只用有权使用的照片。如果只有藏蓝面的照片，先补拍反面。款色名称无法说明实物的色调和缝线位置。

### 按要解决的问题选入口

| 买家问什么 | 在 Mavowow 里怎么做 | 哪种结果要退回 |
| --- | --- | --- |
| 我想选沙色那款，该点哪张？ | 在 [SKU 批量图](https://mavowow.com/zh/ai-ecommerce/sku-batch?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_reversible-hat)中，每个在售组合填一个完整标签。每个标签对应一张选款图。两款采用相同视角，各自露出反面 | 缩到实际选款尺寸，两张都只看得见藏蓝色 |
| A 翻过来戴是什么样？ | 用[商品套图](https://mavowow.com/zh/ai-ecommerce/product-suite)，只放 A 的 1–5 张同款实拍，选一张颜色准确、轮廓完整的作基准。分别安排整帽图和翻边细节图，配上沙色朝外的实拍 | A 的帽檐出现 B 的橄榄绿，或翻边遮住了需要核对的线迹 |
| 图里有两个角度，买到的是几顶？ | 用 [A+ 详情页图片](https://mavowow.com/zh/ai-ecommerce/a-plus-content)组织说明。核对装箱单后，在同一模块标明「同一顶帽子翻面展示，每件含一顶」 | 图文让人误以为两顶一起发货，或文字缩小后读不清 |

### 给设计师的两行标签和一条检查办法

```text
A / 均码 / 藏蓝与沙色双面
B / 均码 / 藏蓝与橄榄绿双面
```

两行共用的要求可以这样写。

> 每张图只放一顶帽子，藏蓝面朝外。按实拍翻起前侧一段帽檐，露出这款的反面颜色。两张图保持同一角度，不加第二顶帽子。

**先遮住标签，请同事从两张小图中找出沙色款。** 分不清就改用反面朝外的实拍，再试一次。能选出来后，恢复标签，对照实物查沙色是否确实配给 A。若图像准确、标签挂反，修正对应关系即可。把通过依据记到[逐图审查表](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.csv)。

这项检查只验证选款信息是否清楚。两面都能戴需要实物与商品说明支持。商家还要核对件数、渠道图片要求并自行上传。

Mavowow 发布 · 资料核对 2026-12-23 · AI 辅助编写。已核对三个入口的公开说明。帽款、标签和遮挡检查是演练示例，未生成图片或开展买家测试。

## English

**Use SKU batch images for the variant picker and show the color that distinguishes the two hats. Use Product image set for different views of one hat. Use A+ content images to explain how many hats ship when shoppers see both sides.** If two existing photos already make the choice clear, try them in the picker first.

### Two accurate photos can still leave shoppers guessing

Suppose a shop sells two one-size reversible bucket hats, one hat per order. Both have a navy side. Hat A reverses to sand and hat B to olive green. If both thumbnails show only navy, shoppers have little to go on even when each photo is accurate.

Match each sample to its SKU. Photograph each side and take a close-up showing the turned-up brim. Use only photos you have permission to use. If you have just the navy views, photograph the reverse sides first. A color name cannot establish the actual shade or where the stitching runs.

### Choose the tool by the shopper’s question

| Shopper’s question | What to do in Mavowow | When to send it back |
| --- | --- | --- |
| Which thumbnail do I click for sand? | In [SKU batch images](https://mavowow.com/en/ai-ecommerce/sku-batch?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_reversible-hat), enter one complete label per variant for sale. Each label corresponds to one image. Use the same angle for both and show each reverse color. | At the actual picker size, both hats look entirely navy. |
| How does A look the other way round? | In [Product image set](https://mavowow.com/en/ai-ecommerce/product-suite), use 1–5 photos of A alone. Choose a primary photo with accurate color and a complete outline. Plan a full view and a brim detail. Include a real photo with the sand side out. | Olive green from B appears on A’s brim, or the fold hides the stitching you need to check. |
| I see two views. How many hats will I get? | Use [A+ content images](https://mavowow.com/en/ai-ecommerce/a-plus-content) to explain the views. Check the packing list, then label both views in one module with “Same hat shown both ways. One hat included.” | The layout suggests a two-pack, or the caption is hard to read at display size. |

### Two labels and a quick test for the designer

```text
A / one size / reversible navy and sand
B / one size / reversible navy and olive green
```

Try these shared instructions for both rows.

> Show one hat in each image with the navy side out. Turn up a section of the front brim as shown in the photo to reveal that variant’s reverse color. Keep the camera angle consistent. Leave out any second hat.

**Hide the labels and ask a colleague to pick the sand variant from the two thumbnails.** If the choice is unclear, try photos with the reverse sides facing out and repeat the test. Once the choice is clear, restore the labels and verify against the samples that sand is assigned to A. If the images are accurate but the labels are swapped, correct the mapping. Record the evidence in the [image review sheet](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.en.csv).

This exercise checks only whether the choice is clear. Confirm that the hat can be worn both ways against the sample and product documentation. The merchant still checks the quantity and channel requirements and uploads the images.

Published by Mavowow · Sources checked 2026-12-23 · Written with AI assistance. We reviewed the public instructions for all three tools. The hats, labels and hidden-label exercise are illustrative. We did not generate images or run a shopper study.
