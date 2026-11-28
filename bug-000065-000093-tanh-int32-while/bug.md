# Bug 000065 + 000093 — int32 + while 循环（同根因）

- **fingerprint**: `e021b48280ebaa5ef3ec6605`（两个 case 相同 → 同一根因）
- **状态**: 已复现确认（重跑 BUG_CONFIRMED）

## case 000065 — libdevice.tanh/int32/while

| 指标 | 值 |
|---|---|
| 最大绝对误差 | 32708.8（≈2¹⁵，疑似 int32 值泄漏进 float32） |
| 错误比例 | 5.66% |

触发算子：`libdevice.relu, libdevice.tanh, tl.add, tl.cast, tl.ceil, tl.clamp, tl.cos, tl.floor, tl.neg, tl.sigmoid, tl.sin, tl.sub`

复现路径：`/workspace/WeaweFuzz/.artifacts/hunts/majorbug-100/cases/000065/graph-128a6afd921b69a1d138f99e/`

## case 000093 — al.insert_slice/int32/while

| 指标 | 值 |
|---|---|
| 最大绝对误差 | 1118.7 |
| 最大相对误差 | 10.62×（1062%） |
| 错误比例 | 5.76% |

触发算子：`al.insert_slice`（+ int32/while）

复现路径：`/workspace/WeaweFuzz/.artifacts/hunts/majorbug-100/cases/000093/graph-2ac178d791a767cea8b000f9/`

## 共同模式

`int32` 输入 + `while` 循环 + `cast(int32→fp32)` + `clamp`

## 复现命令（通用，替换 <路径>）

```bash
source /usr/local/Ascend/ascend-toolkit/set_env.sh
export PATH=/usr/local/python3.11.15/bin:$PATH
cd <路径>/base
python kernel.py --bundle <路径> --mode compile_run
# 比较 npu_output.npy vs reference_output.npy 即复现
```

## 环境

Ascend 950PR · CANN 9.1.0 · triton-ascend 3.6.1.dev1 · torch 2.7.1+cpu · torch_npu 2.7.1.post8
