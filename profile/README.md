<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/StarX-Space/.github/main/brand/exports/StarX-wordmark-on-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/StarX-Space/.github/main/brand/exports/StarX-wordmark-on-light.png">
    <img src="https://raw.githubusercontent.com/StarX-Space/.github/main/brand/exports/StarX-wordmark-navy.png" width="360" alt="StarX">
  </picture>
</p>

<p align="center"><strong>Open-source software for satellite mission operations.</strong></p>

<p align="center"><a href="#中文介绍">中文介绍</a> · <a href="https://github.com/StarX-Space/.github/tree/main/brand">Brand assets / 标志下载</a></p>

A satellite passes overhead in minutes. Understanding what happened during that pass can mean piecing together an orbit plot, spacecraft telemetry, and logs from a ground station. We want mission teams to be able to open one workspace, follow the pass, and share what they found.

## What we’re building

- **StarX Console** will bring a 3D orbit view, telemetry plots, and ground station events onto a shared timeline. Our first goal is to make a recorded pass easy to replay offline and share with another engineer.
- **StarX Mission API** will define a common way to query and subscribe to spacecraft measurements and ground station events. We’re designing it for teams that want to keep their own tools, from Python notebooks to existing mission control systems.

Both projects are in the design stage. We plan to publish the interface definitions, sample missions, and compatibility tests so others can build their own clients and data adapters.

## Join us

We welcome spacecraft operators, ground station teams, researchers, and developers. A useful first contribution is a question you struggle to answer during a pass. A small synthetic dataset that reproduces it is even better.

---

## 中文介绍

**StarX 是一个开发开源卫星测控软件的社区。**

卫星过境只有几分钟。事后要弄清一段遥测曲线为什么中断，值班员可能要分别查看轨道图、星上遥测和地面站日志。我们希望把这些记录放在同一条时间轴上，让下一班工程师也能重现当时的情况。

我们正在筹备两个可以独立使用的项目。

- **StarX Console** 是卫星任务工作台。我们首先想让工程师能在离线环境回放一次过境，同时查看三维轨道、遥测曲线和地面站事件。
- **StarX Mission API** 提供统一的遥测查询和事件订阅接口。团队可以保留已有的测控系统，也可以用 Python 等工具直接分析任务数据。

两个项目都处于早期阶段。我们计划公开接口定义、任务样例和兼容性测试，方便社区开发自己的客户端和数据适配器。

欢迎卫星运营人员、地面站团队、科研人员和开发者参与。你可以从一个值班时难以回答的问题开始，或用一小组模拟数据把它重现出来。
