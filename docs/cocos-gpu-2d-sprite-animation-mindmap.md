# Cocos Creator 2D Sprite · GPU 动画方案脑图

> 场景：大量相同小图 · 纯视觉效果 · 无点击交互  
> 动画维度：移动 · 缩放 · 颜色 · 透明度 · 旋转  
> 目标：用 GPU 分担 CPU，替代「每 Sprite 一个 Node + 脚本/Tween」

---

## Mermaid 脑图（可视化）

```mermaid
mindmap
  root((Cocos 2D GPU Sprite 动画))
    可行性结论
      高度可行
      推荐 Instancing + Vertex Shader
      不必依赖 Compute Shader
      小游戏 WebGL 可落地
    核心思路
      一个 DrawCall 批渲染 N 个实例
      CPU 只传 time 与少量全局参数
      每实例参数存 GPU Buffer
      顶点 Shader 算最终 Transform
    动画维度 GPU 实现
      移动
        曲线表 curveId + t
        或 keyframe 纹理采样
      缩放
        instance scaleXY
        或 time 曲线 scale t
      旋转
        instance angle
        或切线方向 auto-rotate
      颜色
        instance color RGB
        或 palette 索引
      透明度
        instance alpha
        与颜色共用 RGBA
    数据层
      曲线控制点 Texture1D / UBO
      实例 Buffer
        curveId phase speed
        scale rotation
        colorRGBA spawnTime
      全局 Uniform
        uTime uDeltaTime
        曲线总数 实例总数
    渲染层 Cocos
      Custom Effect
        USE_INSTANCING
        顶点 Shader 算 matWorld
        片元 Shader 乘 vertexColor
      单 MeshRenderer
        共用 Quad Mesh
        共用 Material
        setInstancedAttribute 或自定义 Buffer
      可选 Custom Assembler
        2D 批处理扩展
    与引擎组件对比
      不用 ParticleSystem
        路径需确定性
      不用每节点 Animation
        CPU 随数量线性涨
      不用 Tween 逐对象
        改 instance 参数即可
    CPU 仍负责
      初始化实例数据
      出生 死亡 回收 instanceId
      全局 time 倍速 暂停
      资源加载 贴图 atlas
    平台策略
      原生 iOS Android
        Instancing 首选
        3.8+ 可选 Compute 进阶
      H5 WebGL
        顶点 Shader 方案
      微信小游戏
        控制 instance 上限
        压 DrawCall 优先
    实施步骤
      1 定 instance 数据结构
      2 写 Effect 五维动画
      3 编辑器导出曲线 JSON
      4 运行时上传 GPU 一次
      5 单组件驱动 uTime
      6 真机 Profile 对比 CPU
    风险与规避
      超 instancing 上限
        分批多 DrawCall
      混用材质贴图
        同图或 atlas 同格
      调试困难
        可视化 curve gizmo
      与 UI 层级
        独立 Layer 渲染
```

---

## 文本脑图（详细展开）

```
Cocos Creator 2D Sprite · GPU 动画方案
│
├── 【可行性结论】✅ 高度可行
│   ├── 纯效果、无交互 → 无需射线检测 / 触摸组件，架构更简单
│   ├── 图小且相同 → 单 Texture + GPU Instancing 极合适
│   ├── 曲线简单 → 顶点 Shader 内 evalCurve() 即可，无需物理模拟
│   ├── 五维动画（位移/缩放/旋转/颜色/透明度）→ 均可写入 per-instance 或由 time 驱动
│   └── 优先方案：Instancing + Custom Effect（非 Compute，性价比最高）
│
├── 【问题定义】
│   ├── 现状痛点
│   │   ├── N 个 Sprite = N 个 Node → 每帧 CPU 改 Transform
│   │   ├── N 个 DrawCall → 批处理困难
│   │   └── 粒子系统 → 难以精确路径 + 五维属性编排
│   └── 目标
│       ├── CPU：O(1) 级每帧开销（传 time + 偶尔改 buffer）
│       └── GPU：并行计算所有 instance 的最终顶点位置与颜色
│
├── 【总体架构】
│   │
│   ├── 数据流
│   │   ├── 离线/启动时
│   │   │   ├── 曲线控制点 → Float32Array / Texture
│   │   │   ├── 实例初始参数 → Instanced Buffer
│   │   │   └── SpriteFrame / Atlas → Material 主贴图
│   │   └── 运行时每帧
│   │       ├── CPU：material.setProperty('uTime', t)
│   │       └── GPU：VS 读 instance + curve → 输出 gl_Position + v_color
│   │
│   └── 渲染对象（推荐单节点）
│       ├── 1 × Mesh（Unit Quad，UV 0~1）
│       ├── 1 × Material（Custom Effect，USE_INSTANCING）
│       ├── 1 × MeshRenderer（instanceCount = N）
│       └── 0 × 独立 Sprite Node（不创建 N 个子节点）
│
├── 【五维动画 · GPU 实现映射】
│   │
│   ├── 1. 移动（Position）
│   │   ├── 方案 A：曲线驱动（推荐）
│   │   │   ├── instance: curveId, phase, speed, direction
│   │   │   └── VS: t = fract((uTime * speed + phase) * dir); pos = bezier(curveId, t)
│   │   └── 方案 B：关键帧纹理
│   │       ├── 烘焙 posX/posY 到 RGBA 纹理（按 instance 行 × 时间列）
│   │       └── VS: sample(keyframeTex, instanceRow, time)
│   │
│   ├── 2. 缩放（Scale）
│   │   ├── instance: baseScaleX, baseScaleY
│   │   ├── 可选：scaleCurveId → VS 内 scale *= evalCurve1D(t)
│   │   └── 局部空间：先 scale 顶点，再 rotate，再 translate
│   │
│   ├── 3. 旋转（Rotation）
│   │   ├── instance: angleOffset（弧度）
│   │   ├── 可选：autoRotate → angle = atan2(curveTangent) + offset
│   │   └── VS: 2×2 旋转矩阵作用于 quad 局部坐标
│   │
│   ├── 4. 颜色（Color）
│   │   ├── instance: colorR, colorG, colorB（0~1）
│   │   ├── 可选：colorOverLife 曲线（1D 纹理）
│   │   └── FS: finalColor = texColor * v_color * u_tint
│   │
│   └── 5. 透明度（Opacity）
│       ├── instance: alpha（0~1）
│       ├── 可选：fadeIn/fadeOut 曲线绑定 life t
│       └── FS: finalColor.a *= v_color.a；需开启混合 Blend SRC_ALPHA
│
├── 【Instance 数据结构建议】
│   │
│   ├── 最小集（每实例 16~24 float）
│   │   ├── curveId          // 使用哪条路径
│   │   ├── phase            // 时间相位偏移
│   │   ├── speed            // 沿曲线速度
│   │   ├── scaleX, scaleY   // 基础缩放
│   │   ├── rotation         // 基础旋转（或 autoRotate 标志位）
│   │   └── colorR, colorG, colorB, alpha
│   │
│   └── 曲线表（全局，所有 instance 共享）
│       ├── 每条曲线：4~8 个控制点（2D 贝塞尔 / Catmull-Rom）
│       ├── 存储：uniform vec4 u_curves[MAX] 或 data texture
│       └── 简单折线：segment 起点终点数组即可
│
├── 【Cocos Creator 落地要点】
│   │
│   ├── Effect 编写
│   │   ├── #pragma define-meta USE_INSTANCING
│   │   ├── 顶点属性：a_instanced_* 放在 USE_INSTANCING 宏内
│   │   ├── VS：组装 matWorld，传递 v_color 到 FS
│   │   └── FS：采样 u_mainTexture，乘 v_color
│   │
│   ├── Instancing 开启
│   │   ├── Material 勾选 USE_INSTANCING
│   │   ├── MeshRenderer.setInstancedAttribute(...) 设置 per-instance 数据
│   │   └── 同 Mesh + 同 Material → 引擎自动合批
│   │
│   ├── 2D 特有注意
│   │   ├── 使用正交相机；VS 输出需匹配 Cocos 坐标系（Y 轴方向）
│   │   ├── 渲染队列 / priority 与背景、UI 分层
│   │   └── 若必须用 Sprite 组件：考虑 CustomAssembler 批量提交（进阶）
│   │
│   └── 版本建议
│       ├── Creator 3.x（3.5+ Instancing 成熟；3.8+ 可选 Compute 扩展）
│       └── 2.x：可用自定义 Shader + 手动合并顶点，Instancing 支持较弱 → 优先 3.x
│
├── 【Compute Shader 定位（可选，非必须）】
│   ├── 适用：instance > 1万 且每帧在 GPU 更新整块 position buffer
│   ├── 限制：仅 Custom Render Pipeline；小游戏 WebGL 通常不可用
│   └── 本方案（纯曲线 + 五维属性）→ 顶点 Shader 足够，不建议第一步上 Compute
│
├── 【CPU 职责边界】
│   ├── ✅ 做
│   │   ├── 加载贴图、创建 Material、上传曲线表
│   │   ├── 初始化 / 回收 instance 槽位
│   │   ├── 每帧 setProperty('uTime')
│   │   └── 可选：LOD / 分块（超出上限时分多个 MeshRenderer）
│   └── ❌ 不做
│       ├── 逐 instance 设置 node.position / scale / angle
│       ├── 逐 instance Tween 或 Animation 组件
│       └── 逐 Sprite 独立 DrawCall
│
├── 【实施路线图】
│   │
│   ├── Phase 0 · 验证（1~2 天）
│   │   ├── 100 个 instance，仅移动（单曲线）
│   │   └── Profile：CPU ms、DrawCall、FPS
│   │
│   ├── Phase 1 · 五维齐全
│   │   ├── 加入 scale / rotation / color / alpha
│   │   └── 多 curveId + phase 编排
│   │
│   ├── Phase 2 · 工具链
│   │   ├── 编辑器脚本：曲线 → JSON → 运行时加载
│   │   └── instance 配置表（Excel/JSON 导出）
│   │
│   └── Phase 3 · 规模与平台
│       ├── 分批 Instancing（如每批 500~2000）
│       ├── 小游戏真机压测
│       └── 与美术流程对齐（atlas、预烘焙关键帧可选）
│
├── 【性能预期（经验值，需真机验证）】
│   ├── 500~2000 instance · 1 DrawCall · CPU 几乎恒定
│   ├── 5000+ instance · 仍可行，关注 fill-rate（小图过多 overdraw）
│   └── 对比 N 个 Node：CPU 通常可降一个数量级以上
│
└── 【风险清单】
    ├── 不同贴图 / 不同 Material → Instancing 失效 → 统一 atlas
    ├── instance 属性格式与 Shader 声明不一致 → 对齐 GFXFormat
    ├── 旋转 + 缩放顺序错误 → 约定 TRS 顺序并在 VS 注释
    └── 颜色空间 → 线性/伽马与 Cocos 默认一致
```

---

## 最小 Effect 逻辑伪代码（参考）

```glsl
// Vertex Shader 核心（概念）
#pragma define-meta USE_INSTANCING

#if USE_INSTANCING
  in float a_curveId;
  in float a_phase;
  in float a_speed;
  in vec2  a_scale;
  in float a_rotation;
  in vec4  a_color; // rgba
#endif

uniform float uTime;

vec2 evalCurve(float id, float t) {
  // 从曲线表采样，贝塞尔或折线
  return curvePosition;
}

void main() {
  float t = fract(uTime * a_speed + a_phase);
  vec2 center = evalCurve(a_curveId, t);
  vec2 local = a_position.xy * a_scale;
  local = rot2D(a_rotation) * local;
  vec2 world = center + local;
  gl_Position = cc_matProj * cc_matView * vec4(world, 0.0, 1.0);
  v_uv = a_texCoord;
  v_color = a_color;
}
```

```typescript
// 运行时驱动（概念）
update(dt: number) {
  this._time += dt;
  this.material.setProperty('uTime', this._time);
  // 无 N 次 node.setPosition / setScale / setRotation
}
```

---

## 相关文档

- [Cocos Creator · Instanced Attributes](https://docs.cocos.com/creator/3.8/manual/en/shader/instanced-attributes.html)
- [Cocos Creator · Compute Shader（进阶）](https://docs.cocos.com/creator/3.8/manual/en/shader/compute-shader.html)
- [Cocos Creator · MeshRenderer / Instancing](https://docs.cocos.com/creator3d/manual/en/engine/renderable/model-component.html)

---

## 文档信息

| 项 | 值 |
|----|-----|
| 适用引擎 | Cocos Creator 3.x（2D Sprite 纯效果） |
| 交互 | 无（无点击、无碰撞） |
| 动画 | 移动 · 缩放 · 旋转 · 颜色 · 透明度 |
| 推荐方案 | GPU Instancing + Custom Effect 顶点动画 |
| 结论 | **可行，且为当前场景最优路径之一** |
