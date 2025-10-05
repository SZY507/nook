
# docvideoqa

DocVideoQA 数据集-> DV-LLaMA 模型

## 数据集来源

- **SlideSpeech 数据集**  
  - 选取以英文为主、主要包含幻灯片的视频
  - 数据处理：（都是用的slidespeech的方法）
    - **视觉**：
      - 标注视频中每张幻灯片的时间戳
      - 利用 **MMOCR** 工具包中的 **TD** 和 **OCR** 模型提取每张幻灯片的文本
      - 恢复文本的正确阅读顺序（OCR 提取顺序是乱的）
    - **音频**：
      - 使用 **Whisper** + 人工校正，将视频音频转录为高置信度文本

- **SlidesLive 视频**  
  - 用于录制、同步和发布学术报告视频
  - 可以作为视频音频理解的很好的数据来源

## 数据集特点

- 每个子视频包含 **1-3 张幻灯片**，平均约 **35 秒**
- **问题类型**：
  1. 信息提取
  2. 内容理解
  3. 时间意识
- **标注方式**：
  - gpt和人工标注
  - 人工时尤其关注视频中 OCR 无法捕捉的视觉内容，如图像和表格

## DV-LLaMA 模型训练流程

### 模型组件

- **语言模型**：LLaMA-2-7B
- **视觉编码器**：BLIP-2 中预训练视觉组件
- **音频编码器**：ImageBind
- **Q-Former**：用于压缩与投影视觉/音频 token

### 训练阶段

1. **阶段一：分别训练视觉 & 音频投影**
   - 冻结视觉和音频编码器
   - 训练各自的 Q-Former（就是Visual Projection / Audio Projection）
   - 将生成的 token 与文本 token 结合，输入冻结的大语言模型

2. **阶段二：对比学习对齐训练**
   - 类似 **CLIP** 的对比学习
   - 训练 Q-Former 自身对齐视觉与音频特征

3. **阶段三：固定前两阶段，训练 Q-Former + LLM**
   - 使用 LoRA 微调 LLM

### 训练设置

- GPU：4 × NVIDIA Tesla A800（80 GB 显存）
- 全局批量大小：2,048
- 学习率：2e-5
- 微调轮次：最多 3 轮次
- 无超参数调参
### 实验结果
-  将每个阶段训练后的结果都列出，验证每阶段的训练有效性（正确率递增：其他模型 < 第一阶段 < 第二阶段 < 第三阶段）

## SlideSpeech 数据集类别统计

| 类别          | 视频数 |
|---------------|--------|
| agriculture   | 67     |
| animation     | 192    |
| cs            | 435    |
| english       | 20     |
| history       | 310    |
| life          | 43     |
| music         | 87     |
| musical       | 23     |
| other         | 260    |
| parenting     | 107    |
| talent        | 7      |
| travel        | 108    |

DocVideoQA 数据集未开源，仅提供数据来源

下面是slidespeech的视频举例，
<img width="1153" height="650" alt="image" src="https://github.com/user-attachments/assets/91036f71-d8f6-472d-ae85-6032b9ac1860" />

###总结：
- 本文更关注新模型和dateset的建设，在benchmark设定较为普通（通过累计相似度大于固定阈值的答案个数最后比较正确率）
