# ComfyUI 新手调参避坑指南 / ComfyUI Beginner's Guide: Common Pitfalls

> Notes from a vocational school student who started ComfyUI during summer break and hit a bunch of pitfalls.
> Hope this helps other beginners who are confused by all the parameters.

---

## 中文版

### 我踩过的第一个大坑：分辨率 / The First Big Pitfall: Resolution

**现象 / Symptom:** 用 SDXL 模型（Illustrious XL / NoobAI XL）生图，线条全崩、糊成一片、完全没有精致感。
With SDXL models (Illustrious XL / NoobAI XL), the image came out with broken lines, blurry, and no detail at all.

**原因 / Cause:** 第一遍生成用了 350×512 这种小尺寸。SDXL 架构的原生分辨率是 1024，低于 768 根本画不好，细节全崩。
The first pass used a small size like 350×512. SDXL's native resolution is 1024; below 768 it simply cannot draw well and all details break.

**教训 / Lesson:**
- SDXL 模型：第一遍用 **832×1216**（竖图）或 **1024×1024**（方图）
- SDXL: use **832×1216** (portrait) or **1024×1024** (square) for the first pass
- 别用 512 级别的小尺寸，那是 SD1.5 时代的参数
- Don't use 512-level sizes; those are SD1.5-era settings

### 第二个坑：二次放大把线条冲掉了 / The Second Pitfall: Upscaling Ruined the Lines

**现象 / Symptom:** 原图直出还行，一"高清放大"线条就糊。
The first pass looked fine, but after "HD upscaling" the lines got blurry.

**原因 / Cause:** 放大后再精修的那一步，降噪强度（denoise）调太高了。denoise 太高 = 让 AI 重新画一遍，会把原来的线条冲掉。
The denoise on the refine pass after upscaling was too high. High denoise = the AI redraws everything and wipes out the original lines.

**教训 / Lesson:**
- 放大后的第二次采样，denoise 控制在 **0.35 ~ 0.45**
- Keep denoise between **0.35 ~ 0.45** on the second pass after upscaling
- 超过 0.5 就容易"重画"导致结构崩
- Above 0.5 it tends to "redraw" and break the structure

### 我的入门配方（直接抄）/ My Starter Settings (Copy-Paste Ready)

| 参数 / Parameter | 值 / Value |
|---|---|
| 第一遍分辨率 / First-pass resolution | 832 × 1216 |
| 步数 / Steps | 28 ~ 30 |
| CFG | 5 ~ 7（推荐 6 / recommended 6）|
| 采样器 / Sampler | DPM++ 2M Karras |
| 放大倍数 / Upscale factor | 1.5 |
| 二次采样 denoise / Second-pass denoise | 0.4 |
| LoRA 强度 / LoRA strength | 0.7 ~ 0.9 |

### 提示词：质量词要放最前面 / Prompts: Put Quality Tags First

Illustrious / NoobAI 这类模型"吃"质量词，一定要放在提示词最前面：
Illustrious / NoobAI models "eat" quality tags, so put them at the very front:

``
masterpiece, best quality, very aesthetic, absurdres, newest, high quality, detailed
``

还有专门治"线条崩"的词：**clean lineart, sharp focus**
Also add these anti-blur tags: **clean lineart, sharp focus**

负面提示词也要写全，防止崩脸崩手：
Write a full negative prompt to prevent broken faces and hands:

``
lowres, bad anatomy, bad hands, missing fingers, extra digits, extra limbs, blurry, jpeg artifacts, watermark, signature, text, worst quality, low quality
``

### 一句话总结 / TL;DR

**SDXL 模型的精致感，一半靠分辨率，一半靠 denoise 别乱调。** 尺寸用对、denoise 别超 0.45、质量词放前面——你的图就不会糊。
**With SDXL, quality is half resolution, half keeping denoise in check.** Use the right size, keep denoise under 0.45, put quality tags first — and your images won't look blurry.

---

## English Version

### The First Big Pitfall: Resolution

**Symptom:** Using SDXL models (Illustrious XL / NoobAI XL), the image came out with broken lines, blurry and lacking any detail.

**Cause:** The first pass used a small size like 350×512. SDXL's native resolution is 1024; below 768 it simply cannot draw well.

**Lesson:**
- Use **832×1216** (portrait) or **1024×1024** (square) for the first pass
- Don't use 512-level sizes; those belong to the SD1.5 era

### The Second Pitfall: Upscaling Ruined the Lines

**Symptom:** The first pass looked fine, but after "HD upscaling" the lines became blurry.

**Cause:** The denoise on the refine pass after upscaling was too high. High denoise makes the AI redraw everything and wipes out the original lines.

**Lesson:**
- Keep denoise between **0.35 ~ 0.45** on the second pass after upscaling
- Above 0.5 it tends to "redraw" and break the structure

### Starter Settings (Copy-Paste Ready)

| Parameter | Value |
|---|---|
| First-pass resolution | 832 × 1216 |
| Steps | 28 ~ 30 |
| CFG | 5 ~ 7 (recommended 6) |
| Sampler | DPM++ 2M Karras |
| Upscale factor | 1.5 |
| Second-pass denoise | 0.4 |
| LoRA strength | 0.7 ~ 0.9 |

### Prompts: Put Quality Tags First

Illustrious / NoobAI models "eat" quality tags, so put them at the very front:

``
masterpiece, best quality, very aesthetic, absurdres, newest, high quality, detailed
``

Also add these anti-blur tags: **clean lineart, sharp focus**

Write a full negative prompt to prevent broken faces and hands:

``
lowres, bad anatomy, bad hands, missing fingers, extra digits, extra limbs, blurry, jpeg artifacts, watermark, signature, text, worst quality, low quality
``

### TL;DR

**With SDXL, quality is half resolution, half keeping denoise in check.** Use the right size, keep denoise under 0.45, put quality tags first — and your images won't look blurry.
