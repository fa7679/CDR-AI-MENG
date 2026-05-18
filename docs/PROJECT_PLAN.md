# CDR-AI-Plugin 项目计划

## 项目概述

- **项目名称**: CDR-AI-Plugin
- **项目路径**: /AstrBot/data/projects/cdr-ai-plugin
- **远程仓库**: git@github.com:fa7679/CDR-AI-MENG.git
- **仓库可见性**: 私有（不公开）
- **目标**: 在AstrBot中集成类似秋裤工具箱的AI设计功能

## 功能模块详细规划

### 第一期：基础功能（AI绘图 + 图片处理）

| 功能 | 优先级 | 技术方案 | 预计工时 |
|------|--------|----------|----------|
| AI绘图（文生图） | P0 | ComfyUI/SD WebUI | 3天 |
| AI绘图（图生图） | P0 | ComfyUI/SD WebUI | 2天 |
| 图像增强/清晰化 | P1 | Real-ESRGAN/CodeFormer | 2天 |
| 智能抠图 | P1 | RMBG-1.4/U2Net | 2天 |

### 第二期：进阶功能（设计自动化 + OCR）

| 功能 | 优先级 | 技术方案 | 预计工时 |
|------|--------|----------|----------|
| 一键海报 | P1 | 模板引擎+AI生成 | 3天 |
| OCR文字识别 | P1 | PaddleOCR/Tesseract | 2天 |
| 位图转矢量 | P2 | Vectorizer.ai API | 2天 |
| Flux高清放大 | P1 | Flux/Real-ESRGAN | 2天 |

### 第三期：完整功能（高级设计工具）

| 功能 | 优先级 | 技术方案 | 预计工时 |
|------|--------|----------|----------|
| AI设计助手 | P2 | GPT-4V/设计模型 | 4天 |
| 一键门头 | P2 | ControlNet+SD | 3天 |
| 最美证件照 | P2 | 人像分割+精修 | 3天 |
| AI菜单生成 | P2 | 模板引擎+AI | 2天 |
| 艺术风格转换 | P3 | AdaIN/StyleGAN | 3天 |
| 元素分解/提取 | P3 | SAM+Matting | 2天 |
| 透视矫正 | P3 | TransformNet | 2天 |
| 发光字生成 | P3 | SD+特效 | 1天 |
| 以图搜图 | P3 | 图像相似度 | 2天 |
| 线稿转高清 | P3 | Line2Image | 2天 |
| 批量导出 | P3 | 格式转换工具 | 1天 |
| 一键转曲 | P3 | FreeType | 1天 |

## 开发流程

### Phase 1: 基础功能（预计2周）
```
Week 1:
- Day 1-2: 项目框架搭建，Git仓库初始化
- Day 3-5: AI绘图（文生图）模块开发
- Day 6-7: AI绘图（图生图）模块开发

Week 2:
- Day 8-10: 图像增强/清晰化模块
- Day 11-12: 智能抠图模块
- Day 13-14: Phase 1 测试与优化
```

### Phase 2: 进阶功能（预计2周）
```
Week 3:
- Day 15-17: 一键海报模块
- Day 18-19: OCR文字识别模块
- Day 20-21: 位图转矢量模块

Week 4:
- Day 22-24: Flux高清放大模块
- Day 25-26: 图片处理工具整合
- Day 27-28: Phase 2 测试与优化
```

### Phase 3: 完整功能（预计3周）
```
Week 5-6: 高级设计功能开发
Week 7: 系统集成测试，文档完善
```

## 技术架构

```
┌─────────────────────────────────────────┐
│              AstrBot Core               │
├─────────────────────────────────────────┤
│           CDR-AI-Plugin                 │
├─────────┬─────────┬─────────┬──────────┤
│AI绘图模块│图片处理 │设计生成 │效率工具  │
├─────────┼─────────┼─────────┼──────────┤
│ComfyUI  │RMBG     │模板引擎 │批量处理  │
│Silicon  │Real-ESRG│OCR      │格式转换  │
│Flux     │PaddleOCR│ControlNet│FreeType │
└─────────┴─────────┴─────────┴──────────┘
```

## 接口设计

### 核心接口

```python
# AI绘图
async def text_to_image(prompt: str, ...) -> ImageResult
async def image_to_image(source: Image, prompt: str, ...) -> ImageResult

# 图片处理
async def enhance_image(image: Image, ...) -> ImageResult
async def remove_background(image: Image, ...) -> ImageResult
async def upscale_image(image: Image, scale: int, ...) -> ImageResult

# 设计生成
async def generate_poster(info: PosterInfo, ...) -> ImageResult
async def generate_id_photo(photo: Image, ...) -> ImageResult

# OCR
async def recognize_text(image: Image, ...) -> TextResult
```

## 配置文件

```yaml
# config/settings.yaml
api:
  comfyui_url: "http://192.168.101.24:8188"
  siliconflow_key: "your-api-key"
  
ai:
  default_model: "novaAnimeXL"
  image_size: [1024, 1024]
  
modules:
  enable_ai_draw: true
  enable_image_process: true
  enable_design: true
```

## 里程碑

- [ ] M1: 完成项目框架搭建 + AI绘图基础
- [ ] M2: 完成图片处理模块
- [ ] M3: 完成设计自动化模块
- [ ] M4: 完成全部功能 + 测试

## 风险评估

| 风险 | 影响 | 应对措施 |
|------|------|----------|
| API不稳定 | 高 | 本地ComfyUI + 云端SiliconFlow双备份 |
| 功能复杂度过高 | 中 | 分阶段开发，持续迭代 |
| 性能问题 | 中 | 异步处理，缓存优化 |

---

**创建时间**: 2026-05-18
**最后更新**: 2026-05-18
**项目状态**: 规划中 - 准备开始开发