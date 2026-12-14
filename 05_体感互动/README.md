# MediaPipe 体感入门 · Hands / Face / Pose 三合一可跑样板

> 上游输入：无（独立教学样板）
> 落盘位置：`F:\workbuddy_Data\.workbuddy\MediaPipe体感入门\`
> 建立日期：2026-12-02

---

## 一、这个目录是什么

一份**可直接跑通**的 MediaPipe Tasks API 样板，覆盖手势 / 表情 / 姿态三条链路，
并示范「从 21·478·33 个关键点派生业务信号」的写法（捏合判定、眨眼系数、关节角度）。

Web 端三个模式均已用真实素材实测通过（见第五节验收记录）。

## 二、目录

```
MediaPipe体感入门/
├─ index.html               单文件应用（69 KB，自包含，双击/部署都用它）
├─ standalone.html          同 index.html，便于单独拷走
├─ 启动调试台.bat           双击入口（纯 ASCII + CRLF，转调 serve.py）
├─ serve.py                 本地服务：自动选空闲端口、开浏览器、补 MIME
│
├─ js/                      源码（打包前的模块，便于维护）
│   ├─ core.js              运行时 / 模型缓存 / 检测器 / One Euro 滤波 / 音效
│   ├─ game.js              接星星
│   ├─ avatar.js            角色驱动
│   ├─ debug.js             调试台
│   └─ main.js              外壳：模式路由、摄像头、主循环
├─ css/app.css              统一皮肤
│
├─ models/                  .task 模型（15.6 MB）
├─ vendor/                  离线 wasm 运行时（15 MB，已剔除冗余副本）
├─ python_demo/demo.py      Python 端三合一（摄像头 / 视频文件 / 录制）
├─ 拉取依赖.py               一次性拉模型 + wasm（支持 --mirror）
└─ _dev/
    ├─ build_single.py      把 js/ + css/ + shell.html 压成单文件
    ├─ shell.html           单文件的 HTML 外壳模板
    └─ qa_*.py              无头验收脚本
```

**改代码的正确姿势**：改 `js/` 或 `css/` → 跑 `python _dev/build_single.py` → 把生成的
`standalone.html` 复制成 `index.html`。直接改 `index.html` 会在下次打包时被覆盖。

## 三、怎么跑

### Web（推荐，已验证）

**双击 `启动调试台.bat`**。它会调起 `serve.py`，自动挑一个空闲端口（8000 起递增）、自动打开浏览器、
并把 `.wasm` / `.task` 的 MIME 补正。关闭那个命令行窗口即停止服务。

不要自己手敲 `python -m http.server 8000` —— 那个不带 MIME 补正，且端口被占时直接失败。

手动等价命令（不想用 bat 时）：

```bash
cd "F:\workbuddy_Data\MediaPipe体感入门交付"
python serve.py                 # 自动开浏览器
MP_NO_OPEN=1 python serve.py    # 不自动开浏览器
```

**不能双击 `index.html`** —— `file://` 下 `getUserMedia` 被浏览器安全策略禁用。

URL 参数：

| 参数 | 作用 |
|---|---|
| `?auto=1` | 免点击自动开摄像头（展厅 kiosk / 无头自检）；内嵌框架里不生效 |
| `?task=hand\|face\|pose` | 预选模式 |
| `?delegate=gpu` | 强制试 GPU（默认走 CPU，见下方说明） |
| `?src=image&task=pose&img=<url>` | 静态图模式，不依赖摄像头，`detect()` 单帧推理 |

**默认 CPU，不是 GPU。** 手/脸/姿态这三类任务 CPU 就能跑到 60–190 fps（实测 hand 173 fps、face 193 fps、pose 63 fps），
而 GPU delegate 在 iframe / WebView / 部分集显上会初始化卡死，反而拖时间。要试 GPU 显式加 `?delegate=gpu`。

静态图建议用官方素材（`Access-Control-Allow-Origin: *`，跨域可读）：

```
https://storage.googleapis.com/mediapipe-assets/portrait.jpg   人像，face/pose 都能出结果
https://storage.googleapis.com/mediapipe-assets/victory.jpg     V 手势
https://storage.googleapis.com/mediapipe-assets/thumb_up.jpg    竖大拇指
```

### Python

```bash
python -m pip install mediapipe opencv-python numpy
cd python_demo
python demo.py --task hand
python demo.py --task pose --record out.mp4
```

> Python 端本机**未安装 mediapipe，未做运行验证**，仅通过语法编译检查。
> Web 端与 Python 端 API 语义一致，代码可互为参照。

## 四、三种模式

合并后在**同一个页面**里用顶部三个标签切换（也支持键盘 1 / 2 / 3）：

| 标签 | 用途 |
|---|---|
| **接星星** | 体感小游戏（默认）。手掌控制挡板接星星，张开手掌→挡板变宽，握拳→打掉炸弹。60 秒一局，连击翻倍计分。`?demo=1` 可无摄像头演示。 |
| **角色** | 体感角色驱动。Pose 33 点做骨骼重定向（固定骨长）+ One Euro 滤波，控制一个 Canvas 小人。 |
| **调试** | 调试台。三模型切换，看关键点、眨眼/张嘴系数、关节角度。用来排查"为什么识别不到"。 |

`game.html` / `avatar.html` / `legacy-debug.html` 是合并前的独立页面，保留备查，实际用不到。

### 小游戏的实现要点

- **掌心位置** = 腕(0) + 四个掌指关节(5/9/13/17) 的均值，比单用指尖稳得多
- **张开度** = 五指指尖到掌心的平均距离 ÷ 手掌尺度（腕到中指根），用比例而不是绝对值，人离镜头远近不影响判定
- **横坐标映射** `nx = (cx-0.5)*1.7+0.5` —— 放大 1.7 倍让手不用伸到画面边缘，再 clamp 留边界余量
- **漏接不扣命**，只断连击；**被炸弹击中才扣命**。手部追踪偶发丢帧时不至于冤枉玩家
- 音效用 Web Audio 现场合成，无音频素材依赖

## 五、为什么在「预览面板」里点开会一直加载

这是环境限制，不是页面坏了。WorkBuddy 的预览面板用单文件静态服务，实测：

| 路径 | 预览面板返回 | 正常 http 服务返回 |
|---|---|---|
| `index.html` | 200 | 200 |
| `vendor/vision_bundle.mjs` | **404** | 200 |
| `models/hand_landmarker.task` | **404** | 200 |
| `vendor/wasm/*.wasm` | 200 | 200 |

`.mjs` 和 `.task` 被拒 → 页面只能改走 CDN 下 28 MB wasm + 7.5 MB 模型，共 35 MB 过网络。
即使最后能跑也要一分多钟，且摄像头权限通常也拿不到。**所以请用 `启动调试台.bat`（本地资源直读，2 秒内出画面）。**

页面现在会自动识别这种情况：检测到 `file://` 或内嵌框架，直接把原因和正确入口写在画面中央，
按钮固定在「启动摄像头」不自动触发。所有加载环节都带超时（导入 10 s / wasm 初始化 40 s / 模型下载 150 s / 初始化 45 s），
超时即报错并把按钮切成「重试」——不会再出现「点了没反应、也不知道在等什么」。

## 六、合并版与分享链接

双击 **`启动调试台.bat`** 打开的就是 `index.html`——**一个 69 KB 的自包含文件**，
三个标签切换（接星星 / 角色 / 调试），共用同一个 wasm 运行时和模型缓存，
切换模式不会重新下载，只有首次进入某个模式才加载对应模型。

单文件里所有 JS 和 CSS 都内联了，没有任何外部 `<script src>`。
资源加载走「本地优先 → CDN 回退」：同目录有 `models/` `vendor/` 就用本地（秒开），
单独拷走发给别人时自动走 CDN（能跑，但要等下载）。

```
index.html      外壳 + 三个标签（= app.html 的内容）
js/core.js      运行时 / 模型缓存 / 检测器 / One Euro 滤波 / 音效
js/game.js      接星星
js/avatar.js    角色驱动
js/debug.js     调试台
css/app.css     统一皮肤
legacy-debug.html  合并前的独立调试台（保留备查）
```

**在线分享**：<https://motion-lab-32795.app.workbuddy.host/?sharecode=5DRUPKPB2N>

链接必须带 `?sharecode=...`，去掉会 403。首次打开要下约 21 MB（wasm 14 MB + 手部模型 7.5 MB），
实测约 1.1 MB/s、30 秒左右，之后浏览器会缓存。

**为什么必须公网 HTTPS**：浏览器只在 HTTPS 或 localhost 下允许 `getUserMedia`。
把 `http://192.168.x.x:8000` 发给同局域网的人，他们打开后摄像头会直接被拒——
这不是配置问题，是浏览器安全策略，绕不过去。

体积上做过一次裁剪：`vendor/wasm/` 里原本有 `vision_wasm_internal.wasm` 和
`vision_wasm_module_internal.wasm` 两份 14 MB 副本，`FilesetResolver` 实际只用前者。
删掉后者后 vendor 从 28 MB 降到 15 MB，实测功能不受影响。

## 七、API 迁移对照（重点）

2023-03-01 起 Google 把 Solutions 标为 legacy；**mediapipe ≥ 0.10.30（2025 年底）直接从 Python 包里删掉了 `mp.solutions`**。
网上多数教程仍是旧写法，照抄必报 `module 'mediapipe' has no attribute 'solutions'`。

| 场景 | 已废弃 | 现行 |
|---|---|---|
| 包 | `@mediapipe/hands`、`@mediapipe/face_mesh`、`@mediapipe/pose` | `@mediapipe/tasks-vision`（单一包，含全部视觉任务） |
| 初始化 | `new Hands({locateFile})` | `HandLandmarker.createFromOptions(vision, {...})` |
| 运行时 | `locateFile` 指 wasm | `FilesetResolver.forVisionTasks(wasmDir)` |
| 推理 | `hands.send({image})` + `onResults` 回调 | `detectForVideo(video, ts)` / `detect(img)` **同步返回** |
| 结果字段 | `results.multiHandLandmarks` | `result.landmarks` |
| 结果字段 | `results.multiFaceLandmarks` | `result.faceLandmarks` |
| Python | `mp.solutions.hands.Hands()` | `vision.HandLandmarker.create_from_options()` |

现行包版本：`@mediapipe/tasks-vision@1.2.3`（npm latest，2026-11 发布）。

## 八、验收记录（2026-12-02 实测）

环境：Edge headless + 假摄像头 / 静态图，`_dev/qa_shot.py` 驱动。

| 项 | 结果 |
|---|---|
| 离线包加载（`vendor/vision_bundle.js` + `wasm/`） | 通过，无需 CDN |
| 本地模型加载（`models/*.task`，走 `modelAssetBuffer`） | 三模型全部通过，日志显示「模型已载入 N MB」 |
| 手势 · `victory.jpg` | 检出 1 手，骨架 21 点贴合，判定「V 手势」✓ |
| 手势 · `thumb_up.jpg` | 检出 1 手，判定「竖大拇指」✓ |
| 表情 · `portrait.jpg` | 检出 1 脸，轮廓贴合，微笑系数 95% ✓ |
| 姿态 · `portrait.jpg` | 检出 1 人，肘 90°/71°、肩线 −2.3°，下半身可见度 34% 标记「外推值」✓ |
| 摄像头视频链路 | 960×720，CPU delegate 下 hand 173 / face 193 / pose 63 fps |
| `file://` 环境 | 画面中央显示「入口不对：file:// 协议」+ 正确入口，不启动加载 ✓ |
| 内嵌 iframe 环境（`_dev/mock_preview.py` 模拟） | 显示「你正在内嵌预览框里打开它」，按钮不自动触发 ✓ |
| 超时兜底 | 人为触发失败后按钮变「重试」，不再永久「加载中」✓ |
| **小游戏 · demo 模式** | 375 分 / x7 连击，接取、炸弹、粒子、飘分、引导线全部触发，零 JS 报错 ✓ |
| **小游戏 · 摄像头链路** | 假摄像头进预览窗，倒计时 / 生命 / 生成节奏正常，无手时显示「把手举到镜头前」✓ |
| 角色驱动 | Pose 33 点重定向，待机呼吸动画与举手跳跃彩蛋均触发 ✓ |

## 九、坑位清单

1. **`file://` 取不到摄像头** —— 必须 http 或 localhost，这是最常见的第一个坑。
2. **预览面板只认常规扩展名** —— `.mjs` / `.task` 返回 404，页面会静默回退 CDN，表现成「点了不动」。
3. **所有 await 都要设超时** —— 否则一次卡住的请求就让按钮永久停在「加载中」，用户无法区分「慢」和「死」。
4. **模型下载不要塞进 `createFromOptions`** —— 用 `modelAssetBuffer` 自己 fetch，才能显示进度、单独设超时。
5. **默认别用 GPU delegate** —— 无头 / iframe / 部分集显上会卡十几秒，CPU 完全够跑。
6. **`await video.onloadedmetadata` 会永久挂起** —— video 带 `autoplay` 时元数据可能已就绪，事件不再触发。改用 `if (video.readyState < 1) await …addEventListener(..., {once:true})`。本样板已修。
7. **时间戳必须单调递增** —— `detectForVideo` 的第二个参数是毫秒时间戳，回退会抛错。
8. **`HandLandmarker.HAND_CONNECTIONS` 在 1.x 上不保证存在** —— 骨架连线自己写常量表，最稳。
9. **半身入镜时下半身关键点是外推值** —— 用 `landmark.visibility` 过滤（阈值 0.5），并在 UI 上标出不可信，不能当真实测量。
10. **468 点面 mesh 全量绘制会掉帧** —— 采样绘制（每 6 点画 1 个）+ 只画外轮廓。
11. **`numHands` / `numFaces` 影响性能** —— 单人手势用 `numHands: 1` 比 2 快约 30%。
12. **Windows 批处理不能用 UTF-8 + 中文** —— cmd 按本地代码页解析 .bat，UTF-8 中文会让命令被拆错
    （实测把 `cd /d "%~dp0"` 拆成 `p0"` 当命令执行，`start` 那行整行被吞）。且行尾必须是 CRLF，
    纯 LF 会让多行黏连。本目录的 bat 已改成纯 ASCII + CRLF，中文提示全部移到 `serve.py` 打印。
13. **Windows 上 `0.0.0.0:8000` 被占时，`127.0.0.1:8000` 仍能 bind 成功** —— 两个服务抢同一端口，
    请求随机分流。选端口前必须先 `connect_ex` 探测，不能靠 bind 失败来判断。
14. **`allow_reuse_address = True` 在 Windows 上是陷阱** —— 它允许绑定已被监听的端口。
15. **国内网络** —— `storage.googleapis.com` 可达但慢（实测约 0.9 MB/s，7.5 MB 模型约 8 s）；wasm 包走 `registry.npmmirror.com` 最快。

## 十、重跑命令

```bash
# 重新拉取依赖（若删除 models/ 或 vendor/）
python 拉取依赖.py
python 拉取依赖.py --only hand
python 拉取依赖.py --mirror https://你的代理/

# 无头验收（需先起 http.server 于 8765 端口）
python _dev/qa_shot.py "http://127.0.0.1:8765/index.html?src=image&task=hand&img=https%3A%2F%2Fstorage.googleapis.com%2Fmediapipe-assets%2Fvictory.jpg" "_qa_hand.png" 10
```

## 十一、选型备忘

| 需求 | 选它 | 理由 |
|---|---|---|
| 手 / 脸 / 姿态任一项，实时，跨端 | **MediaPipe Tasks** | 一个包全包，Web + Python + 移动端同语义，延迟低 |
| 多人姿态估计（学术对比 / 高精度离线） | OpenPose | 多人、遮挡场景更稳；但重、慢、部署麻烦 |
| 仅需人脸识别 + 情绪分类（服务端批处理） | DeepFace | 封装了识别模型，几行出结果；不适合实时驱动 |
| 老项目在 `@mediapipe/hands` 上 | 迁移到 tasks-vision | legacy 已冻结，不再修 bug |

`HandTrack.js`、`face-api.js` 的历史价值主要在于「2019–2021 年没有更好的浏览器端方案」。
站在 2026 年，两者的精度、维护状态、关键点粒度都劣于 MediaPipe Tasks，新项目不建议再选。
