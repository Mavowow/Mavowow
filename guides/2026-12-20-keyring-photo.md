# [mavowow.com](https://mavowow.com) · 在线修商品图，去掉便签该选消除、重绘还是抠图？ / Which tool should remove a sticky note from a keyring photo?

## 简体中文

**想让便签下方露出桌面，选智能消除。要在原处换个道具，选局部重绘。只交付能放进不同海报的钥匙圈，选智能抠图。** 选入口前，先问接图的人「便签原来占的那块地方，最后应该看到什么？」

### 同一张实拍，三种交付要求

假设一张有权使用的俯拍照片里，银色钥匙圈平放在浅木桌上，连着一枚蓝色星形吊坠。右侧有张黄色便签，和钥匙圈之间隔着一小段桌面。按交付要求选下表中的一行即可。

| 要交的文件 | Mavowow 在线入口与操作 | 退回条件 |
|---|---|---|
| 保留木桌的干净商品照 | 用[智能消除](https://mavowow.com/zh/ai-tools/object-remover?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_keyring-photo)涂选便签和它的投影，避开钥匙圈贴着桌面的阴影。应用选区后核对范围，再点「开始消除」。 | 原处还有方形暗斑，或木纹在选区边缘突然断开。 |
| 把便签换成一段红丝带的布景照 | 在[局部重绘](https://mavowow.com/zh/ai-tools/local-repaint)涂选便签及需要改变的投影。在「修改要求」填入下方示例。 | 丝带穿进了钥匙圈，像是随商品附送的挂绳。 |
| 只有钥匙圈和吊坠的透明 PNG | 在[智能抠图](https://mavowow.com/zh/ai-tools/remove-background)选「指定主体」，在「保留主体」中写「只保留左侧银色钥匙圈和一枚蓝色星形吊坠，去掉桌面和便签」。 | 圈内残留木纹，或连接吊坠的细环断开。 |

**重绘示例**

> 把右侧黄便签换成一小段平放的红丝带，光从左上方照入。丝带和银圈之间留出一条可见的木桌面。保留蓝色星形吊坠。

### 验收时，先看圈内

把原图与结果并排放大。**前两种成图的圈内应该看见木纹，透明素材的圈内应该透出下层画布。** 将 PNG 分别放在深色和浅色画布上，观察圈内是否随底色变化，再沿着金属边缘找白边。若有白边，可换用主体和背景反差更清楚的原片，或在设计工具里修边。

如果便签实际盖住了连接扣，先移开便签补拍。补出来的轮廓无法证明扣件的真实结构。在[审图表](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.csv)里注明要交的文件类型，把圈内应显示的内容写入「通过条件」。

Mavowow 发布 · 2026-12-20 核对三个工具的公开说明 · AI 辅助编写。钥匙圈为假设案例，未上传照片、执行修图或检查实际输出文件。

## English

**Use Object remover if you want bare wood where the note was. Choose Local repaint to put a new prop there. Choose Background remover for a keyring you can place on different posters.** Ask the designer what should appear in the space the note occupies before choosing a tool.

### One photo, three possible deliverables

Suppose you have permission to use an overhead photo of a silver keyring with one blue star charm on a pale wooden desk. A yellow sticky note sits to the right, with a narrow strip of desk between the note and the ring. Pick the row that matches the brief.

| Deliverable | Where to start in Mavowow | When to send it back |
|---|---|---|
| A clean product photo on the original desk | In [Object remover](https://mavowow.com/en/ai-tools/object-remover?utm_source=github&utm_medium=referral&utm_campaign=developer_resources&utm_content=profile_keyring-photo), brush over the note and its shadow. Keep the contact shadow under the keyring. Apply the selection, check its extent and choose Start removal. | A dark square remains or the wood grain breaks at the edge of the selection. |
| A styled shot with a red ribbon in place of the note | In [Local repaint](https://mavowow.com/en/ai-tools/local-repaint), select the note and any shadow that needs to change. Enter the example below under Edit instructions. | The ribbon threads through the ring and looks like an included strap. |
| A transparent PNG of the keyring and charm alone | In [Background remover](https://mavowow.com/en/ai-tools/remove-background), choose Specify subject. Under Subject to keep, enter “Keep only the silver keyring on the left and its one blue star charm. Remove the desk and the note.” | Wood grain remains inside the ring or the small connecting loop is broken. |

**Sample repaint instructions**

> Replace the yellow note on the right with a short red ribbon lying flat. Light it from the upper left. Leave a visible strip of wood between the ribbon and the silver ring. Keep the blue star charm.

### Start the review inside the ring

Zoom in with the original and the result side by side. **The first two shots should show wood grain inside the ring. The cutout should show the canvas underneath.** Place the PNG on dark and light canvases in turn. Watch whether the opening changes color with the canvas, then check the metal edges for a white fringe. If one remains, try a source photo with stronger separation or refine the edge in a design tool.

If the note actually covers the clasp, remove it and reshoot. A reconstructed outline cannot establish how the clasp is made. Record the deliverable type in the [review sheet](https://github.com/Mavowow/ecommerce-image-playbook/blob/main/review.en.csv) and specify what should show inside the ring under Acceptance criteria.

Published by Mavowow · Public instructions for all three tools checked on 2026-12-20 · Written with AI assistance. The keyring is a hypothetical example. We did not upload or edit photos or inspect output files.
