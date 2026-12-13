# Muataz Yahya

**Robotics & AI Engineering student · [HIT Shenzhen](https://en.hitsz.edu.cn/) · Year 2**

[Portfolio](https://muatazy.github.io/) · [Download CV](https://muatazy.github.io/resume/Muataz-Yahya-en.pdf) · [Email](mailto:muataz7705@gmail.com) · [简体中文](README.zh.md) · [العربية](README.ar.md)

I’m looking for a robotics software or embedded systems internship in Shenzhen. I use C++ to study motion, Python to analyze sensor data and JavaScript to make the models interactive.

## Can a change in lighting fool an inspection model?

[Replay the misclassification](https://muatazy.github.io/lab/vision/index.html?lang=en&example=miss) · [Inspect the test](https://github.com/muatazy/hitsz-robotics-ai-labs/blob/92c4843cb93c5876f84b25032c3d67f92fd95785/tests/vision.test.js)

The part has a through-hole. The model calls it solid. Set **Horizontal offset** to zero and watch the prediction change. The fixed sampling regions explain why alignment matters.

[![Logistic regression correctly classified 400 of 400 standard images and 311 of 400 stress images.](focus.svg)](https://muatazy.github.io/lab/vision/index.html?lang=en&example=miss)

## Six simulations · [Source and tests](https://github.com/muatazy/hitsz-robotics-ai-labs)

These are AI-assisted learning projects with synthetic inputs. The automated suite has 56 tests. My independent replication and hardware testing are still pending.

- [Machine vision](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/vision) · Compare logistic regression with two brightness rules. In a 400-image stress test, the model flagged 89 through-holes as solid.
- [Two-link robot arm](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/arm) · Explore the two elbow configurations. A grid test checks 3,721 targets for each branch. · [Move the arm](https://muatazy.github.io/lab/arm/index.html?lang=en)
- [C++ robotics fundamentals](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/cpp) · Check a frame transform, integrate wheel speeds and limit PID output.
- [Differential drive](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/drive) · Compare straight, curved and in-place motion with the exact planar solution. · [Run](https://muatazy.github.io/lab/index.html?lang=en&mode=drive)
- [PID lab](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/pid) · Adjust gains and compare tracking error with overshoot on a simulated plant. · [Run](https://muatazy.github.io/lab/index.html?lang=en&mode=pid)
- [Sensor data lab](https://github.com/muatazy/hitsz-robotics-ai-labs/tree/92c4843cb93c5876f84b25032c3d67f92fd95785/sensors) · Measure the trade-off between noise reduction and lag in Python.

## What I’m studying next

I want to test how delays in camera and sensor readings affect feedback control. I’m also interested in motion planning and embedded systems.

I’ve helped organize student events and coordinated with Chinese companies and individuals. I speak Arabic and English and am learning Chinese.

[Contact me](mailto:muataz7705@gmail.com) · [Portfolio source](https://github.com/muatazy/muatazy.github.io) · [Reproduction notes](https://github.com/muatazy/hitsz-robotics-ai-labs/blob/92c4843cb93c5876f84b25032c3d67f92fd95785/docs/ownership.md)
