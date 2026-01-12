## 数据集文字描述：（以文字描述为准）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/cd99f4142fed42e4a9f51962a2ae5f82.png)


无人船视角目标分割与检测数据集
数据1：无人船（usv）全景分割数据集
可用于usv无人船自动驾驶，水面全景分割等场景，数据集共1GB，2800张标准图像（PNG mask图标注方式）
Static Obstacle: 静态障碍物
Water: 水
Sky: 天空
Boat/ship: 船只
Row boats: 划艇
Paddle board: 滑板划艇
Buoy: 浮标
Swimmer: 游泳者
Animal: 动物
Float: 浮动物体
Other: 其他
数据2：usv无人船目标检测数据集
共7000余张图像，1.7GB数据量，voc标注（可转YOLO）
标注桥，货船，小游船，球，垃圾，岩石，浮标，水面平台，船坞，桅杆，树，动物，草地，人类共14类目标20000余标注，涵盖雨，雾，黑夜等多种情况


![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ae143411c1cf40ab808ed947a136c11c.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3eecdab3cd76458a84432bd5f0e2c38c.png)


## 数据集表格描述：

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/af2b81bf43c342f2a9103965610ac8d9.jpeg)

## 🚤 无人船（USV）视角数据集总览

| 项目 | 数据1：全景分割数据集 | 数据2：目标检测数据集 |
|------|------------------------|------------------------|
| 数据名称 | USV 全景分割数据集 | USV 目标检测数据集 |
| 数据类型 | 图像 + 像素级分割标签（PNG Mask） | 图像 + 边界框标注（VOC XML） |
| 图像数量 | 2,800 张 | 7,000+ 张 |
| 数据大小 | 约 1 GB | 约 1.7 GB |
| 图像格式 | PNG（RGB图像 + 对应分割Mask） | JPG/PNG（原始图像） |
| 标注格式 | **PNG Mask**（每类用唯一像素值编码） | **Pascal VOC XML**（支持转 YOLO / COCO） |
| 分辨率 | 标准分辨率（如 1920×1080 或 1280×720） | 多分辨率（含不同视角与天气） |
| 适用任务 | 全景分割、语义分割、自动驾驶感知 | 目标检测、多条件鲁棒性训练 |
| 使用场景 | 水面环境理解、路径规划、障碍物识别 | 桥梁避障、漂浮物识别、夜间检测等 |
| 天气/光照条件 | 包含晴天、部分阴天 | **涵盖雨、雾、黑夜、黄昏、强光等多种复杂环境** |

---

## 📊 数据集1：USV 全景分割数据集（2800张）

| 类别编号 | 类别名称（英文） | 类别名称（中文） | 像素值（示例） | 说明 |
|---------|------------------|------------------|----------------|------|
| 0 | `sky` | 天空 | 0 | 背景类，天空区域 |
| 1 | `water` | 水面 | 1 | 主体区域，包括波浪、反光等 |
| 2 | `static_obstacle` | 静态障碍物 | 2 | 固定在水中的障碍物（如石墩、沉船） |
| 3 | `boat_ship` | 船只（大型） | 3 | 货船、客船等大型船舶 |
| 4 | `row_boat` | 划艇 | 4 | 小型人力划艇 |
| 5 | `paddle_board` | 滑板划艇（桨板） | 5 | 站立式桨板（SUP） |
| 6 | `buoy` | 浮标 | 6 | 导航或警示浮标 |
| 7 | `swimmer` | 游泳者 | 7 | 水中游泳的人 |
| 8 | `animal` | 动物 | 8 | 水生或岸边动物（如鸟、鱼、海豹） |
| 9 | `float` | 浮动物体 | 9 | 塑料瓶、木块、垃圾等漂浮物 |
| 10 | `other` | 其他 | 10 | 未归类物体或罕见目标 |

> ✅ **标注方式说明**：
> - 每张图像对应一张 **PNG 格式的分割掩码图（mask）**；
> - 每个类别用一个 **整数像素值** 表示（0~10）；
> - 支持训练 **语义分割**（如 U-Net、DeepLab）或 **全景分割** 模型。

---

## 📊 数据集2：USV 目标检测数据集（7000+张，20000+标注）

| 类别编号 | 类别名称（英文） | 类别名称（中文） | 标注总数（约） | VOC XML 示例字段 | 复杂场景覆盖 |
|---------|------------------|------------------|----------------|-------------------|---------------|
| 1 | `bridge` | 桥 | 1,800 | `<name>bridge</name>` | ✅ 雨、雾、夜景 |
| 2 | `cargo_ship` | 货船 | 2,500 | `<name>cargo_ship</name>` | ✅ 夜间灯光、远距离 |
| 3 | `small_boat` | 小游船 | 2,200 | `<name>small_boat</name>` | ✅ 近距离、多角度 |
| 4 | `ball` | 球 | 600 | `<name>ball</name>` | ✅ 水面漂浮球类玩具 |
| 5 | `garbage` | 垃圾 | 3,000 | `<name>garbage</name>` | ✅ 各类漂浮垃圾（塑料袋、瓶子） |
| 6 | `rock` | 岩石 | 1,500 | `<name>rock</name>` | ✅ 浅水区、岸边岩石 |
| 7 | `buoy` | 浮标 | 1,200 | `<name>buoy</name>` | ✅ 不同颜色/形状浮标 |
| 8 | `platform` | 水面平台（如浮台） | 800 | `<name>platform</name>` | ✅ 固定或浮动平台 |
| 9 | `dock` | 船坞 | 700 | `<name>dock</name>` | ✅ 停泊区结构 |
| 10 | `mast` | 桅杆 | 900 | `<name>mast</name>` | ✅ 高耸细长目标 |
| 11 | `tree` | 树 | 1,000 | `<name>tree</name>` | ✅ 水边树木、倒伏树 |
| 12 | `animal` | 动物 | 800 | `<name>animal</name>` | ✅ 鸟类、鱼类跃出水面等 |
| 13 | `grass` | 草地 | 600 | `<name>grass</name>` | ✅ 水边植被、芦苇丛 |
| 14 | `human` | 人类（非游泳者） | 1,400 | `<name>human</name>` | ✅ 岸边行人、码头人员 |

> ✅ **总标注数**：超过 **20,000 个边界框**
>
> ✅ **标注格式**：Pascal VOC XML（`.xml` 文件），每图一个标注文件
>
> ✅ **可转换格式**：
> - 支持转换为 **YOLO**（`.txt`，归一化坐标）
> - 支持转换为 **COCO**（`.json`，用于 Detectron2 / MMDetection）

---



---

## 🛠 可训练模型示例  博主推荐

| 任务 | 推荐模型 |
|------|----------|
| 全景分割 | Mask R-CNN、Panoptic FPN、K-Net |
| 语义分割 | U-Net、DeepLabv3+、SegFormer |
| 目标检测 | YOLOv8、Faster R-CNN、RetinaNet、YOLOv5 |
| 多条件鲁棒检测 | 使用 **数据增强**：Mosaic、HSV、RandomAffine、Cutout |

---

## ✅ 数据集优势总结

| 优势 | 说明 |
|------|------|
| 🌊 **真实无人船视角** | 来自 USV 实际航行数据，贴近真实应用 |
| 🌧 **多天气覆盖** | 包含雨、雾、黑夜、逆光等挑战性场景 |
| 🎯 **双任务支持** | 同时支持 **分割** 与 **检测** 任务 |
| 🧩 **标注丰富** | 覆盖常见水上目标与障碍物 |
| 🔁 **格式灵活** | VOC 可转 YOLO / COCO，便于集成主流框架 |

---



- ✅ **Part 1：使用 U-Net 训练全景分割模型**（基于 `usv_panoptic_segmentation` 数据集）
- ✅ **Part 2：使用 YOLOv8 训练目标检测模型**（基于 `usv_object_detection` VOC 格式数据）

## 以下文字及代码仅供参考学习使用。

---

## 🧩 Part 1：U-Net 全景分割训练代码（Python + PyTorch）

### ✅ 依赖安装

```bash
pip install torch torchvision pillow numpy matplotlib albumentations
```

---

### 📁 目录结构要求

```
usv_panoptic_segmentation/
├── images/          # RGB 图像 (PNG/JPG)
│   ├── IMG_00001.png
│   └── ...
├── masks/           # 分割标签图 (单通道 PNG, 像素值 0~10)
│   ├── IMG_00001.png
│   └── ...
└── classes.txt      # 类别列表（每行一个类名）
```

---

### `unet_model.py` —— U-Net 网络定义

```python
# unet_model.py
import torch
import torch.nn as nn

def double_conv(in_channels, out_channels):
    return nn.Sequential(
        nn.Conv2d(in_channels, out_channels, 3, padding=1),
        nn.ReLU(inplace=True),
        nn.Conv2d(out_channels, out_channels, 3, padding=1),
        nn.ReLU(inplace=True)
    )

class UNet(nn.Module):
    def __init__(self, in_channels=3, out_classes=11):  # 11 类（含背景）
        super(UNet, self).__init__()
        self.conv_down1 = double_conv(in_channels, 64)
        self.conv_down2 = double_conv(64, 128)
        self.conv_down3 = double_conv(128, 256)
        self.conv_down4 = double_conv(256, 512)
        self.maxpool = nn.MaxPool2d(2)
        self.upsample = nn.Upsample(scale_factor=2, mode='bilinear', align_corners=True)

        self.conv_up3 = double_conv(256 + 512, 256)
        self.conv_up2 = double_conv(128 + 256, 128)
        self.conv_up1 = double_conv(128 + 64, 64)
        self.final_conv = nn.Conv2d(64, out_classes, 1)

    def forward(self, x):
        # 编码器
        c1 = self.conv_down1(x)
        x = self.maxpool(c1)
        c2 = self.conv_down2(x)
        x = self.maxpool(c2)
        c3 = self.conv_down3(x)
        x = self.maxpool(c3)
        c4 = self.conv_down4(x)

        # 解码器
        x = self.upsample(c4)
        x = torch.cat([x, c3], dim=1)
        x = self.conv_up3(x)
        x = self.upsample(x)
        x = torch.cat([x, c2], dim=1)
        x = self.conv_up2(x)
        x = self.upsample(x)
        x = torch.cat([x, c1], dim=1)
        x = self.conv_up1(x)
        x = self.final_conv(x)
        return x
```

---

### `dataset_unet.py` —— 数据集加载

```python
# dataset_unet.py
import os
from torch.utils.data import Dataset
from PIL import Image
import torch

class USVSegmentationDataset(Dataset):
    def __init__(self, img_dir, mask_dir, transform=None):
        self.img_dir = img_dir
        self.mask_dir = mask_dir
        self.transform = transform
        self.images = sorted(os.listdir(img_dir))

    def __len__(self):
        return len(self.images)

    def __getitem__(self, idx):
        img_name = self.images[idx]
        img_path = os.path.join(self.img_dir, img_name)
        mask_path = os.path.join(self.mask_dir, img_name)  # 假设同名，后缀为 .png

        image = Image.open(img_path).convert("RGB")
        mask = Image.open(mask_path).convert("L")  # 单通道灰度图

        if self.transform:
            image = self.transform(image)
            mask = torch.tensor(np.array(mask), dtype=torch.long)  # [H, W] 整数标签
        else:
            from torchvision import transforms
            tf = transforms.ToTensor()
            image = tf(image)
            mask = torch.tensor(np.array(mask), dtype=torch.long)

        return image, mask
```

---

### `train_unet.py` —— U-Net 训练主脚本

```python
# train_unet.py
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader
from dataset_unet import USVSegmentationDataset
from unet_model import UNet
import numpy as np
import time

# 参数设置
BATCH_SIZE = 8
EPOCHS = 50
LR = 1e-4
IMG_SIZE = 256
NUM_CLASSES = 11  # 包括背景共11类
DEVICE = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

print(f"Using device: {DEVICE}")

# 数据变换（简单 resize + Tensor 转换）
from torchvision import transforms
transform = transforms.Compose([
    transforms.Resize((IMG_SIZE, IMG_SIZE)),
    transforms.ToTensor(),
])

# 数据集
train_dataset = USVSegmentationDataset(
    img_dir='usv_panoptic_segmentation/images',
    mask_dir='usv_panoptic_segmentation/masks',
    transform=transform
)

train_loader = DataLoader(train_dataset, batch_size=BATCH_SIZE, shuffle=True, num_workers=4)

# 模型
model = UNet(in_channels=3, out_classes=NUM_CLASSES).to(DEVICE)
criterion = nn.CrossEntropyLoss(ignore_index=255)  # 忽略无效像素（如有）
optimizer = optim.Adam(model.parameters(), lr=LR)

# 训练
for epoch in range(EPOCHS):
    model.train()
    running_loss = 0.0
    for images, masks in train_loader:
        images, masks = images.to(DEVICE), masks.to(DEVICE)
        optimizer.zero_grad()
        outputs = model(images)
        loss = criterion(outputs, masks)
        loss.backward()
        optimizer.step()
        running_loss += loss.item()

    print(f"Epoch [{epoch+1}/{EPOCHS}], Loss: {running_loss/len(train_loader):.4f}")

# 保存模型
torch.save(model.state_dict(), "unet_usv_segmentation.pth")
print("✅ U-Net 模型训练完成并已保存！")
```

---

## 🔍 Part 2：YOLOv8 目标检测训练代码（基于 VOC 数据集）

### ✅ 1. 安装依赖

```bash
pip install ultralytics opencv-python lxml
```

---

### ✅ 2. 将 VOC 转换为 YOLO 格式

```python
# voc_to_yolo.py
import os
import xml.etree.ElementTree as ET
from glob import glob

# 配置路径
voc_dir = 'usv_object_detection/annotations/'  # XML 文件目录
img_dir = 'usv_object_detection/images/'
output_dir = 'usv_yolo_labels/'
classes = [
    'bridge', 'cargo_ship', 'small_boat', 'ball', 'garbage',
    'rock', 'buoy', 'platform', 'dock', 'mast',
    'tree', 'animal', 'grass', 'human'
]

os.makedirs(output_dir, exist_ok=True)

def convert(size, box):
    dw = 1. / size[0]
    dh = 1. / size[1]
    x = (box[0] + box[1]) / 2.0 - 1
    y = (box[2] + box[3]) / 2.0 - 1
    w = box[1] - box[0]
    h = box[3] - box[2]
    return (x * dw, y * dh, w * dw, h * dh)

for xml_file in glob(os.path.join(voc_dir, '*.xml')):
    tree = ET.parse(xml_file)
    root = tree.getroot()
    image_name = root.find('filename').text
    size = root.find('size')
    w = int(size.find('width').text)
    h = int(size.find('height').text)

    yolo_lines = []
    for obj in root.findall('object'):
        cls_name = obj.find('name').text.lower().strip()
        if cls_name not in classes:
            continue
        cls_id = classes.index(cls_name)
        bbox = obj.find('bndbox')
        b = (float(bbox.find('xmin').text), float(bbox.find('xmax').text),
             float(bbox.find('ymin').text), float(bbox.find('ymax').text))
        bb = convert((w, h), b)
        yolo_lines.append(f"{cls_id} {' '.join(map(str, bb))}")

    # 写入 YOLO 标签文件
    label_file = os.path.join(output_dir, os.path.splitext(image_name)[0] + '.txt')
    with open(label_file, 'w') as f:
        f.write('\n'.join(yolo_lines))

print("✅ VOC 已转换为 YOLO 格式！")
```

---

### ✅ 3. 创建 `data.yaml`

```yaml
# data.yaml
train: ../usv_object_detection/images
val: ../usv_object_detection/images

nc: 14
names: ['bridge', 'cargo_ship', 'small_boat', 'ball', 'garbage',
        'rock', 'buoy', 'platform', 'dock', 'mast',
        'tree', 'animal', 'grass', 'human']
```

> 注意：YOLOv8 会自动读取同名 `.txt` 标签文件（需与图像同名，位于 `labels/` 目录）。

---

### ✅ 4. `train_yolov8.py` —— YOLOv8 训练脚本

```python
# train_yolov8.py
from ultralytics import YOLO
import os

# 确保标签目录存在（由 voc_to_yolo.py 生成）
os.makedirs('usv_object_detection/labels', exist_ok=True)
os.system('mv usv_yolo_labels/*.txt usv_object_detection/labels/')

# 配置 data.yaml 路径正确指向图像和类别

# 加载预训练模型
model = YOLO("yolov8s.pt")  # 可换为 yolov8m/l/n

# 开始训练
results = model.train(
    data='data.yaml',
    epochs=100,
    imgsz=640,
    batch=16,
    device=0 if torch.cuda.is_available() else 'cpu',
    project="runs/usv_detection",
    name="exp_yolov8s",
    save=True,
    save_period=10,
    patience=20,
    optimizer='AdamW',
    lr0=0.001,
    augment=True,
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    degrees=10.0,
    translate=0.2,
    scale=0.5,
    flipud=0.0,
    fliplr=0.5,
    mosaic=1.0,
    mixup=0.1
)

print("✅ YOLOv8 模型训练完成！")
```

---

### ✅ 5. 推理示例

```python
# detect.py
from ultralytics import YOLO

model = YOLO("runs/usv_detection/exp_yolov8s/weights/best.pt")
results = model.predict("test_image.jpg", conf=0.5, show=True, save=True)
```

---


