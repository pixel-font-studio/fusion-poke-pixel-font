# 融合口袋像素字体 / Fusion Poke Pixel Font

[![License OFL](https://img.shields.io/badge/license-OFL--1.1-orange?style=flat-square)](LICENSE-OFL)
[![License MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE-MIT)
[![Releases](https://img.shields.io/github/v/release/pixel-font-studio/fusion-poke-pixel-font?style=flat-square)](https://github.com/pixel-font-studio/fusion-poke-pixel-font/releases)

这是一个为同人游戏 [「宝可梦无限融合 / Pokémon Infinite Fusion」](https://discord.gg/infinitefusion) 定制的字体项目。

设计上用于替换游戏的默认字体，以提供更好的显示效果。字符范围覆盖泛拉丁与泛中日韩文字，可用于游戏的大部分多语言场景。

本项目的构建程序修改自 [「缝合像素字体」](https://github.com/TakWolf/fusion-pixel-font) 项目，并以 [「无限融合2：丰缘 / Infinite Fusion 2: Hoenn」](https://github.com/infinitefusion/infinitefusion-hoenn-public) 作为适配目标。

由于衍生自「Fusion Pixel Font」字体，因此字体名中带有「Fusion」单词。这只是一个巧合，和游戏名中的「Fusion」没有直接关系。

> [!WARNING]
>
> 本项目不是 [Pokémon Infinite Fusion](https://discord.gg/infinitefusion) 的官方项目。
>
> 本项目仅接受字体相关的问题反馈。有关游戏相关的问题反馈，请在 [游戏官方社区](https://discord.gg/infinitefusion) 进行提交。

> [!WARNING]
>
> 本项目与「宝可梦」官方无任何关系。
>
> 字体全部字形均来自于设计师原创，或衍生自其它开源字体。
>
> 本仓库中亦不包含任何「宝可梦」著作权相关的素材。

> [!WARNING]
>
> 为了适配 [mkxp-z](https://github.com/mkxp-z/mkxp-z) 字体渲染相关的一些特殊行为，本字体参数做了一些特殊处理，所以可能无法正常用于普通项目。

## 字体变种

字体包含三个变种，与默认字体对应关系如下：

| 字体名称 | 对应的默认字体 | 栅格化字号 |
|---|---|---|
| Fusion Poke Pixel Normal | Power Green | 13px |
| Fusion Poke Pixel Narrow | Power Green Narrow | 13px |
| Fusion Poke Pixel Small | Power Green Small | 11px |

## 语言特定字形

目前支持以下语言特定字形版本。

| 版本 | 含义 | 说明 |
|---|---|---|
| latin | 拉丁文字环境 | 面向以拉丁文字为主的西文排版环境，标点符号的位置、宽度和间距采用西文排版习惯。 |
| zh-Hans | 简体中文 | 汉字字形主要参考国务院公布的 [《通用规范汉字表》](https://www.gov.cn/zwgk/2013-08/19/content_2469793.htm) 中的写法。 |
| zh-Hant | 繁体中文 | 汉字字形主要参考 [「传统印刷体」](https://zh.wikipedia.org/wiki/%E8%88%8A%E5%AD%97%E5%BD%A2) 的写法。 |
| zh-HK | 繁体中文（香港地区） | 汉字字形主要参考香港特区政府 [《香港電腦漢字參考字形》](https://www.ccli.gov.hk/doc/wgcliac2016-16a.pdf) 中的写法。 |
| zh-TW | 繁体中文（台湾地区） | 汉字字形主要参考台湾教育主管机关 [《常用國字標準字體表》](https://language.moe.gov.tw/material/info?m=9fe3ff5a-5a8c-4817-9e60-6337dd55a509) 中的写法。 |
| ja | 日语 | 汉字字形主要参考日本文化厅 [《常用漢字表》](https://www.bunka.go.jp/kokugo_nihongo/sisaku/joho/joho/kijun/naikaku/kanji/) 和 [《表外漢字字体表》](https://www.bunka.go.jp/kokugo_nihongo/sisaku/joho/joho/kakuki/22/tosin03/index.html) 中的写法。 |
| ko | 韩语 | 汉字字形主要参考 [KS X 1001](https://standard.go.kr/KSCI/standardIntro/getStandardSearchView.do?ksNo=KSX1001) 和 [KS X 1002](https://standard.go.kr/KSCI/standardIntro/getStandardSearchView.do?ksNo=KSX1002) 中的写法。 |

尽管如此，这仍然是一个基于补丁的字体解决方案。你不应该对语言特定字形抱有特别的期待。

## 使用方式

[点击此链接](https://github.com/pixel-font-studio/fusion-poke-pixel-font/releases) 下载最新版本。

解压后，将所有 `.ttf` 文件复制到 `游戏/Fonts/` 文件夹中。

使用文本编辑器打开 `游戏/Data/Scripts/007_Objects and windows/002_MessageConfig.rb`，找到并修改如下部分：

```ruby
module MessageConfig

    # Other configs...

    FONT_NAME               = "Fusion Poke Pixel Normal zh-Hans"
    FONT_SIZE               = 29
    NARROW_FONT_NAME        = "Fusion Poke Pixel Narrow zh-Hans"
    NARROW_FONT_SIZE        = 29
    SMALL_FONT_NAME         = "Fusion Poke Pixel Small zh-Hans"
    SMALL_FONT_SIZE         = 25

    # Other configs...

end
```

以上仅以简体中文作为示例。实际上，对于多语言支持，通常需要添加额外的逻辑来实现根据不同语言启用不同的字体，这里不做详细说明。

## 点对点栅格化计算公式

游戏的运行时在字体渲染部分存在一些特殊行为，需要特殊化处理才能正常显示。

根据游戏脚本 [scripts/001_Technical/001_MKXP_Compatibility.rb#L1](https://github.com/infinitefusion/scripts/blob/main/001_Technical/001_MKXP_Compatibility.rb#L1) 可知：

```ruby
# Using mkxp-z v2.2.0 - https://gitlab.com/mkxp-z/mkxp-z/-/releases/v2.2.0
```

游戏使用 [mkxp-z v2.2.0](https://github.com/mkxp-z/mkxp-z/tree/v2.2.0) 作为运行时。

该版本中，存在一处对字体的特殊处理，见 [src/display/font.cpp#L198-L201](https://github.com/mkxp-z/mkxp-z/blob/v2.2.0/src/display/font.cpp#L198-L201)：

```cpp
//  FIXME 0.9 is guesswork at this point
//  float gamma = (96.0/45.0)*(5.0/14.0)*(size-5);
//  font = TTF_OpenFontRW(ops, 1, gamma /** .90*/);
    font = TTF_OpenFontRW(ops, 1, size* 0.90f);
```

这意味着，所有加载的字体，其尺寸都会先乘以 0.9 再交给 SDL_ttf 进行栅格化。

这大概率是为了接近原版 RGSS/Windows GDI 的字体显示效果，但这是一个经验修正，并不是基于字体度量的精确换算。因此对于像素字体，需要额外反向补偿。

因此，为了让字体能够点对点栅格化显示，需要使用以下公式计算游戏中的字体字号，以抵消其缩放影响：

```text
游戏中设置的字号 = ceil(字体字号 * 显示倍数 / 0.9)
```

游戏中的字体目前以 2 倍显示，在使用本字体时，相关字号应该设置为：

```text
FONT_SIZE = ceil(13 * 2 / 0.9) = 29
SMALL_FONT_SIZE = ceil(11 * 2 / 0.9) = 25
```

## 程序依赖

- [Pixel Font Builder](https://github.com/TakWolf/pixel-font-builder)
- [Pixel Font Knife](https://github.com/TakWolf/pixel-font-knife)
- [FontTools](https://github.com/fonttools/fonttools)
- [unicodedata2](https://github.com/fonttools/unicodedata2)
- [Unidata Blocks](https://github.com/TakWolf/unidata-blocks)
- [PyYAML](https://github.com/yaml/pyyaml)
- [Pillow](https://github.com/python-pillow/Pillow)
- [HTTPX](https://github.com/encode/httpx)
- [tqdm](https://github.com/tqdm/tqdm)
- [Loguru](https://github.com/Delgan/loguru)
- [pytest](https://github.com/pytest-dev/pytest)

## 许可证

分为「字体」和「构建程序」两个部分。

### 字体

采用 [SIL Open Font License version 1.1](LICENSE-OFL) 授权。

上游字体许可证如下：

| 字体 | 许可证 | 备注 |
|---|---|---|
| [方舟像素字体 / Ark Pixel Font](https://github.com/TakWolf/ark-pixel-font) | [OFL-1.1](https://github.com/TakWolf/ark-pixel-font/blob/develop/LICENSE-OFL) | 提供 10、12 像素基础字形和参数 |
| [精品點陣體9×9 / BoutiqueBitmap9x9](https://github.com/scott0107000/BoutiqueBitmap9x9) | [OFL-1.1](https://github.com/scott0107000/BoutiqueBitmap9x9/blob/main/OFL.txt) | 提供 10 像素繁体中文汉字补充 |
| [俐方體11號／Cubic 11](https://github.com/ACh-K/Cubic-11) | [OFL-1.1](https://github.com/ACh-K/Cubic-11/blob/main/OFL.txt) | 提供 12 像素繁体中文汉字补充 |
| [Galmuri](https://github.com/quiple/galmuri) | [OFL-1.1](https://github.com/quiple/galmuri/blob/main/ofl.md) | 提供 10、12 像素朝鲜语相关字形 |

### 构建程序

采用 [MIT License](LICENSE-MIT) 授权。
