# 基于 FPGA 的地库低照度双光融合与车牌识别系统

## 作品简介

本作品面向地下车库入口和停车场道闸等固定机位的低照度车牌采集场景。系统采用两块安路 HX1P35A 开发板，通过网线交换抓拍图像，在 FPGA 上完成低照度增强、图像配准与融合、车牌定位及字符识别，并通过 HDMI 显示图像与识别结果。演示时可切换查看同一次抓拍的可见光图和融合图，以及各自的识别结果。

## 主副板分工

| 板卡 | 主要功能 |
| --- | --- |
| 主板（SC500CS） | 采集可见光图像，进行低照度增强和车牌定位。抓拍后将可见光帧发送给副板，接收融合结果。主板使用定点 CNN 识别可见光图和融合图中的车牌，并通过 HDMI 叠加显示识别结果。 |
| 副板（SC520CS） | 采集灰度图并接收主板发来的可见光帧。基于标定得到的固定单应变换对齐两路图像，在 FPGA 上完成车牌区域的 TIF 双尺度融合，再将结果回传主板。 |

## 应用场景

- **地下车库入口、停车场道闸**。面向环境光较弱、车牌在固定抓拍位置短暂停留的场景。
- **低照度机器视觉实验**。在同一次抓拍中对比可见光图、融合图和对应的车牌识别结果。

当前演示在固定机位和静态车牌条件下，用副板摄像头的灰度图模拟近红外输入，验证双板通信、配准、融合和识别流程。真实近红外条件下的成像与识别效果仍需实测。

## 下载工程

- [主板工程 ZIP](https://github.com/James-cmd-lab/fpga-competition-public/releases/download/competition-submission/fpga-main-board-submission.zip)
- [副板工程 ZIP](https://github.com/James-cmd-lab/fpga-competition-public/releases/download/competition-submission/fpga-sub-board-submission.zip)

下载后解压即可查看工程文件。[发布页](https://github.com/James-cmd-lab/fpga-competition-public/releases/tag/competition-submission)提供附件大小和 SHA-256 校验值。
