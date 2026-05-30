# B站字幕组件

## 基于 FunASR 构建的 B站 音频转字幕系统

能够快速下载 B站 视频音频，并自动转录为结构化字幕文件，支持 txt 和 srt 格式输出。

FunASR: https://github.com/modelscope/FunASR

## 效果展示

### 音频识别

![image](docs/1.jpg)

### 字幕生成

![image](docs/2.jpg)

## 使用方法

### ① 安装依赖

需要有 Python 3.10 及以上版本

```bash
conda create -n bilibili-subtitle python=3.10 -y
conda activate bilibili-subtitle
pip install -r requirements.txt
```

### ② 初始化配置

将 `.env.example` 重命名为 `.env`，修改相关配置信息

### ③ 运行服务

```bash
python main.py
```