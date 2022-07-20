
![deploy (3)](https://user-images.githubusercontent.com/26057879/177073813-225d2723-a8f8-4757-9512-b064c02072eb.svg)


```bash
python export.py  --input_size "1,3,224,224"  --model_path="xxx.pt"  --convert xxx
```
> 支持转化、加载、推理、验证误差。

     
1. 常规参数

|  参数   | 含义  |
|  ----  | ----  |
| input_size  | 输入尺寸|
| model_path  | 模型路径 |
| convert  | 目标类型,可选torchscript, onnx, openvino, tensorrt, mnn |


2. onnx专属

|  参数   | 含义  |
|  ----  | ----  |
| onnx_dynamic  | (可选)batch维度设为动态 |

3. tensorrt专属

|   参数  | 含义  |
|  ----  | ----  |
| trt_fp16  | (可选)fp16模型 |


4. mnn专属

|  mnn专属   | 含义  |
|  ----  | ----  |
| mnn_fp16  | (可选)fp16模型。模型将减小一半,精度基本无损 |
| mnn_quant  | (可选)权值量化。模型文件减小4倍, 精度基本无损|
| mnn_bin  | (可选)自动剪枝训练生成的压缩文件。模型文件减小6倍, 精度基本无损|

