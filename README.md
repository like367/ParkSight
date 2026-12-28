# ParkSight — 基于 Python 的停车场车位识别系统

ParkSight 是一个在电脑端运行的停车场车位占用识别系统，支持在浏览器中上传停车场照片并完成车位标定与识别。系统提供三种识别通路：

- **YOLO + 几何匹配**：默认方法，适用于固定斜视机位
- **俯拍车辆检测**：基于 VisDrone 权重，适合正俯视／高位画面
- **自训练分类器**：在 CNRPark 数据集上本机训练的 mAlexNet

演示使用公开的 CNRPark+EXT 真实画面，无需摄像头、传感器或道闸等额外硬件。

## 下载完整交付包

完整交付包以 GitHub Release 附件形式发布（约 487 MiB）：

- **发布页面**：https://github.com/like367/ParkSight/releases/tag/v1.0.0
- **附件文件**：`ParkSight_v1.0.0_Complete_Delivery.zip`（原文件名：`停车场车位识别系统_完整交付.zip`）
- **直接下载**：https://github.com/like367/ParkSight/releases/download/v1.0.0/ParkSight_v1.0.0_Complete_Delivery.zip
- **大小**：510,858,994 字节
- **SHA-256**：`994c938475503fee29de0ad15dfbd4661c95109a63a0adf14c053caeadaf8142`

解压后双击 `启动ParkSight.bat`，再访问 <http://127.0.0.1:5050/>（若浏览器未自动打开）。

## 交付包内容

| 内容 | 说明 |
| --- | --- |
| `parking_space_system/` | 可运行项目、源码、模型权重、测试与示例输出 |
| `parking_space_system_源码与演示.zip` | 源码与演示打包 |
| `基于Python的停车场车位识别系统_实习报告.docx / .pdf` | 62 页实习报告；docx 可编辑，pdf 用于直接查看和打印 |
| `开源项目调研.md`、`GitHub高质量项目补充调研.md` | 同类项目技术路线、热度与选型调研 |
| `自训练模型说明.md` | 自训练 mAlexNet 模型说明 |
| `测试图片/`、`测试图片预览.png`、`训练集样例预览.png` | 测试图片与训练集样例 |
| `parking_space_system/data/cnrpark_patches/` | CNRPark 训练小图共 12,584 张及标签清单 |
| `交付说明.md`、`先看这里.txt` | 使用说明与交付说明 |

## 使用要点

- 系统内置的 16 个车位布局仅适用于演示机位。上传其他机位照片时，点击文件名旁的 **“标定车位”**，为每个真实车位拖拽矩形框后点击“保存并识别”；否则页面会显示内置布局可能不适用的提示。
- 自定义车位布局仅在当前页面会话中保留，换照片或刷新后需要重新标定；目前仅支持矩形车位。
- 命令行可通过 `python cli.py detect --method aerial` 调用俯拍车辆检测通路。

## 说明

本仓库用于发布完整交付文件，源码与模型权重均位于 Release 附件压缩包中。详细使用方法见包内 `先看这里.txt` 与 `交付说明.md`。
