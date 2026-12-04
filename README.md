# Grand Luxury Tree v17.6.5 🎄

单文件 HTML 圣诞树：Three.js 粒子场景 + MediaPipe 手势控制 + 手机端适配。

- 线上地址：https://56656n.github.io/christmas-tree-v17.6/
- 源码来源：https://github.com/Hwescon/christmas-tree-v17.6 （基于飞书文档《12.13号圣诞树代码🎄V17.6版本》整理）
- 本仓库改动：CDN 换为 `fastly.jsdelivr.net`、字体换为飞书自托管镜像，提升国内加载成功率

## 玩法

- 电脑：鼠标拖标题、空格聚合、Z 散开、X 抓照片、方向键旋转；滑杆调装饰密度与雪花
- 手机：单指拖动画布旋转、双指捏合缩放，底部按钮切换 聚合 / 散开 / 抓图 / 镜头 / 设置
- 手势（张开手掌=散开、握拳=聚合、捏合=抓照片）需要授权摄像头，人距屏幕 20–30cm、光线充足
- 依赖外网 CDN（three@0.160、@mediapipe/tasks-vision@0.10.3、Google Fonts 镜像），首次加载需联网
