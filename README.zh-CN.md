# 卡塞尔学院 PCB 校园卡

将《龙族》世界中的卡塞尔学院虚构身份凭证，做成一张双面黑金 PCB 艺术收藏卡。

[English](README.md) · [制造规格](#制造规格) · [工程下载](#工程下载) · [PCB Art Studio](#pcb-art-studio)

![以公开版 Gerber 制作的卡塞尔学院黑金校园卡双面封面](images/cover.jpg)

## 正面与背面

| 正面 · 卡塞尔学院身份卡 | 背面 · 龙与学院 |
| :---: | :---: |
| [![世界树徽章与虚构学员资料](images/front.png)](images/front.png) | [![龙族线稿、拉丁文校训与哥特式建筑](images/back.png)](images/back.png) |

点击任一面查看 1800 × 1160 高清预览。背面按实际翻面后的阅读方向呈现。图片均取自公开版 Gerber 渲染，配色用于示意工艺效果。

## 设计

**世界树**徽章与虚构身份 **RILEY MORGAN / CC-0001** 组成正面的学院凭证。背面的龙形线稿掠过哥特式学院建筑，中央是拉丁文校训 **PER ASPERA AD ASTRA**。双面铜箔与对应阻焊开窗共同定义沉金图案，以黑色阻焊衬托。作品仅作装饰，无电路功能。

[![世界树、龙族线稿及沉金开窗局部](images/details.jpg)](images/details.jpg)

## 制造规格

| 项目 | 公开版设计目标 |
| --- | --- |
| 板框 | 85.6 × 54.0 mm，R3.18 圆角 |
| 叠层 | 双层 FR-4，目标板厚 1.0 mm，外层铜厚 1 oz |
| 表面工艺 | 双面黑色阻焊与 ENIG 沉金 |
| 实体结构 | 无元器件、电气网络、过孔、槽孔及钻孔 |

先将可编辑 SVG 的文字转曲，再把艺术轮廓转换为毫米坐标的多边形。嘉立创 EDA 专业版脱敏工程以铜箔填充和对应的阻焊开窗保存这些图案。工程附带的转换工具输出四层图案及圆角板框。

## 制造验收

私人原始打样板、脱敏公开版与本次发布各自对应不同的制造证据。随附 Gerber 来自脱敏公开工程。嘉立创 EDA 专业版 V4.1.78 原生严格 DRC 已通过。原生对照导出少一个背面阻焊开窗，因此当前下载仍沿用既有的公开转换版 Gerber。详见[本次复核及投产前待确认事项](docs/Manufacturing_Notes.md)。

## 工程下载

| 文件 | 使用方式 |
| --- | --- |
| [嘉立创 EDA 专业版源工程 ZIP](eda/project/EasyEDA_Editable_Source.zip) | 解压到独立目录，保留归档路径，用专业版打开与 PCB 文件夹相邻的 EPRJ3。参见[恢复说明](eda/README.md)。 |
| [公开版 Gerber ZIP](gerber/Cassell_College_PCB_Card_Gerber.zip) | 在 CAM 中载入四层图案并选择 GKO 板框。 |
| [SHA-256 校验](SHA256SUMS) · [版本记录](CHANGELOG.md) | 校验发布文件及查询版本变更。 |

## 目录

| 位置 | 内容 |
| --- | --- |
| [assets/](assets/) · [design/](design/) | 矢量母题、可编辑和转曲稿、虚构卡面资料 |
| [eda/](eda/) · [scripts/](scripts/) | 原生工程归档、多边形输入、转换与恢复脚本 |
| [gerber/](gerber/) · [reports/](reports/) | 制造图层、Gerber 回读和此前公开版验收数据 |
| [images/](images/) · [docs/](docs/) | 作品展示图、制造说明与分享文案 |

## PCB Art Studio

| 关联作品 | |
| --- | --- |
| <a href="https://github.com/daiz95526-lang/rei-00-pcb-art"><img src="https://raw.githubusercontent.com/daiz95526-lang/rei-00-pcb-art/v1.1.0/assets/rei-00-social-preview.jpg" width="320" alt="REI-00 正面肖像与背面档案的 Gerber 渲染"></a> | **[REI-00 · The First Child](https://github.com/daiz95526-lang/rei-00-pcb-art)**<br>绫波丽肖像与 EVA-00 档案，以精细双面线稿、黑色阻焊、白色丝印及沉金构成。 |

## 权利说明

本项目是基于《龙族》的非官方、非商业同人作品，相关权利归各自权利人，未声称获得官方授权或背书。公开身份和分发范围见[隐私与权利说明](docs/Privacy_And_Rights.md)。
