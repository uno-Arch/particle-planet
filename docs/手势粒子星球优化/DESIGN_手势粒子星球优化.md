# DESIGN - 手势粒子星球优化

> **生成时间**: 2026-07-29  
> **基于**: CONSENSUS_v1.0  
> **风格**: 冷色调赛博朋克（青蓝+霓虹紫）

---

## 1. 整体架构图

```mermaid
flowchart TD
    subgraph Browser["🌐 浏览器运行时 (Chrome/Edge 90+)"]
        subgraph Entry["📄 index.html (单文件)"]
            CSS["CSS 层<br/>UI样式/布局/按钮"]
            HTML["HTML 结构<br/>canvas/video/ui/loading"]
        end
    end

    subgraph Modules["⚙️ JS Modules (ES Module)"]
        direction TB

        subgraph Boot["🚀 Bootstrap"]
            INIT["initThree()<br/>initMediaPipe()<br/>音频首次点击绑定"]
        end

        subgraph GameState["🗂️ State Layer (全局状态)"]
            CST["cameraState<br/>半径/角度/速度"]
            GST["gestureState<br/>当前手势/左右手势/防抖"]
            AST["audioState<br/>Context/音量/播放状态"]
            VST["visualState<br/>颜色主题/时间/特效强度"]
        end

        subgraph Input["🖐️ Input Layer"]
            MP["MediaPipe Hands<br/>(maxNumHands=2)"]
            HC["HandClassifier<br/>几何算法→8种手势"]
            HM["HandsManager<br/>左右手分配/状态防抖"]
        end

        subgraph Audio["🔊 Audio Module (Web Audio API)"]
            BGM["BGM_Synthesizer<br/>3层:Drone+Pad+Arpeggio"]
            SFX["SFX_Synthesizer<br/>8种手势音效生成器"]
            MIX["AudioMixer<br/>总音量/静音/淡入淡出"]
        end

        subgraph Graphics["🎨 Graphics Module (Three.js)"]
            PD["PlanetDynamics<br/>粒子脉动/噪声位移/渐变"]
            RD["RingDynamics<br/>差速旋转/径向起伏/闪烁"]
            BG["BackgroundSystem<br/>星空/星云/流星/光晕"]
            FX["VFX_Manager<br/>冲击波/脉冲/慢动作/跃迁"]
            RENDER["RenderPipeline<br/>Scene→Composer→Bloom"]
        end
    end

    %% 数据流
    MP -->|"multiHandLandmarks"| HM
    HM -->|"per-hand landmarks"| HC
    HC -->|"gestureType + confidence"| GST
    GST -->|"gesture change events"| SFX
    GST -->|"gesture change events"| FX
    GST -->|"G1/G2 params"| CST

    INIT -->|"创建"| GameState
    INIT -->|"启动"| MP
    INIT -->|"创建"| RENDER
    INIT -->|"首次点击→启动"| MIX

    MIX -->|"控制"| BGM
    MIX -->|"控制"| SFX

    CST -->|"球坐标→相机"| RENDER
    PD -->|"更新位置数组"| RENDER
    RD -->|"更新位置数组"| RENDER
    BG -->|"各层更新"| RENDER
    FX -->|"修改粒子/后处理"| RENDER

    CSS -.-> HTML
    HTML -.->|"DOM引用"| INIT
```

---

## 2. 分层设计与核心组件职责

### 2.1 State Layer（状态层）
| 状态对象 | 字段 | 说明 |
|----------|------|------|
| `cameraState` | radius, theta, phi, zoomVelocity, targetRadius, handRotation, isFist, isOpen, slowMotionFactor | 扩展 slowMotionFactor（G4 OK手势用） |
| `gestureState` | currentGesture, previousGesture, leftHand{gesture,landmarks}, rightHand{gesture,landmarks}, hysteresisCounter, pinchScale | 新增左右手独立状态 + 防抖计数器 + 捏合缩放系数 |
| `audioState` | ctx, masterGain, bgmPlaying, muted, bgmNodes, activeLoops | AudioContext引用 + 各音频节点引用管理 |
| `visualState` | time, globalTime, theme, bloomStrength, nebulaOpacity, meteorPool, burstParticles | 时间/主题/特效状态池 |

### 2.2 Input Layer（输入层）
```
MediaPipe onResults(results)
  │
  ├─ 遍历 results.multiHandLandmarks (长度0/1/2)
  │    │
  │    ├─ 按 wrist.x < 0.5 → 左手 / ≥0.5 → 右手（镜像坐标系）
  │    │
  │    └─ HandClassifier.classify(landmarks) → {type, confidence}
  │         │
  │         ├─ ✊ FIST:    foldedCount≥3 (4指弯曲)
  │         ├─ ✋ OPEN:    foldedCount=0 + 拇指展开
  │         ├─ ✌️ V:       foldedCount=2(仅中指无名指弯) + 食小指伸展
  │         ├─ 👌 OK:      拇指尖+食指尖距离<阈值 且 其余3指伸展
  │         └─ 👍 THUMBUP: foldedCount=4 但 thumbTip远离手腕(大拇指竖)
  │
  └─ 组合判断 (双手同时存在时)
       ├─ 双握拳 → G6 DOUBLE_FIST
       ├─ 双张开 → G7 DOUBLE_OPEN
       └─ (左张开+右张开) + 两手距离变化 → G8 PINCH
```

### 2.3 Audio Module（音频模块）

#### BGM_Synthesizer 三层结构
```
Sub Drone (A1~E2, 持续)
  └─ 2×Oscillator(sine/sawtooth) → LPF → Gain(0.15) → 缓慢LFO调制音高

Mid Pad (C3~G4, 和弦流动)
  └─ 4×Oscillator(triangle) → Gain包络(慢Attack) → 和弦每8拍切换 Cmin→Fmin→Gmin→A♭maj

Arpeggio (C5~C6, 稀疏)
  └─ Oscillator(square) → HPF → ADSR(短) → 每2秒随机弹1个C小调音符 + 延迟回响
```

#### SFX_Synthesizer 8种手势音效
| 手势 | 触发时机 | 音效设计 |
|------|----------|----------|
| ✊ FIST | 切换瞬间 + 持续 | Whoosh(噪声+带通扫频↑) + 持续引擎(锯齿波+LFO音量) |
| ✋ OPEN | 切换瞬间 + 持续 | Whoosh(扫频↓) + 持续引力场(正弦drone+缓慢衰减) |
| ✌️ V | 切换瞬间(一次性) | 上行五声音阶(方波ADSR连发5个) |
| 👌 OK | 切换瞬间 + 持续期间 | 空灵正弦(C5→E5→G5琶音)+延迟反馈+全局slowMotion |
| 👍 THUMBUP | 切换瞬间(一次性) | 低音确认(正弦C2×3次)+激光尾音(锯齿扫↑) |
| ✊✊ DBL_FIST | 切换瞬间 + 持续 | 超级Whoosh + 跃迁drone(双osc失谐拍频) |
| ✋✋ DBL_OPEN | 切换瞬间(一次性) | 宏大爆炸(白噪声×突发包络) + 和弦爆发(C-E-G-B♭) |
| 👐 PINCH | 持续期间 | 能量聚集(频率扫↑) ↔ 释放(频率扫↓) 根据pinchScale调制 |

### 2.4 Graphics Module（图形模块）

#### PlanetDynamics 粒子动态（每帧均摊更新）
```
每帧处理 8000 / 20 = 400 个粒子 (index = (frameCounter + i) % total)
对每个粒子:
  originalPos = planetGeo.userData.original[i]  ← 预存原始位置
  noise = snoise(originalPos * 0.02 + globalTime * 0.3) × 1.5
  breathe = sin(globalTime * 1.2 + i × 0.001) × 0.8
  newPos = originalPos.normalize() × (50 + noise + breathe)
  planetGeo.attributes.position.setXYZ(i, newPos.x, newPos.y, newPos.z)
  // 颜色渐变 (青→蓝→紫)
  hue = (globalTime×0.02 + originalPos.y/100) % 1
  color = hsl2rgb(0.55+hue*0.2, 1.0, 0.6+0.2*sin(globalTime+i))
planetGeo.attributes.position.needsUpdate = true
```

#### BackgroundSystem 背景系统
| 元素 | 实现 | 数量/参数 |
|------|------|-----------|
| 远星层 | Points + 半径1500球分布 + 白色小点 | 2000颗, size=0.3~0.8 |
| 近星层 | Points + 半径1200球分布 + 青蓝紫色 | 800颗, size=1.0~2.5, 20%每帧闪烁 |
| 紫星云 | Sprite + 径向渐变贴图(紫→透明) | 3张, 位置错开, rotate随时间慢转 |
| 蓝星云 | Sprite + 径向渐变贴图(蓝→透明) | 2张, 与紫叠加 |
| 流星池 | 对象池 LineGeometry + AdditiveBlending | 池大小5, 触发间隔10~30秒随机 |
| 光晕 | Sprite + 圆形渐变贴图(青→透明) | 中心位置, 始终面向相机 |

---

## 3. 模块依赖关系图

```mermaid
graph TD
    A[animate() 循环] -->|每帧调用顺序| B[update_GameTime]
    B --> C[update_BackgroundSystem]
    C --> D[update_PlanetDynamics]
    D --> E[update_RingDynamics]
    E --> F[update_VFX]
    F --> G[update_Camera_from_cameraState]
    G --> H[update_Audio_BGM_tempo]
    H --> I[composer.render]

    J[MediaPipe_onResults] -->|~30fps异步| K[HandsManager_update]
    K --> L{手势状态变化?}
    L -->|是| M[trigger_Gesture_FX]
    M --> N[SFX_play 对应音效]
    M --> O[VFX_play 对应视觉特效]
    M --> P[update_cameraState_行为参数]
    L -->|否| Q[继续]
```

**依赖规则（无循环）：**
- State 层 → 被其他所有层读取，仅 Input 层可写 gestureState
- cameraState → 仅 Input 层写（手势映射），animate() 读
- audioState → 仅 Audio 模块读写，其他模块通过 `Mixer.playSFX(id)` 接口调用
- visualState → animate() 写 globalTime，VFX 写特效参数

---

## 4. 接口契约定义

### 4.1 音频模块对外接口
```javascript
// 初始化（必须用户手势内调用）
AudioMixer.init() → Promise<void>        // 创建AudioContext，启动BGM

// 开关
AudioMixer.toggleMute() → boolean        // 切换静音，返回当前是否静音
AudioMixer.setVolume(value: 0~1) → void

// 音效触发（手势事件调用）
AudioMixer.playGestureSFX(gestureType: string) → void   // 播放切换音
AudioMixer.startLoop(gestureType: string) → void        // 启动持续循环层
AudioMixer.stopLoop(gestureType: string) → void         // 停止循环层
```

### 4.2 手势分类器接口
```javascript
HandClassifier.classify(landmarks: Array<{x,y,z}>) → {
  type: 'FIST' | 'OPEN' | 'V' | 'OK' | 'THUMBUP' | 'UNKNOWN',
  confidence: number (0~1)
}

HandsManager.update(multiHandLandmarks: Array) → {
  current: string (G1~G8组合类型),
  left: {type, confidence, landmarks},
  right: {type, confidence, landmarks},
  changed: boolean (相对上一帧是否切换),
  pinchScale: number (0.5~2.0, 双手距离比)
}
```

### 4.3 视觉特效接口
```javascript
VFX.burst(direction: 'out'|'in', strength: 1~5) → void   // V手势/G7用
VFX.pulse() → void                                          // 点赞用
VFX.slowMotion(factor: 0.1~1.0, duration: number) → void   // OK用
VFX.warp(active: boolean) → void                           // G6双握拳跃迁
```

---

## 5. 数据流向图

```mermaid
sequenceDiagram
    participant User as 👤 用户
    participant Cam as 📷 摄像头
    participant MP as 🖐️ MediaPipe
    participant HM as  HandsManager
    participant GS as  gestureState
    participant AUD as 🔊 AudioMixer
    participant VFX as 🎨 VFX
    participant CAM as 🎥 CameraState
    participant REN as 🖼️ Renderer

    loop 每帧 animate() (60fps)
        REN->>REN: 更新visualState.globalTime++
        REN->>REN: BackgroundSystem 星空/星云/流星
        REN->>REN: PlanetDynamics 粒子脉动
        REN->>REN: RingDynamics 差速旋转
        REN->>CAM: 球坐标转相机位置
        CAM->>REN: camera.position
        REN->>REN: composer.render()
    end

    loop MediaPipe onResults (~30fps)
        Cam->>MP: 视频帧
        MP->>HM: multiHandLandmarks[]
        HM->>HM: 左右手分类 + 防抖
        HM->>GS: 更新currentGesture
        alt 手势状态Changed=true
            GS->>AUD: playGestureSFX(type)
            GS->>VFX: triggerVisualFX(type)
            GS->>CAM: 更新isFist/isOpen/slowMotion等
        end
        alt 持续手势中
            GS->>AUD: 保证Loop播放中
        end
    end

    Note over User: 首次交互(点击)
    User->>AUD: AudioMixer.init()
    AUD->>AUD: 启动BGM三层合成
```

---

## 6. 异常处理策略

### 6.1 音频异常
| 场景 | 处理 |
|------|------|
| AudioContext创建失败 | 降级：不播放声音，UI显示"音频不可用" |
| 浏览器阻止自动播放 | 已设计：首次点击启动，按钮持续可见 |
| 内存泄漏(Oscillator未释放) | stop时调用osc.disconnect()并置null，节点数监控 |

### 6.2 手势识别异常
| 场景 | 处理 |
|------|------|
| 识别抖动(每帧跳变) | hysteresisCounter防抖：连续3帧同类型才正式切换 |
| 单手识别到双手之间切换 | 双手识别优先级更高，但需连续2帧检测到双手 |
| 光线暗识别率低 | UI提示，但不干预识别逻辑（MediaPipe内部已处理） |

### 6.3 渲染异常
| 场景 | 处理 |
|------|------|
| WebGL上下文丢失 | renderer.context 'webglcontextlost' → 提示刷新 |
| FPS过低(<15持续5秒) | 自动降级：关闭流星+降低粒子动态更新频率(1/40) |
| 窗口缩放 | onWindowResize：camera/renderer/composer 全更新 |

### 6.4 全局兜底
```javascript
window.addEventListener('error', (e) => {
  loadingEl.style.display = 'block';
  loadingEl.innerHTML = '运行出错: ' + e.message + '<br>请刷新页面';
});
```

---

## 7. 设计可行性验证

### 7.1 技术可行性清单
| 模块 | 验证 | 结论 |
|------|------|------|
| Web Audio 合成 BGM | Oscillator+Gain+LFO 均为标准API，Chrome 66+支持 | ✅ 可行 |
| 8种手势几何分类 | 基于landmark距离比，已在类似项目广泛验证 | ✅ 可行 |
| MediaPipe 双手 | maxNumHands=2 为官方支持配置 | ✅ 可行 |
| 粒子每帧均摊更新 | CPU占用O(n/20)，8000/20=400/帧开销极小 | ✅ 可行 |
| 星空3000 Points | Three.js Points渲染10万点也轻松 | ✅ 可行，性能充足 |
| 流星对象池5个 | 几乎零开销 | ✅ 可行 |

### 7.2 与现有系统兼容性
- ❌ 冲突点：原代码 `planetSystem.rotation.y = time * 0.1` 与新粒子独立运动冲突 → **解决**：移除整体旋转，改为让粒子原始位置包含旋转偏移
- ✅ 兼容：cameraState 球坐标计算逻辑保持不变，仅扩展字段
- ✅ 兼容：UnrealBloomPass 参数调大（赛博朋克高发光）
- ✅ 兼容：CONFIG 扩展子配置对象，不破坏原有结构

**质量门控判定：✅ 架构设计通过，可进入原子化阶段。**
