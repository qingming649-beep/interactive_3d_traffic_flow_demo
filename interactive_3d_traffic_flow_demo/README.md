# 3D 交通流模拟 Demo

一个基于 Three.js 的交互式 3D 十字路口交通流模拟系统。

## 功能特性

### 🚗 交通模拟
- **3D 场景**：完整的十字路口 3D 场景，包含道路、车道线、停止线
- **红绿灯系统**：红黄绿三色灯，带黄灯过渡
- **车辆生成**：随机从四个方向生成车辆，生成速度可调节
- **智能驾驶**：
  - 车辆会在红灯前停车等待
  - 保持安全距离，防止追尾
  - 绿灯后按顺序启动通过
  - 排队时不重叠

### 🎛️ 控制面板
- **车辆生成速度**：0.5 - 5 辆/秒可调
- **红绿灯周期**：10 - 60 秒可调
- **车辆速度**：1 - 10 可调
- **安全距离**：1 - 5 单位可调
- **优先主干道模式**：开启后东西向绿灯时间 ×1.5，南北向 ÷1.5
- **重置模拟**：一键清除所有车辆，重置红绿灯状态

### 📊 实时统计
- 当前车辆数
- 已通过车辆数
- 平均等待时间
- 平均速度
- 整体拥堵程度（低/中/高/严重）
- 各方向排队车辆数（带颜色提示）

### 🔧 调试功能
- **调试面板**：
  - 红绿灯实时状态和剩余时间
  - 车辆详细统计（总数量、行驶中、等待中、已通过）
  - 各方向排队长度
  - 性能指标（FPS、平均等待时间、最大等待时间）
  - 事件日志
- **控制台输出**：所有事件同时输出到浏览器控制台，带颜色区分

### 🖱️ 交互控制
- 鼠标拖动旋转视角
- 滚轮缩放场景

## 代码结构

代码采用模块化设计，分为以下 8 个独立模块：

| 模块 | 文件名 | 功能描述 |
|------|--------|----------|
| **Config** | index.html:590-617 | 配置与常量定义 |
| **DebugManager** | index.html:622-780 | 调试管理器（调试面板、日志、FPS） |
| **SceneManager** | index.html:785-888 | 场景与渲染管理 |
| **RoadManager** | index.html:893-1009 | 道路与环境创建 |
| **TrafficLightManager** | index.html:1014-1355 | 红绿灯管理（状态、切换、时间分配） |
| **VehicleManager** | index.html:1360-1515 | 车辆管理（生成、移除、排队） |
| **StatsManager** | index.html:1755-1869 | 统计管理（数据计算、UI更新） |
| **UIController** | index.html:1874-1955 | UI控制（事件监听、用户交互） |
| **App** | index.html:1960-2008 | 主程序（初始化、主循环） |

### 关键交通逻辑

#### 1. 安全距离控制
```javascript
// 安全距离 = 车辆长度 + 最小安全距离
const safeDistance = 1.5 + Config.safeDistance; // 1.5是车身长度

if (distanceToAhead < safeDistance) {
    shouldMove = false;
}
```

#### 2. 红绿灯状态判断
```javascript
// 红灯和黄灯都需要停车
isRedLight(direction) {
    const isEastWest = direction === 'east' || direction === 'west';
    
    if (isEastWest) {
        return this.eastWest.current === 'red' || this.eastWest.current === 'yellow';
    } else {
        return this.northSouth.current === 'red' || this.northSouth.current === 'yellow';
    }
}
```

#### 3. 优先主干道时间分配
```javascript
// 基础绿灯时间 = 周期 - 黄灯时间
const baseGreenTime = Config.lightCycle - Config.yellowTime;

// 优先模式下：
// 主干道绿灯 = 基础时间 × 1.5
// 次干道绿灯 = 基础时间 ÷ 1.5
const mainRoadGreen = Config.priorityMode ? baseGreenTime * Config.mainRoadMultiplier : baseGreenTime;
const sideRoadGreen = Config.priorityMode ? baseGreenTime / Config.mainRoadMultiplier : baseGreenTime;
```

#### 4. 车辆排队逻辑
```javascript
// 红灯区域内的停车逻辑
if (isRedLight && stopLineDistance < 10 && stopLineDistance > 0) {
    // 检查前方是否有车辆
    const vehicleAhead = VehicleManager.getVehicleAhead(this);
    
    if (vehicleAhead) {
        // 前方有车辆，保持安全距离
        const distanceToAhead = VehicleManager.getDistanceToVehicle(this, vehicleAhead);
        if (distanceToAhead < safeDistance) {
            shouldMove = false;
        }
    } else if (stopLineDistance < 2) {
        // 前方没有车辆，但接近停止线
        shouldMove = false;
    }
}
```

## 快速开始

### 方法 1：直接打开 HTML 文件
1. 下载或克隆项目到本地
2. 双击打开 `index.html` 文件
3. 浏览器将自动加载并运行

### 方法 2：使用本地服务器（推荐）
由于浏览器安全策略，某些功能可能需要通过 HTTP 访问。

**使用 Python 3：**
```bash
# 进入项目目录
cd interactive_3d_traffic_flow_demo

# 启动本地服务器
python -m http.server 8000

# 打开浏览器访问
# http://localhost:8000/index.html
```

**使用 Node.js（http-server）：**
```bash
# 安装 http-server（如果未安装）
npm install -g http-server

# 进入项目目录
cd interactive_3d_traffic_flow_demo

# 启动服务器
http-server -p 8000

# 打开浏览器访问
# http://localhost:8000/index.html
```

**使用 VS Code Live Server 插件：**
1. 在 VS Code 中安装 "Live Server" 插件
2. 右键点击 `index.html` 文件
3. 选择 "Open with Live Server"

## CDN 备用方案

本项目使用 CDN 加载 Three.js 库。如果默认 CDN 加载失败，可以尝试以下方案：

### 当前使用的 CDN
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
```

### 备用 CDN 源

如果 `cdnjs.cloudflare.com` 无法访问，可以替换为以下源：

#### 方案 1：jsDelivr CDN
```html
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"></script>
```

#### 方案 2：unpkg CDN
```html
<script src="https://unpkg.com/three@0.128.0/build/three.min.js"></script>
```

#### 方案 3：百度静态资源 CDN（国内备用）
```html
<script src="https://code.bdstatic.com/npm/three@0.128.0/build/three.min.js"></script>
```

### 本地加载方案

如果所有 CDN 都无法访问，可以下载 Three.js 到本地：

1. **下载 Three.js**
   - 官方网站：https://threejs.org/
   - GitHub：https://github.com/mrdoob/three.js/releases

2. **文件结构**
   ```
   interactive_3d_traffic_flow_demo/
   ├── index.html
   ├── lib/
   │   └── three.min.js
   └── README.md
   ```

3. **修改 HTML 引用**
   ```html
   <!-- 替换 CDN 引用 -->
   <!-- <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script> -->
   
   <!-- 使用本地文件 -->
   <script src="./lib/three.min.js"></script>
   ```

### 错误处理

代码已内置 CDN 加载失败检测：
- 如果 Three.js 加载失败，页面会显示友好的错误提示
- 错误提示中包含备用 CDN 地址和本地下载方案
- 详细错误信息会输出到浏览器控制台

## 调试指南

### 启用调试面板
1. 运行项目
2. 点击页面顶部的 "🔧 调试面板" 按钮
3. 调试面板将显示在统计面板右侧

### 调试面板内容

#### 1. 红绿灯状态
- **东西向状态**：当前灯色（绿/黄/红）
- **东西向剩余**：距离下次切换的秒数
- **南北向状态**：当前灯色
- **南北向剩余**：距离下次切换的秒数
- **优先模式**：是否开启优先主干道
- **主干道绿灯时长**：优先模式下的绿灯时间
- **次干道绿灯时长**：优先模式下的绿灯时间

#### 2. 车辆统计
- **总车辆数**：当前场景中的车辆总数
- **正在行驶**：当前处于移动状态的车辆数
- **正在等待**：当前处于停车等待状态的车辆数
- **已通过**：成功通过路口的车辆总数

#### 3. 各方向排队长度
- 北、南、东、西四个方向的排队车辆数

#### 4. 性能指标
- **FPS**：当前帧率（低于30时显示黄色警告）
- **平均等待时间**：已通过车辆的平均等待时间
- **最大等待时间**：已通过车辆的最大等待时间

#### 5. 事件日志
- 时间戳 + 事件类型 + 消息
- 事件类型：info（蓝色）、warning（黄色）、error（红色）、success（绿色）

### 浏览器控制台

所有事件同时输出到浏览器控制台（F12 打开开发者工具）：

```javascript
// 示例输出
[14:32:15] [INFO] 生成车辆: 方向=east, 总车辆数=5
[14:32:18] [WARNING] 车辆停车: 方向=east, 原因=红灯, 距离停止线=1.8
[14:32:25] [WARNING] 红绿灯切换: 东西向 绿灯→黄灯
[14:32:28] [WARNING] 红绿灯切换: 东西向 黄灯→红灯, 南北向 红灯→绿灯
[14:32:28] [INFO] 车辆启动: 方向=north, 等待了=8.5秒
[14:32:30] [SUCCESS] 车辆通过路口: 方向=south, 等待时间=0.0秒
```

### 调试技巧

1. **观察车辆行为**：
   - 打开调试面板，查看 "正在等待" 数量变化
   - 观察红绿灯切换时车辆是否按顺序启动
   - 检查安全距离设置是否合理

2. **验证优先模式**：
   - 开启优先主干道模式
   - 观察调试面板中的 "主干道绿灯时长" 和 "次干道绿灯时长"
   - 确认东西向绿灯时间确实是南北向的 2.25 倍（1.5 × 1.5）

3. **性能优化**：
   - 观察 FPS 指标
   - 如果 FPS 过低，尝试降低车辆生成速度
   - 或者降低车辆速度

## 技术栈

- **Three.js r128**：3D 渲染引擎
- **原生 JavaScript**：无框架依赖，模块化设计
- **HTML5 Canvas**：WebGL 渲染
- **CSS3**：UI 样式和动画

## 浏览器兼容性

推荐使用以下现代浏览器：

| 浏览器 | 版本要求 |
|--------|----------|
| Chrome | 60+ |
| Firefox | 55+ |
| Safari | 12+ |
| Edge | 79+ |

需要支持 WebGL 2.0 的浏览器。

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！

## 版本历史

### v1.1.0 (当前版本)
- 代码模块化重构，分离为 8 个独立模块
- 细化交通逻辑：安全距离、排队不重叠、顺序通过
- 明确优先主干道模式的绿灯时长分配
- 添加调试面板和控制台验证输出
- 添加 CDN 备用方案和错误处理
- 创建详细的 README 文档

### v1.0.0
- 初始版本
- 基础 3D 场景和交通模拟
- 基本控制面板和统计显示
