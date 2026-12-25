# ALIGNMENT - 手势粒子星球优化

## 1. 原始需求

用户提出了三个核心优化需求：

| 编号 | 需求 | 描述 |
|------|------|------|
| R1 | BGM 背景音乐 | 增加星际穿越经典风格的BGM，营造宇宙遨游的沉浸感 |
| R2 | 手势玩法扩展 | 支持双手识别，增加更多手势种类，不同手势触发对应音效 |
| R3 | 视觉效果优化 | 优化粒子动态表现（减少死板感），丰富背景（当前太单调） |

---

## 2. 现有项目分析

### 2.1 技术栈
- **渲染引擎**: Three.js 0.160.0 (ESM via importmap + CDN)
- **手势识别**: MediaPipe Hands (via CDN script tag)
- **后期处理**: EffectComposer + UnrealBloomPass
- **语言**: 原生 HTML5 + ES Module JavaScript
- **运行环境**: 浏览器（需要摄像头权限）

### 2.2 现有架构模式
```
单HTML文件 (内联CSS + JS Module)
├── 全局配置 (CONFIG 对象)
├── Three.js 场景 (scene/camera/renderer/composer)
│   ├── 星球粒子系统 (planetSystem, Points)
│   └── 星环粒子系统 (ringSystem1/2, Points)
├── 动画循环 (animate() → requestAnimationFrame)
├── 相机控制状态机 (cameraState)
│   ├── 球坐标 (radius/theta/phi)
│   └── 手势映射 (isFist/isOpen/handRotation)
└── MediaPipe Hands 集成
    ├── 单手检测 (maxNumHands=1)
    └── 3种状态：握拳/张开/旋转控制
```

### 2.3 现有代码模式
- 所有逻辑集中在单个 `<script type="module">` 中
- 状态管理：简单的全局可变对象（cameraState）
- 事件驱动：MediaPipe onResults 回调
- 没有音频系统（现有代码无 AudioContext 或 <audio>）

### 2.4 现有视觉分析
**粒子问题（死板/静态）：**
- planetSystem 仅整体旋转 Y 轴，粒子位置固定不变
- ringSystem1/2 仅整体旋转 Z 轴，粒子无独立运动
- 粒子大小在初始化后无变化
- 粒子颜色静态（单一橙/白色），无脉动/流动效果

**背景问题（单调）：**
- 纯黑色背景（#000）
- 仅有指数雾（FogExp2, density=0.0005）
- 无星空、星云、星系远景、流星等宇宙元素
- 无镜头光晕、星芒等视觉增强

---

## 3. 边界确认（任务范围）

### 3.1 ✅ 包含（In Scope）

**R1 - BGM系统：**
- 使用 Web Audio API 程序化生成"星际穿越风格"的环境音乐（由于无法下载版权音频，使用合成器生成类似氛围的 drone/pad 音效）
- 包含：低沉弦乐 drone + 缓慢琶音 + 周期性脉动
- BGM 开关/音量控制 UI
- 音频需要用户首次交互后启动（浏览器自动播放策略）

**R1+R2 - 手势音效：**
- 不同手势触发不同合成音效（使用 Web Audio API Oscillator + 包络）
- 音效包括：握拳（科幻冲刺声）、张开（舒缓吸气声）、OK手势（明亮提示音）、剪刀手（电子音）、点赞（低音确认音）等

**R2 - 手势扩展：**
- MediaPipe maxNumHands 从 1 → 2
- 新增手势识别：✌️剪刀手、👌OK、👍点赞、✊✊双手握拳、✋✋双手张开、双手相反运动（缩放）
- 每个新手势对应视觉+音效反馈

**R3 - 粒子动态：**
- 星球粒子：添加每个粒子的独立脉动（呼吸感）、噪声位移、颜色渐变流动
- 星环粒子：轨道速度差异（非刚体旋转）、径向起伏、闪烁
- 新增粒子爆发效果（特定手势触发）

**R3 - 背景丰富：**
- 远景星空（两层 parallax：近星/远星）
- 程序化星云（多层 Perlin 噪声 + 渐变贴图）
- 偶发流星/彗星划过
- 太阳镜头光晕效果（Lensflare 或假光晕 Sprite）

### 3.2 ❌ 不包含（Out of Scope）
- 不引入外部MP3/WAV音频文件（全部程序化合成，保证可离线运行，避免版权问题）
- 不重构为框架项目（Vue/React），保持单HTML文件结构
- 不实现语音识别/语音合成
- 不实现手势自定义训练（使用MediaPipe内置+算法识别，不训练自定义模型）

---

## 4. 需求理解（对现有项目的理解）

### 4.1 核心体验目标
- **沉浸感**：宇宙漫游的代入感（视觉+听觉协同）
- **交互感**：手势即操作，每个动作有即时的视听反馈
- **魔法感**：粒子响应手势的"操控感"，不只是相机移动

### 4.2 与现有架构的对齐点
| 现有模块 | 扩展方式 |
|----------|----------|
| cameraState 状态机 | 扩展字段：gestureType(枚举), leftHand/rightHand 独立状态 |
| animate() 动画循环 | 新增 audioManager.update(), particleDynamics.update(), background.update() |
| onResults() 回调 | 扩展为多手处理，增加 gestureClassifier 模块 |
| CONFIG 配置 | 新增 AUDIO_CONFIG, GESTURE_CONFIG, BACKGROUND_CONFIG 子配置 |
| createParticleTexture() | 新增 createStarTexture(), createNebulaTexture(), createLensflareTexture() |

### 4.3 技术约束确认
- **浏览器限制**：Web Audio API 必须在用户手势（click/tap）后才能启动 → 需要"启动声音"按钮
- **性能约束**：总粒子数增加后需保持 60fps → 避免 per-particle JS 计算，使用 ShaderMaterial 或合理控制数量
- **MediaPipe 约束**：双手识别会更耗 CPU → 保持 modelComplexity=1，不提升
- **单文件约束**：所有代码在一个HTML中 → 用注释分区管理模块

---

## 5. 疑问澄清（智能决策回答）

> **Q1**: 星际穿越BGM的版权音频无法直接使用，使用程序化合成"类似氛围"的drone音乐是否可接受？
> **决策**: ✅ 可接受。程序化合成保证零依赖、可离线、无版权风险。音色设计为：低沉sub drone + 缓慢变化的中高频pad + 稀疏的钢琴琶音，类似Hans Zimmer的氛围。

> **Q2**: 新手势的种类与数量？
> **决策**: 共识别8种手势，覆盖单手+双手常用场景：✊握拳 / ✋张开 / ✌️剪刀 / 👌OK / 👍点赞 / ✊✊双握拳 / ✋✋双张开 / 双手聚拢-张开（捏合缩放星球）

> **Q3**: 音效的触发方式？（每次触发 vs 状态持续发声）
> **决策**: 混合模式：①手势状态**切换瞬间**触发短音效（如从张开→握拳：冲刺whoosh）；②握拳/张开**持续期间**播放循环氛围层（如握拳持续播放引擎加速声）

> **Q4**: 背景性能优先级？
> **决策**: 远景星空用 Points（高效），星云用 ShaderMaterial 或 大Sprite（一次性绘制），流星用少量对象池（≤5个同时存在），保证低端设备也能30fps+

> **Q5**: 星球粒子动态如何实现而不重写？
> **决策**: 在 animate() 中访问 planetGeo.attributes.position.array，对部分粒子（每帧处理1/N，均摊开销）添加时间相关的正弦位移 + 噪声偏移；使用 PointsMaterial 的 sizeAttenuation 保持透视正确

---

## 6. 关键技术预验证（可行性检查）

| 技术点 | 方案 | 风险 | 缓解 |
|--------|------|------|------|
| Web Audio 合成音乐 | AudioContext + OscillatorNode + GainNode(ADSR) + Convolver(混响可选) | 复杂音色合成代码量大 | 封装为 AudioSynth 工具类，分层合成 drone/pad/arpeggio |
| 双手手势分类 | MediaPipe 返回 multiHandLandmarks 数组 → 遍历每只手 → 算法分类 | 左右手混淆 | 用 landmarks[0].x 相对位置判断左右；为每只手维护独立状态 |
| 粒子独立运动 | 每帧均摊更新 + 正弦函数 | CPU 开销大 | 仅更新 1/20 粒子/帧（抖动分散效果），或改用 ShaderMaterial（进阶） |
| 星空背景 | 两个大半径球体 Geometry 反转法线 + 星空纹理/Points | 透明度排序问题 | Points 使用 depthWrite=false, AdditiveBlending |
| 流星效果 | 对象池 + THREE.Line 或 Trail 效果 | 视觉不明显 | 使用 AdditiveBlending + 渐隐透明 + 偶尔触发 |

---

## 7. 下一步关键决策点（等待用户确认）

以下决策我已按最佳实践做出默认选择，如果您有不同偏好请告知：

| 决策点 | 默认方案 | 备选方案 |
|--------|----------|----------|
| 🎵 音频实现 | 全部 Web Audio 程序化合成 | 用户提供外部mp3文件（需您手动放入） |
| ✌️ 新手势集 | 8种（见Q2） | 增加/减少手势种类 |
| 🎨 视觉风格 | 温暖橙色调（延续现有风格）+ 蓝紫色星云对比 | 改为冷色调赛博朋克风，或黑白极简 |
| 🖱️ 启动音频 | 首次点击屏幕时自动启用 + 右上角开关按钮 | 仅按钮启动，不自动启用 |

**如无异议，我将按以上默认方案生成 CONSENSUS 共识文档并继续6A流程。**
