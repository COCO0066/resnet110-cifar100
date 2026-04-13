# ResNet-110 pretrained on CIFAR-100

## Model Description

ResNet-110 model pretrained on CIFAR-100 dataset (100 classes, 32x32 RGB images).

## Training Details

- **Architecture**: ResNet-110 (BasicBlock, [18, 18, 18])
- **Parameters**: 1.73M
- **Training epochs**: 200
- **Best accuracy**: 74.95% (epoch 193)
- **Dataset**: CIFAR-100
- **Optimizer**: SGD with momentum=0.9, weight_decay=5e-4
- **Learning rate schedule**: Cosine annealing (0-60 warmup, 60-200 annealing)

## Usage

```python
import torch
import sys
sys.path.insert(0, '/path/to/this/repo')
from resnet_cifar import ResNet, BasicBlock

model = ResNet(BasicBlock, [18, 18, 18], num_classes=100)
state_dict = torch.load('resnet110_cifar100.t7', map_location='cpu')['net']
model.load_state_dict(state_dict)
model.eval()
```

## Citation

If you use this model, please cite:

```bibtex
@misc{resnet110-cifar100-2026,
  author = {COCO0066},
  title = {ResNet-110 pretrained on CIFAR-100},
  year = {2026}
}
```
