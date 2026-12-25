# TASK - 手势粒子星球优化

> **基于**: DESIGN_v1.0  
> **原子任务数**: 9  
> **预计顺序执行时间**: ~2.5小时

---

## 1. 任务依赖图

```mermaid
graph TD
    T1["T1<br/>状态层+CONFIG+工具函数"]
    T2["T2<br/>音频系统BGM+SFX合成器"]
    T3["T3<br/>UI层扩展(声音开关/手势面板)"]
    T4["T4<br/>双手识别+8种手势分类器"]
    T5["T5<br/>相机行为扩展"]
    T6["T6<br/>粒子动态优化"]
    T7["T7<br/>背景系统(星空/星云/流星)"]
    T8["T8<br/>VFX特效(爆发/脉冲/慢动作)"]
    T9["T9<br/>集成调试+最终联调"]

    T1 --> T2
    T1 --> T4
    T1 --> T6
    T1 --> T7
    T2 --> T3
    T4 --> T5
    T4 --> T8
    T6 --> T8
    T7 --> T8
    T5 --> T9
    T3 --> T9
    T8 --> T9

    T2 ~~~ T4
    T4 ~~~ T6
    T6 ~~~ T7
```

**可并行组：**
- 🔹 第1波：T1
- 🔹 第2波：T2, T4, T6, T7（可并行，互不依赖）
- 🔹 第3波：T3, T5
- 🔹 第4波：T8
- 🔹 第5波：T9

---

## 2. 原子任务详细定义

### T1: 状态层初始化 + CONFIG扩展 + 通用工具函数

| 属性 | 值 |
|------|-----|
| **ID** | T1 |
| **依赖** | 无（基础建设） |
| **并行组** | 第1波 |
| **复杂度** | 低 |

#### 输入契约
- 现有单HTML文件结构
- 现有 CONFIG, cameraState 定义

#### 输出契约
- CONFIG 扩展为 4 个子配置：`CONFIG.planet`, `CONFIG.audio`, `CONFIG.gesture`, `CONFIG.background`
- 新增 `gestureState`, `audioState`, `visualState` 三个空状态对象
- 新增工具函数：`lerp(a,b,t)`, `clamp(v,min,max)`, `hsl2rgb(h,s,l)`, `dist2(p1,p2)`, `snoise3(x,y,z)`（3D值噪声简化版）
- 新增工具函数：`createRadialTexture(colors)` 生成径向渐变 CanvasTexture

#### 实现约束
- 保持向后兼容：原 CONFIG.planetColor 等字段通过 getter 映射到 CONFIG.planet.color
- 所有工具函数为纯函数，无副作用
- snoise 使用简化的 3D 值噪声（非 Perlin），保证性能

#### 验收标准
- 原代码中使用到 CONFIG 的地方无需修改即可运行（兼容性）
- 工具函数单测（代码中写注释说明用法）验证通过
- 控制台无错误

---

### T2: 音频系统 BGM + SFX 合成器

| 属性 | 值 |
|------|-----|
| **ID** | T2 |
| **依赖** | T1 |
| **并行组** | 第2波 |
| **复杂度** | 高 |

#### 输入契约
- CONFIG.audio 子配置可用
- clamp / lerp 工具函数可用

#### 输出契约
**AudioMixer 对象对外接口：**
```javascript
AudioMixer = {
  init() → Promise<void>      // 首次点击调用，创建ctx+启动BGM
  toggleMute() → boolean
  setVolume(v: 0~1)
  playGestureSFX(type)        // G1~G8切换瞬间
  startLoop(type)             // G1/G2/G4/G6/G8持续
  stopLoop(type)
}
```

**BGM_Synth 内部实现：**
- Sub Drone: 2个Osc (sine 55Hz + sawtooth 82Hz) → LPF → LFO调制深度±2Hz
- Mid Pad: 4 triangle Osc → 和弦 Cmin→Fmin→Gmin→A♭maj 循环，每 8 秒切换
- Arpeggio: square 波 → 每 1.3 秒随机弹出 C 小调五声音阶一个音 + 延迟回声(FeedbackDelayNode)

**SFX_Synth 内部实现：**
- G1/FIST: Whoosh(BufferSource白噪声+BPF扫频200→2000Hz) + 持续锯齿波+LFO音量
- G2/OPEN: Whoosh(2000→200Hz反向) + 持续正弦drone
- G3/V: 上行5音连发(C5→D→E♭→G→A) 方波 ADSR(A:0.01,D:0.1,S:0,R:0.2)
- G4/OK: C5→E5→G5 琶音 sine + Delay(0.3s, feedback 0.6)
- G5/THUMBUP: C2×3次(0.4s间隔) + 锯齿扫频 100→1000Hz 0.2s
- G6/DBL_FIST: 超级Whoosh + 双osc失谐(110/112Hz产生拍频)
- G7/DBL_OPEN: 白噪声突发(包络A:0,R:0.8) + 4osc和弦C-E-G-B♭
- G8/PINCH: 频率随pinchScale扫频(200Hz~800Hz)，持续输出

#### 实现约束
- 节点数监控：同时活跃 Osc ≤ 20，超出时回收最早停止的
- stopLoop 必须 disconnect() 对应节点避免泄漏
- init() 必须在用户手势事件堆栈中调用（否则safari报错）
- 所有Gain包络使用线性/指数渐变，避免爆音

#### 验收标准
- AudioMixer.init() 调用后听到 BGM 三层叠加效果
- 分别调用 8 次 playGestureSFX(G1~G8) 可听到明显不同的音效
- startLoop(G1) 持续可听，stopLoop(G1) 2秒内渐隐消失
- toggleMute() 切换无爆音

---

### T3: UI层扩展（声音开关 / 手势状态面板）

| 属性 | 值 |
|------|-----|
| **ID** | T3 |
| **依赖** | T2（需要 AudioMixer 接口） |
| **并行组** | 第3波 |
| **复杂度** | 低 |

#### 输入契约
- AudioMixer 可用
- 现有 #ui-layer 结构

#### 输出契约
**HTML 新增：**
- 右上角声音开关按钮 `#audio-toggle`（圆形，图标 🔇/🔊 切换）
- 音量滑块 `#volume-slider`（默认隐藏，悬停显示）
- 底部中央手势状态大面板 `#gesture-panel`（显示当前G1~G8图标+名称）

**CSS 新增：**
- 声音按钮：半透明黑色背景 + 青蓝色边框发光（赛博朋克风），hover放大1.1
- 手势面板：大字体 emoji + 文字，半透明毛玻璃 backdrop-filter: blur(8px)，边框霓虹紫色
- 切换动画：手势变化时面板脉冲放大1.05 → 回弹

**事件绑定：**
- window 'click' 事件首次触发时调用 AudioMixer.init()（只触发一次）
- #audio-toggle 点击 → AudioMixer.toggleMute() + 图标切换
- #volume-slider input → AudioMixer.setVolume(v)

#### 实现约束
- UI 元素使用 z-index 5~15，不遮挡 canvas-container(1) / webcam(10) / loading(20)
- 首次 click 监听使用 {once:true}，init 后移除
- 所有面板 pointer-events: auto（按钮需可点），其他 UI 提示保持 pointer-events: none

#### 验收标准
- 首次点击屏幕任意位置后，BGM开始播放，🔊图标显示
- 点击声音按钮 → 立即静音（图标变🔇），再次点击恢复
- 手势切换时面板显示对应图标+文字，并有脉冲动画
- 窗口缩放后位置保持在右上/底部中央

---

### T4: 双手识别 + 8种手势分类器

| 属性 | 值 |
|------|-----|
| **ID** | T4 |
| **依赖** | T1（dist2/clamp工具） |
| **并行组** | 第2波 |
| **复杂度** | 高 |

#### 输入契约
- MediaPipe Hands 现有 onResults 结构
- dist2 / clamp 工具函数

#### 输出契约
**HandClassifier.classify(landmarks) 算法：**
```
1. 计算4指弯曲比 (foldedCount)
   fingerTips = [8,12,16,20], MCPs = [5,9,13,17]
   folded = Σ ( d(Tip,Wrist) < d(MCP,Wrist) × 1.15 )

2. 拇指状态：thumbTip(4) 到 wrist 距离 / thumbMCP(2)到wrist > 1.1 → 拇指伸展

3. 判断 V手势：中指+无名弯，食+小指展 → foldedCount=2 且 tips[8,20]远离

4. 判断 OK：拇指尖4与食指尖8的距离 < 食MCP5到腕距离 × 0.22
            且 其余3指(中/无名/小)伸展(tipDist > mcpDist×1.3)

5. 判断 THUMBUP：4指全弯(folded=4) 且 拇指尖远离腕(thumbRatio > 1.25)

6. 默认：folded≥3 → FIST；folded=0 + 拇指展 → OPEN；否则 UNKNOWN
```

**HandsManager 对象：**
```
输入: onResults(results) 中的 multiHandLandmarks
处理:
  a. 双手分配：按 wrist.x < 画面中线 → 左手 / else 右手
  b. 每只手独立调用 classify
  c. 防抖 hysteresisCounter: 连续3帧同类型才更新 state.left/right.type
  d. 组合判断：
     - 左=FIST && 右=FIST → current = G6 DBL_FIST
     - 左=OPEN && 右=OPEN → current = G7 DBL_OPEN
     - 左=OPEN && 右=OPEN && 手距变化率 > 阈值 → current = G8 PINCH (附pinchScale)
     - 其他情况取主导手：置信度高的那只 → G1~G5
输出: {current, left, right, changed, pinchScale}
```

**预览Canvas增强：**
- 左手骨架绿色 `#00FF88`，右手骨架紫色 `#FF00FF`
- 手框内显示类型文字（小字体）：L-FIST / R-OPEN 等

#### 实现约束
- MediaPipe `maxNumHands` 改为 2，其他参数保持不变
- 防抖逻辑放在 onResults 末尾，避免过早触发 change
- pinchScale 用 (当前两手距离 / 初始距离) clamp 到 0.5~2.0，初值1.0

#### 验收标准
- 摄像头预览左右手显示不同颜色骨架
- 8种手势分别测试：
  ✊ → FIST ✋ → OPEN ✌️ → V 👌 → OK 👍 → THUMBUP
  ✊✊ → DBL_FIST ✋✋ → DBL_OPEN 两手聚拢张开 → PINCH + scale变化
- 状态切换不闪烁（防抖有效）
- 状态面板(T3)同步更新显示正确图标

---

### T5: 相机行为扩展（8种手势对应行为）

| 属性 | 值 |
|------|-----|
| **ID** | T5 |
| **依赖** | T1, T4 |
| **并行组** | 第3波 |
| **复杂度** | 中 |

#### 输入契约
- cameraState（原有字段 + 新增 slowMotionFactor, warpActive, pinchTargetScale）
- HandsManager 输出的 current gesture + changed

#### 输出契约
**updateCamera() 扩展逻辑：**

| 手势 | 相机/场景行为 |
|------|----------------|
| G1 FIST | 原逻辑：zoomVelocity += 0.5 (拉远加速)，保持 |
| G2 OPEN | 原逻辑：targetRadius = minDistance，lerp靠近，保持 |
| G3 V | 无相机特殊行为，但触发 VFX.burst('out', 3) |
| G4 OK | cameraState.slowMotionFactor = 0.2（全局动画速度×0.2），持续期间 |
| G5 THUMBUP | 无相机行为，触发 VFX.pulse() |
| G6 DBL_FIST | warpActive = true，zoomVelocity += 1.2 (×2.4拉远)，BGM tempo×1.5 |
| G7 DBL_OPEN | 瞬间：radius lerp → defaultDistance（复位视角）+ VFX.burst('out', 5) |
| G8 PINCH | pinchTargetScale = lerp(1.0, pinchScale)，影响 planetSystem.scale |

**animate() 时间缩放：**
```javascript
const dt = 0.005 * (cameraState.slowMotionFactor || 1.0)
time += dt
visualState.globalTime += dt
// PlanetDynamics / RingDynamics 均用 visualState.globalTime
```

**星球缩放（G8）：**
```javascript
planetSystem.scale.setScalar(lerp(currentScale, targetScale, 0.1))
```

#### 实现约束
- slowMotionFactor = 1.0 默认为正常速度，不影响原有逻辑
- warpActive 时视觉上 cameraState.phi 旋转速度额外×3，营造跃迁感
- 所有相机行为保留原有阻尼机制，避免突变

#### 验收标准
- G4 OK 手势期间：粒子运动 + 星球旋转明显变慢（肉眼可辨），恢复正常后复原
- G6 双握拳：比单握拳拉远速度快2倍以上
- G7 双张开：视角快速回到 defaultDistance，同时视觉有爆发感
- G8 PINCH：双手聚拢→星球缩小，张开→星球放大，过程平滑

---

### T6: 粒子动态优化（Planet + Ring）

| 属性 | 值 |
|------|-----|
| **ID** | T6 |
| **依赖** | T1（snoise, hsl2rgb, createRadialTexture） |
| **并行组** | 第2波 |
| **复杂度** | 高 |

#### 输入契约
- 现有 planetSystem / ringSystem1 / ringSystem2
- snoise3() / hsl2rgb() 工具
- 视觉风格：冷色调赛博朋克（青蓝/霓虹紫/品红）

#### 输出契约
**PlanetDynamics 实现：**
```javascript
// 初始化阶段
planetGeo.userData.original = Float32Array.copy(position.array)
planetGeo.userData.hueOffsets = Float32Array(particleCount)  // 每个粒子随机
planetGeo.setAttribute('color', new Float32BufferAttribute(particleCount×3, 3))
planetMat.vertexColors = true
planetMat.color = 0xffffff  // 颜色由 per-vertex color 决定
planetMat.size = 2.5

// animate() 阶段
const UPDATE_BATCH = CONFIG.planet.particleCount / 20  // 每帧400个
const baseIdx = (frameCounter % 20) * UPDATE_BATCH
for (let i = baseIdx; i < baseIdx + UPDATE_BATCH; i++) {
  ox = original[i*3], oy = original[i*3+1], oz = original[i*3+2]
  r = sqrt(ox*ox + oy*oy + oz*oz)
  nx = ox/r, ny = oy/r, nz = oz/r
  noise = snoise3(ox*0.02 + gt*0.3, oy*0.02, oz*0.02) * 1.5
  breathe = sin(gt*1.2 + i*0.001) * 0.8
  // VFX爆发时附加位移（由VFX.burstStrength字段读取）
  burst = (visualState.burstStrength || 0) * (1 + Math.random()*0.5)
  newR = 50 + noise + breathe + burst
  position.setXYZ(i, nx*newR, ny*newR, nz*newR)
  // 颜色 hsl：青 0.5 到 紫 0.75 渐变
  hue = 0.52 + 0.24 * ((gt*0.08 + hueOffsets[i] + ny/3) % 1)
  sat = 1.0
  lig = 0.55 + 0.2 * sin(gt*2 + i*0.003)
  r2,g2,b2 = hsl2rgb(hue, sat, lig)
  color.setXYZ(i, r2, g2, b2)
}
position.needsUpdate = true
color.needsUpdate = true
planetSystem.rotation.y = gt * 0.02  // 仅整体微旋转
```

**RingDynamics 实现（双环）：**
```javascript
// 初始化时保存每颗粒子的原始角度/半径/高度
ring1.userData = {angles:[], radii:[], heights:[]}
for each particle:
  angles[i] = atan2(z, x)
  radii[i] = sqrt(x*x + z*z)
  heights[i] = y

// animate() 阶段
for 每颗粒子 ring1, ring2:
  // 差速旋转：半径越小越快（模拟天体开普勒第三定律简化）
  angularVel = 0.001 + (140 - radii[i]) / 140 * 0.004
  angles[i] += angularVel * direction  // ring1顺时针，ring2逆时针
  // 径向起伏
  radial = radii[i] + sin(gt*0.8 + angles[i]*3) * 0.5
  // 高度抖动
  height = heights[i] + sin(gt*1.3 + angles[i]*5) * 0.3
  // 闪烁（每颗随机10%概率触发，亮度乘以0~2）
  // 通过 material.uniforms 如果改用 Shader，或简化：整环统一闪烁
  // 设置位置
  x = cos(angle) * radial
  z = sin(angle) * radial
  position.setXYZ(i, x, height, z)
position.needsUpdate = true
// 颜色
ring1 color → 品红 0xFF00AA
ring2 color → 青紫 0xAA00FF
ringMat.opacity = 0.7
```

#### 实现约束
- 每帧仅更新 planet 1/20 粒子，保证 CPU 开销 < 1ms
- Ring 粒子每帧全量更新（环形 8000 粒子，纯 sin/三角函数开销可控）
- 颜色调整后确保 Bloom 效果仍明显（lig 不要低于 0.35）
- snoise 简化，不做梯度，仅哈希+插值（保证性能）

#### 验收标准
- 肉眼观察：星球粒子不再是纯刚体，有呼吸般的微小起伏
- 星环内外圈旋转速度不同（内快外慢），不再是平板旋转
- 色彩：星球呈现青色到紫色的流动渐变，星环分别是品红/青紫两种色调
- 性能：FPS 相对原版下降 ≤ 10（Chrome DevTools Performance 面板）

---

### T7: 背景系统（星空/星云/流星/光晕）

| 属性 | 值 |
|------|-----|
| **ID** | T7 |
| **依赖** | T1（createRadialTexture, snoise） |
| **并行组** | 第2波 |
| **复杂度** | 中 |

#### 输入契约
- scene / camera 存在
- CONFIG.background 参数

#### 输出契约
**星空（双层 Points）：**
```javascript
createStarfield(count, radius, sizeRange, colorPalette) → Points
  每颗：球坐标均匀分布 → 笛卡尔
  size 随机 sizeRange[0] ~ sizeRange[1]
  颜色：从 colorPalette 中随机挑选 + 随机亮度
  材质：PointsMaterial, map=createParticleTexture(),
        transparent, blending=AdditiveBlending, depthWrite=false
        vertexColors=true (给每颗赋色)

远星：count=2000, radius=1600, size=[0.3, 0.8], palette=[白,淡蓝,淡青]
近星：count=800,  radius=1300, size=[1.0, 2.5], palette=[青,紫,品红,白]
```
*视差：animate() 中 starFar.rotation.y = gt × 0.002，starNear.rotation.y = gt × 0.005*

**星云（5 张 Sprite）：**
```javascript
createNebulaSprite(baseColor, radius, position, rotationSpeed) → Sprite
  texture = 径向渐变贴图(中心颜色浓烈→边缘透明→外扩)
    palette:
      N1: 深紫 0x5500AA, radius=800, pos (300, 200, -400), rotSpeed 0.0003
      N2: 蓝紫 0x220088, radius=700, pos (-250, -150, -300), rotSpeed -0.0002
      N3: 深蓝 0x0033AA, radius=600, pos (-100, 300, -500), rotSpeed 0.0001
      N4: 青紫 0x00AAAA, radius=450, pos (400, -250, -200), rotSpeed -0.0004
      N5: 紫红 0xAA00AA, radius=400, pos (0, -100, -600), rotSpeed 0.00025
  material: SpriteMaterial(map=texture, transparent=true,
            blending=AdditiveBlending, opacity=0.5, depthWrite=false)
```

**流星（对象池）：**
```javascript
MeteorPool = {
  pool: [5条 Line],
  active: [],
  nextSpawnIn: 随机10000~30000毫秒,
  spawn() {
    取空闲line → 设置起点(球面上随机方向×1200)，方向朝内30°
    每帧更新位置：pos += dir × speed(1.5)
    透明度渐变：0→1→0
    颜色：青→白→青
    存活 80 帧后回收
  }
}
animate() 中检查时间，到达 nextSpawnIn → spawn() + 再计划下次
```

**镜头光晕（Sprite）：**
```javascript
lensflare = createRadialSprite(中心白 → 青 → 透明, size=200)
lensflare.position.set(0, 0, 0)  // 星球位置
// animate() 中随相机位置微偏移，模拟光晕随视角
```

#### 实现约束
- 所有背景物体 renderOrder = 0，星球/星环 renderOrder = 1~2，确保深度正确
- 星云 opacity 总和 ≤ 0.5×5 = 2.5，但 Additive 叠加不能过曝，单张 ≤ 0.5
- 流星池最大 5 条同时活跃，超出时跳过本次 spawn
- 星空/星云跟随相机位置（translate = camera.position 的 99%，保持永远在远处）

#### 验收标准
- 背景不再是纯黑：可见紫/蓝/青色的云雾（星云）
- 星星数量充足，有视差感（近星比远星移动快）
- 打开页面后 30 秒内至少出现 2 次流星划过
- 中心有明显的光晕（Bloom 后增强），非死黑

---

### T8: VFX 特效（爆发/脉冲/慢动作视觉/跃迁视觉）

| 属性 | 值 |
|------|-----|
| **ID** | T8 |
| **依赖** | T4, T6, T7 |
| **并行组** | 第4波 |
| **复杂度** | 中 |

#### 输入契约
- PlanetDynamics（读取 visualState.burstStrength）
- BackgroundSystem 存在
- 手势系统触发调用

#### 输出契约
**VFX 对象实现：**
```javascript
VFX = {
  burstStrength: 0,  // 动画衰减，PlanetDynamics 读取
  burst(direction, strength) {
    // direction 'out'=爆发外扩, 'in'=内聚
    // 瞬间设置 burstStrength = strength × (direction==='out'? 1: -1)
    // 指数衰减到 0：每帧 burstStrength *= 0.92
  },
  pulseActive: false,
  pulseTimer: 0,
  pulse() {
    // 创建 1 条临时 PulseRing (THREE.RingGeometry, 透明 Additive)
    // 半径从 50 → 200，0.8 秒内，透明度 1 → 0
    // 颜色：青色
    // 动画结束后 Ring 从 scene 移除
  },
  slowMotion(active) {
    // active=true 时：
    //   scene.fog.density 0.0005 → 0.0002 (变清晰,对比感)
    //   bloomPass.strength 2.0 → 3.2 (增强发光)
    //   叠加全屏冷色 Overlay (ScreenQuad, rgba(0.1, 0.2, 0.4, 0.15))
    // active=false 复原
  },
  warp(active) {
    // active=true 时 (G6双握拳跃迁)：
    //   starNear 每帧向外拉伸 (星轨效果)
    //     - 计算每颗 star 相对相机方向，沿方向拉远 2~5%
    //   bloomPass.strength 2.0 → 2.8
    //   相机 phi 旋转额外 +0.01
    // active=false 恢复原位置
  }
}
```

**手势 → VFX 映射（在手势 changed=true 时调用）：**
| 手势 | VFX 调用 |
|------|----------|
| G3 V (切换瞬间) | VFX.burst('out', 3) |
| G4 OK (进入) | VFX.slowMotion(true) |
| G4 OK (退出) | VFX.slowMotion(false) |
| G5 THUMBUP (切换瞬间) | VFX.pulse() |
| G6 DBL_FIST (进入) | VFX.warp(true) |
| G6 DBL_FIST (退出) | VFX.warp(false) |
| G7 DBL_OPEN (切换瞬间) | VFX.burst('out', 5) |
| G8 PINCH (pinchScale 大变动时) | VFX.burst(pinchScale>1? 'out':'in', 1.5) |

#### 实现约束
- ScreenQuad（慢动作冷色叠层）使用正交相机独立渲染，或简化：在 scene 中放一个大 Plane 始终面向相机
- PulseRing / ScreenQuad 对象池复用，避免频繁 create/GC
- Star 拉伸在 warp 结束时必须完全还原 original positions（快照备份）

#### 验收标准
- V手势：肉眼看到星球粒子瞬间外扩 + 回落
- OK手势：画面变亮、发光增强、叠加冷色（像在水中），恢复后正常
- 点赞：中心出现青色光环向外扩散消失
- 双握拳跃迁：星星变成长条（星轨效果），整体视觉运动感强烈

---

### T9: 集成调试 + 最终联调

| 属性 | 值 |
|------|-----|
| **ID** | T9 |
| **依赖** | T3, T5, T8 |
| **并行组** | 第5波（最终） |
| **复杂度** | 中 |

#### 输入契约
- T1~T8 所有模块均已在单HTML中就位

#### 输出契约
**集成检查：**
1. 模块装配顺序检查：CONFIG → 工具函数 → State → AudioMixer → HandClassifier/HandsManager → BackgroundSystem → PlanetDynamics/RingDynamics → VFX → UI → 事件绑定 → animate() → MediaPipe
2. 命名空间检查：所有模块挂载到 window.APP 下避免污染全局
3. 性能检查：Performance 面板录制 30 秒，确认
   - 主线程 FPS 稳定 ≥ 55（桌面）/ ≥ 30（笔记本）
   - 无内存泄漏（Heap 不持续上涨）
   - GC 频率正常（非每秒触发）
4. 功能全量测试清单执行（见 2.1~2.3 验收标准）

**Bug 修复：**
- 修复 T1~T8 集成后出现的问题
- 调整音量平衡：BGM 声压 < SFX 声压（SFX应更突出）
- 调整 BloomPass 参数（冷色调下最优发光）
- 调整手势阈值（OK距离、V手势比）到最佳识别点

#### 实现约束
- 最终单 HTML 文件完整，双击浏览器直接打开可运行
- 所有模块通过 window.APP = {...} 访问，避免互相依赖的时序问题
- 无 console.error/warning（MediaPipe 自身 warning 除外）

#### 验收标准
- Chrome 打开文件后：
  - ✅ Loading → 允许摄像头 → 星球画面出现
  - ✅ 首次点击 → BGM 响起
  - ✅ 8种手势逐个测试 → 正确音效 + 正确视觉效果 + 状态面板
  - ✅ 背景可见星空、星云，流星偶发
  - ✅ 粒子动态流畅，不死板
  - ✅ 10分钟连续操作无崩溃、无白屏、无内存暴涨
- 文件结构：单 HTML 完整可运行（依赖仅 CDN）
