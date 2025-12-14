# 🛡️ 基于YOLO的电动车进电梯/入户检测系统
> **目标识别、入户检测、安全报警、危险识别**  

> **项目获取地址：[https://mbd.pub/o/bread/YZWZmp1sZQ==](https://mbd.pub/o/bread/YZWZmp1sZQ==)**  
## 📖 背景 (Background)

随着电动自行车保有量的激增，电动车违规进入电梯引发的火灾事故频发，对居民生命财产安全构成严重威胁。传统的管理方式依赖人工劝阻，效率低下且存在监管盲区。

本项目设计并实现了一套**基于深度学习的电梯场景电动车智能检测系统**。系统以 **YOLO** 目标检测算法为核心，结合多线程实时流处理技术，实现了对电梯内电动车目标的毫秒级精准识别与自动声光报警，为消除“电动车上楼”安全隐患提供了有效的技术手段。

---
## 系统展示
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3f59c2b4012f474a9efaf8ccc099821c.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e888fcc8248542f9a84d6532a80141a1.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b32504e5d3724203a61231d77cd7534a.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7dc22f1016174208928e6288f71f10a6.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/dc3e8b45f3634b7fb7cce380a642345a.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/483e1fd6fdf7432d855afcd02c585b03.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2b26d77f24134d38a1e0bf890b55656d.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b23b378f49644a67978dffdd1cfbeb77.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3f87d2824afa475e989df4489ff4951c.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b90a1b6363da4e43b59adb9441918447.jpeg#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f5cd3a13b12941feb6b98fd5a916304d.jpeg#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8b18beae642748bcabcb3c02a59e02f5.jpeg#pic_center)

## 🏗️ 系统架构 (System Architecture)

本系统采用 B/S (Browser/Server) 架构设计，主要包含以下核心层级：

```mermaid
graph TD
    subgraph Data_Layer [数据采集层]
        A[USB/IP Camera] -->|RTSP Stream| B(Video Processor)
        A1[Video File] -->|Upload| B
        A2[Batch Images] -->|Load| B
    end

    subgraph AI_Core [核心算法层]
        B -->|Frame| C{YOLO Detection}
        C -->|Risk Found| D[Logic Unit]
        C -->|Safe| E[Pass]
        D -->|Confidence > 0.5| F[Trigger Alarm]
    end

    subgraph Service_Layer [业务逻辑层]
        F --> G[Visual Alert]
        F --> H[Audio Beep]
        F --> I[SQLite Logging]
    end

    subgraph UI_Layer [交互展示层]
        G --> J[Gradio WebUI]
        H --> J
        I --> K[Dashboard Analysis]
    end
    
    style Data_Layer fill:#e0f2fe,stroke:#0284c7
    style AI_Core fill:#fef3c7,stroke:#d97706
    style Service_Layer fill:#fee2e2,stroke:#dc2626
    style UI_Layer fill:#f0fdf4,stroke:#16a34a
```

1.  **数据采集层**：支持 USB/网络摄像头实时流、本地视频文件、静态图片等多源数据输入。
2.  **核心算法层**：
    *   **YOLOv8**：承担核心的目标检测任务，负责从复杂背景中提取电动车特征。
    *   **Logic Unit**：报警逻辑判断单元，通过置信度过滤与帧间平滑消除误报。
3.  **业务逻辑层**：
    *   **实时告警**：检测到目标时即时触发视觉警示与音频蜂鸣。
    *   **历史追溯**：使用 SQLite 数据库记录检测日志，生成可视化报表。
4.  **交互展示层**：基于 Gradio 构建的轻量化 WebUI，提供实时监控、批量分析、数据看板等交互功能。

---

## � 核心功能 (Core Features)

### 1. 🔍 多模态智能检测
- **实时监控 (Live Stream)**：<30ms 低延迟处理，通过 Mosaic 数据增强提升了小目标（如被遮挡的电动车）的检出率。
- **离线分析 (Batch/Video)**：支持对历史监控录像和海量图片进行批量排查，自动生成违规列表。

### 2. � 主动安全防御
- **视觉增强告警**：采用渐变红卡片与高亮边框，在视觉上强化风险提示。
- **声光双重联动**：检测到风险目标时，系统自动触发蜂鸣报警，实现“发现即阻断”。

### 3. 📊 数字化管理看板
- **态势感知**：实时统计今日违规次数、拦截率等关键 KPI。
- **数据归档**：所有违规记录自动入库，支持 CSV 格式导出，满足科研数据收集与物业管理需求。

---

## 💾 数据集与算法 (Dataset & Algorithm)

### 1. 数据集构建
本研究构建了专用的 **Elevator-Motorcycle Dataset**，采用 VOC PASCAL 格式进行管理：
- **数据来源**：真实电梯监控抓拍 + 互联网公开数据集清洗。
- **标注策略**：人工精细标注 (Human Labeled)，包含 3 类目标：`Person` (行人), `Bicycle` (自行车), `Motorcycle` (电动车/摩托车)。
- **负样本工程**：引入大量“空电梯”、“运货”等负样本场景，有效降低了误报率。

### 2. 算法优化
- **Input Head**：引入 HSV 变换增强对电梯内暖光/冷光环境的适应性。
- **Backbone**：使用 CSPDarknet 提取特征，平衡了检测速度与精度。
- **Inference**：通过 TensorRT/ONNX (可选) 加速推理，确保在边缘设备上的实时性。

---

## 💡 技术创新点 (Innovation)

1.  **轻量化部署**：系统经过剪枝与量化优化，可在普通 PC 或工控机上流畅运行，无需昂贵的服务器集群。
2.  **抗干扰设计**：针对电梯内镜面反射、拥挤遮挡等复杂工况进行了针对性训练。


---

## 🛠️ 安装与运行 (Installation)

### 部署流程 (Deployment Guide)

#### 1. 环境准备 (Environment)
确保部署机满足以下条件：
- **操作系**: Windows 10/11 (实测稳定) 或 Linux (需调整音频报警库)
- **Python**: 推荐使用 Anaconda 创建虚拟环境 `conda create -n ev_detect python=3.9`
- **CUDA**: 如需 GPU 加速，请安装 CUDA Toolkit 11.8+ 并验证 `nvidia-smi`

#### 2. 安装 (Installation)
```bash
cd Motorcycle

# 安装依赖
pip install -r requirements.txt
```

#### 3. 大模型部署 (LLaVA Integration) - 可选
本系统支持使用 LLaVA 进行语义分析。如需启用：

1. **安装 Ollama**: [官网下载](https://ollama.ai/) 并运行。
2. **下载模型**: 打开终端运行以下命令：
   ```bash
   ollama pull llava
   ```
3. **验证**: 确保 Ollama 服务在后台运行 (默认端口 11434)。

#### 4. 运行 (Execution)
```bash
python run_web_advanced.py
```
> **提示**: 首次运行会自动下载 YOLOv8n 权重文件，请保持网络连接。

#### 5. 访问 (Access)
- **本机访问**: 浏览器打开 `http://localhost:7860`
- **局域网访问**: 系统默认监听 `0.0.0.0`，同局域网设备通过 `http://[IP]:7860` 访问。

---

