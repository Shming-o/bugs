# Bug 000030 — rsqrt + reduction + cumsum 组合错误

- **fingerprint**: `245a756fb63ce9d2011bb54b`
- **family**: `tl.rsqrt/int32/while`
- **状态**: 已复现确认（重跑 BUG_CONFIRMED）

## 现象

| 指标 | 值 |
|---|---|
| 最大绝对误差 | 2.755 |
| 最大相对误差 | 8.77×（877%） |
| 错误比例 | **100%**（32/32 全错） |

## 触发算子

`al.flip, tl.abs, tl.add, tl.cast, tl.clamp, tl.cos, tl.cumsum, tl.flip, tl.neg, tl.rsqrt, tl.sin, tl.sub, tl.sum`

## 共同模式

`int32` 输入 + `while` 循环（3 次迭代）+ `cast(int32→fp32)` + `clamp` + `rsqrt` + `sum(axis=0)` + `cumsum` + `flip` + `sin/cos` 链

## 复现

```bash
source /usr/local/Ascend/ascend-toolkit/set_env.sh
export PATH=/usr/local/python3.11.15/bin:$PATH
cd /workspace/WeaweFuzz/.artifacts/hunts/majorbug-100/cases/000030/graph-74814da2fc54c52a1c36ee3e/base
python kernel.py --bundle /workspace/WeaweFuzz/.artifacts/hunts/majorbug-100/cases/000030/graph-74814da2fc54c52a1c36ee3e --mode compile_run
# 比较 npu_output.npy vs reference_output.npy 即复现
```

## 环境

Ascend 950PR · CANN 9.1.0 · triton-ascend 3.6.1.dev1 · torch 2.7.1+cpu · torch_npu 2.7.1.post8

## 已排除（单独测全对）

sum / cumsum / flip / al.flip / rsqrt / cast / clamp / sin / cos · 完整算子链（连续输入）· strided/masked 加载 · 循环携带地址 · while 循环累加 · propagate_nan=NONE
