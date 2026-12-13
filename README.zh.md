# Muataz Yahya

**[哈尔滨工业大学（深圳）](https://en.hitsz.edu.cn/) · 机器人与人工智能工程 · 大二**

[个人网站](https://muatazy.github.io/zh.html) · [下载简历](https://muatazy.github.io/resume/Muataz-Yahya-zh.pdf) · [发邮件](mailto:muataz7705@gmail.com) · [English](README.md) · [العربية](README.ar.md)

我正在深圳寻找机器人软件或嵌入式系统实习机会。我用 C++ 学习运动建模，用 Python 分析传感器数据，并用 JavaScript 实现交互式仿真。

## 为什么模型把有通孔的零件判成了实心件？

[重现误判](https://muatazy.github.io/lab/vision/index.html?lang=zh&example=miss) · [查看测试](https://github.com/muatazy/hitsz-robotics-ai-labs/blob/92c4843cb93c5876f84b25032c3d67f92fd95785/tests/vision.test.js)

将水平偏移调到零，观察模型判断的变化。零件的位置变了，亮度采样区域却固定不动。模型在 400 张常规图像上全部判断正确，在 400 张压力测试图像上正确分类了 311 张。

## 六项仿真实验 · [源码与测试](https://github.com/muatazy/hitsz-robotics-ai-labs)

这些学习项目在 AI 辅助下完成，使用合成数据，包含 56 项自动化测试。我尚未独立复现这些实验，也未进行硬件验证。

- [机器视觉](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/vision) · 比较逻辑回归和两条亮度规则。在 400 张压力测试图像中，模型把 89 个有通孔的零件误判为实心件。
- [二连杆机械臂](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/arm) · 探索两种肘关节姿态，在 3,721 个目标点上分别检验两种逆解。 · [操作机械臂](https://muatazy.github.io/lab/arm/index.html?lang=zh)
- [C++ 机器人基础](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/cpp) · 验证坐标变换、车轮速度积分和 PID 输出限幅。
- [差速驱动模拟器](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/drive) · 将直行、转弯与原地旋转的轨迹和平面运动解析解对比。 · [运行](https://muatazy.github.io/lab/index.html?lang=zh&mode=drive)
- [PID 控制实验](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/pid) · 在仿真模型中调整增益，比较跟踪误差与超调量。 · [运行](https://muatazy.github.io/lab/index.html?lang=zh&mode=pid)
- [传感器数据实验](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/sensors) · 用 Python 量化降噪与延迟之间的取舍。

## 下一步学习计划

我想研究相机和传感器的测量延迟如何影响反馈控制，也对运动规划与嵌入式系统感兴趣。

我有组织学生活动以及与中国企业和个人协调合作的经验。我会说阿拉伯语和英语，正在学习中文。

[联系我](mailto:muataz7705@gmail.com) · [网站源码](https://github.com/muatazy/muatazy.github.io) · [学习指南](https://github.com/muatazy/hitsz-robotics-ai-labs/blob/92c4843cb93c5876f84b25032c3d67f92fd95785/docs/zh.md)
