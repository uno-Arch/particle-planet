# TODO - 手势粒子星球优化 待办与补充事项

> **生成时间**: 2026-07-29  
> **优先级说明**: 🔴 高（必须先处理）/ 🟡 中（建议处理）/ 🟢 低（可按需）

---

## 🔴 必须先处理的事项（1项）

### ✅ 实机验收与验证
**操作指引：**
1. 在 **Chrome/Edge 最新版** 中双击打开 `c:\Users\黄天祎\Desktop\粒子动效\index.html`
2. 允许摄像头权限，等待画面出现
3. **点击屏幕任意位置**（重要！浏览器策略，必须才会启动BGM）
4. 逐条测试 8 种手势，对照下表观察：

| 手势 | 预期视觉 | 预期音效 | 是否通过 ▢ |
|------|----------|----------|-----------|
| ✊ 握拳 | 相机加速远离 | Whoosh冲+引擎循环 | ▢ |
| ✋ 张开 | 相机慢慢靠近 | 吸气声+引力循环 | ▢ |
| ✌️ 剪刀V | 粒子向外爆散 | 上行5音电子音 | ▢ |
| 👌 OK | 画面变亮+冷色叠层+变慢 | 空灵琶音+延迟回响 | ▢ |
| 👍 点赞 | 中心青色光环扩散 | 低音3次+激光尾音 | ▢ |
| ✊✊ 双拳 | 星星变长条+跃迁感 | 超级Whoosh+失谐 | ▢ |
| ✋✋ 双张 | 复位视角+最大爆发 | 白噪声爆炸+和弦 | ▢ |
| 👐 聚拢张开 | 星球缩放0.5~2倍 | 频率随缩放升降 | ▢ |
| 背景观察 | 30秒内看到≥2次流星划过 | 偶发（无音效） | ▢ |
| 背景观察 | 可见紫/蓝/青 星云团 | — | ▢ |
| 背景观察 | 星星2层视差(近大远小+近快) | — | ▢ |

> 💡 实机过程中请同时观察：FPS (Chrome DevTools Performance → FPS meter) / 是否卡顿 / 有无 Console Error

---

## 🟡 建议处理的优化（3项）

### 🎵 1. BGM 听感微调（按个人偏好）
**现象：** Web Audio 合成的"星际穿越风格"与实际 Hans Zimmer 原声在听感上有差距（受限于纯Osc合成能力）。

**可选操作：**
- **方案A：调参数**（推荐，最快）
  打开 `index.html` 搜索 `CONFIG.audio`，调整：
  ```javascript
  bgmDroneGain: 0.12,   // 调大 → 更低沉
  bgmPadGain: 0.08,     // 调大 → 更饱满
  bgmArpGain: 0.05,     // 调大 → 更有节奏感
  ```
  每次调整后刷新页面试听。

- **方案B：替换为真实MP3**（需您提供音频文件）
  1. 将 `Interstellar Main Theme.mp3` 放入项目目录
  2. 替换 AudioMixer._startBGM() 内 Osc 为：
     ```javascript
     const audio = new Audio('./Interstellar.mp3');
     audio.loop = true;
     audio.crossOrigin = 'anonymous';
     const src = ctx.createMediaElementSource(audio);
     src.connect(bgmGain);
     audio.play();
     ```
  3. 好处：100% 还原电影原声
  4. 注意：版权仅限个人使用

### ✌️ 2. 手势识别阈值调教（按您的环境光线/手型）
**现象：** 某些手势（尤其 OK / V / 点赞）可能在特定环境光下手型识别不稳定。

**操作指引：**
1. 打开 index.html 搜索 `CONFIG.gesture`
2. 常见调教项：
   ```javascript
   foldedThreshold: 1.15,   // 握拳判定，若误判握拳调高到1.2；漏判调低到1.1
   okDistanceRatio: 0.22,   // OK判定，拇指食指距离，误判OK调低到0.18；漏判调高到0.26
   thumbExtendedRatio: 1.25,// 拇指伸展判定，漏判点赞调低到1.2
   hysteresis: 3,           // 防抖帧数，若跳变严重调到5（但更迟钝）
   ```
3. 每次改 0.03~0.05 幅度，刷新后反复做该手势验证

### 🎨 3. 冷色调 VS 暖色调 切换（可选）
**背景：** 您选择了"冷色调赛博朋克"，若偶尔想回味原版暖橙：

**操作指引：**
- 改星球色调：搜索 `hue = 0.52 + 0.24 *` 改成 `hue = 0.05 + 0.15 *`（暖橙区间）
- 改星环：搜索 `0xff00aa` 改 `0xffffff`；`0xaa00ff` 改 `0xffffff`
- 改星云：打开 `_createNebula` 把 col 数组 `[0.33,0,0.67]` 等改成暖色系（如橙色`[0.8,0.3,0]`）

---

## 🟢 按需增强（4项，非必须）

### 1️⃣ 本地环境部署（解决浏览器摄像头权限问题）
**现象：** `file://` 协议打开时个别浏览器限制摄像头。
**操作指引：**
```powershell
# 项目目录下执行（已启动在8080）
cd c:\Users\黄天祎\Desktop\粒子动效
python -m http.server 8080
# 然后浏览器打开 http://localhost:8080/index.html
```

### 2️⃣ 加入 FPS / 手势调试面板
Chrome DevTools 已内置 FPS 面板。如需常驻显示：
- 在 `#ui-layer` 中追加 DOM + rAF 读取 `performance.now()` 计算 FPS
- 或在 animate() 内加 console.timeEnd 调试（5秒一次）

### 3️⃣ 备份与版本管理
```powershell
# 建议复制一份 index.html 命名为 index_v2_cyberpunk_20260729.html
Copy-Item "c:\Users\黄天祎\Desktop\粒子动效\index.html" "c:\Users\黄天祎\Desktop\粒子动效\index_v2_cyberpunk_$(Get-Date -Format 'yyyyMMdd').html"
```

### 4️⃣ 导出为.exe桌面应用（可选）
如需分享给朋友的无浏览器版本：
- 使用 Electron 包装：npm i -D electron + 简单 main.js 加载本地 index.html
- 或使用 NW.js 更简单：nw.exe 目录下直接运行
- 打包后体积约 120~150MB

---

## 📋 快速检查清单（启动前）
- [ ] Chrome / Edge 浏览器版本 ≥ 90
- [ ] 电脑有可用摄像头 + 光线充足
- [ ] 首次点击屏幕解锁音频
- [ ] 摄像头权限允许
- [ ] 关闭大量其他Chrome标签页（保证性能）

## ❓ 遇到问题找谁
| 问题 | 解决方式 |
|------|----------|
| 全白屏 / Loading 卡住 | 检查 Console 报错，或重启浏览器 |
| 摄像头打不开 | 系统设置 → 隐私 → 摄像头 → 允许Chrome访问 |
| 没声音 | **再点屏幕** + 检查系统音量 + 右上🔊是否被静音 |
| 手势识别不准 | 见上方 🟡-2 阈值调教 |
| 卡顿 FPS < 20 | 关闭流星(搜 `_spawnMeteor` 注释调用)；或 particleCount 从8000改4000 |

> 🔧 **如需我协助调参数/修bug/加新功能**，直接在本会话继续描述即可，我会接手处理！
