# SYSH5000 Canteen V2.1
本版本独立于 V2；V2 保留不动。GitHub Pages 未发布本次变更。

## 使用
双击 dist/index.html，推荐 Chrome / Edge，按 F11 或点击 Fullscreen。资源内嵌于一个 HTML，无需后端。
非演示页滚轮/方向键翻页。SD0 点击紫色 Main Process 或 Enter System 进入 SD1。演示内滚轮锁定；用透明区域热点、图中过程或 12 步时间线操作。Fit 完整适配，Expand 展开检查。Finish Demonstration 回到结论并恢复全局导航。
Model State、Explore/Presentation、Pause/Resume、Reset、Next/Back 保留。

## V2.1 变更
- SD0 独立入口，仅保留精简导航，不展示时间线。
- 演示时隐藏全局底栏，压缩讲解控制区。
- OPM 面板仅保留标题、原图、紧凑查看控制；删除过程按钮组、说明卡和对象标签。
- 所有 OPM 根据容器宽高和原图比例动态适配，无默认内部滚动。
- 删除场景浮动区域按钮与说明文字，保留透明热点和最终编号标牌；SD1.1 子区域控制移至底边。
- System Context 左侧 Purpose、右侧四行；放大组件标题，删除重复说明。
- 结论保留三个问题、原字号和限制；问题置顶、精简答案居中。
- 合照下加入 Head、Secretary、Speaker 姓名及 December 1, 2026。

## 验证
1920×1080 与 1366×768 均实际检查六图适配、中央过程入口、透明热点、镜头聚焦、播放控制、滚轮锁定、Finish、返回演示和新增页面内容。无关键控制台错误。evidence/browser-checks.json 保存结果，gallery.html 浏览截图。
TypeScript、生产构建、模型验证通过。evidence/baseline-check.json 确认动画、模拟、时间线、镜头、图像及封面/问题组件与 V2 一致。
未故意改变任何动画行为，未加入 V2.1 明确推迟的功能。

## 尚未验证 / 已知限制
浏览器工具禁止 file://，因此双击及真正断网运行未实测。生产包以单 HTML 内嵌资源构建并经本地 HTTP 检查，不能据此宣称断网实测通过。
触控板硬件、手机布局、真实课堂投影未专门验证；本轮目标为上述两个桌面尺寸。
素材原有分辨率不变，细节可使用 Expand。Qian (2021) 的完整书目信息仍未提供。模型演示数量不代表实测成效。

## 修改内容
src/config/presentation.ts：姓名、日期、页面内容。
src/presentation/Slides.tsx 与 presentation.css：页面布局。
src/components/OPCloudViewer.tsx：查看器；src/config/opcloud.ts 与 diagramGeometry.json：原图映射。
src/config/zones.ts、objectAnimations.ts、simulation.ts、timeline.ts：本轮保留。

## 开发
npm install
npm run dev
npm run build
node scripts/validate-model.mjs
模型测试中的素材一致性检查使用原始 D:/HKUST(GZ)/SYSH5000/final_project 路径。

