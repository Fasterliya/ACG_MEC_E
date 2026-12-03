# SKR 库洛牌阶层 · 忠诚 / 影响力修正图标（PNG 素材包）

全部为 **RGBA 8bit 真彩 + Alpha** 的 PNG，无索引色、无有损压缩，Alpha 原样保留。

## 一、直接用（改图标本体）

| 文件 | 尺寸 | 用途 |
|---|---|---|
| `acg_mec_e_clow_card_loyalty_modifier.png` | 64×64 | 忠诚度修正图标（绿心） |
| `acg_mec_e_clow_card_influence_modifier.png` | 64×64 | 影响力修正图标（金色光环半身像） |

这两个文件名**就是** `common/estates_preload/ACG_MEC_E_SKR_clow_estate_preload.txt` 里已写好的 key：

```
estate_acg_mec_e_clow_card = {
	modifier_definition = { type = loyalty   key = acg_mec_e_clow_card_loyalty_modifier   ... }
	modifier_definition = { type = influence key = acg_mec_e_clow_card_influence_modifier ... }
}
```

引擎按「文件名 = 修正 key」自动去找贴图，不写 gfx 定义。放置路径：

```
gfx/interface/ideas_EU4/acg_mec_e_clow_card_loyalty_modifier.dds
gfx/interface/ideas_EU4/acg_mec_e_clow_card_influence_modifier.dds
```

PNG 转 DDS 要求：**64×64，带 Alpha**，DXT5（推荐，参考文件同款）或未压缩 ARGB8888 均可；
导出时把 mipmap 关掉也能读，但和参考文件一致的话就带上。

## 二、阶层底图（给 estates_icons.dds 用）

| 文件 | 尺寸 | 用途 |
|---|---|---|
| `skr_estate_64.png` | 64×64 | 原始阶层立绘（未处理） |
| `skr_estate_44.png` | 44×44 | 已缩好的阶层图标帧，直接拼进 estates_icons.dds |

只加图片还不够，阶层界面上要显示它需要两步：
1. 自己的 `gfx/interface/estates_icons.dds`（原版 15 帧 × 44px，把这张拼成第 16 帧）；
2. 覆盖 `interface/countryestatesview.gfx`，把 `GFX_estates_icons` 的 `noOfFrames = 16`。
   然后 `common/estates/ACG_MEC_E_SKR_estate.txt` 里 `icon = 16`（帧号从 1 数，看文件里 `icon = 12` 的写法对齐）。

## 三、可复用的徽章素材

| 文件 | 尺寸 | 说明 |
|---|---|---|
| `badge_loyalty.png` | 27×23 | 绿心徽章本体（含投影），已裁到 Alpha 边界 |
| `badge_influence.png` | 23×24 | 金色影响力徽章本体（含投影），已裁到 Alpha 边界 |

想给**别的** 64×64 图标也加这两个修正，直接把徽章按左上角对到 `(31,31)` / `(32,29)`
贴在 64×64 画布上即可——这两张用的就是原版全部阶层修正图标共用的标准位置与尺寸。

## 四、预览

- `preview_both_x6.png`：两张成品 6 倍放大
- `preview_compare.png`：左=成品，右=THE 埴轮参考图（对齐核对用）

## 五、制作口径

- 底图：`skr_estate_64.png` 等比缩到 52×52，贴到 64×64 画布 `(4,8)`（与参考图同样的「左立绘 + 右下角徽章」构图）。
- 徽章：从原版 `nobles_loyalty_modifier.dds` / `nobles_influence_modifier.dds` 里把压在原阶层图上的浮层抠出来——
  原版所有阶层的修正图标共用同一套徽章素材、同一坐标（绿心 33..54 × 31..51，光环 33..54 × 29..53），
  抠图时按「与底图的色差」做遮罩，所以徽章边缘的柔和投影是原样的。
- 透明边缘一律按预乘 Alpha 缩放，不会出现白边/黑边。
