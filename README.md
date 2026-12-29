# Fuchin’s SignalLab

[打开示波器首页](https://fuchinwang33-beep.github.io/signal-lab/)　·　[信号与系统九章讲义](https://fuchinwang33-beep.github.io/signal-lab/#/study/1)

示波器开机后，点击机身软键或屏幕周围的名称，在液晶屏上预览目标页面。按 **F6** 或 **回车** 确认，液晶屏会放大到整个窗口，再进入所选页面。按 **Esc** 可在转场中撤回。

| 机身按键 | 键盘 | 预览页面 |
| --- | --- | --- |
| F1 | 1 | 信号与系统九章讲义 |
| F2 | 2 | 傅里叶分析 |
| F3 | 3 | 采样与频谱 |
| F4 | 4 | 数字通信 |
| F5 | 5 | 章节自测 |
| F6 | 6 或回车 | 确认进入 |

点击 **MENU** 或按 **M** 切换到仪器模式，选择波形、调节旋钮、切换通道和查看测量值，按空格可停止或继续采集。支持 WebGL 2 的设备可以使用三维机身，其他设备也可以用二维视图操作面板。

## 信号与系统

先认识波形和系统，再从卷积走到频域，最后用复频率和复平面分析系统的响应与稳定性。每章都可以切换到例题、练习和自测，拖动图中的滑块可以同步观察数值和曲线的变化。

| 章节 | 主要内容 |
| --- | --- |
| [一　信号与系统基础](https://fuchinwang33-beep.github.io/signal-lab/#/study/1) | 时间坐标、能量与功率、阶跃与冲激、系统性质 |
| [二　线性时不变系统与卷积](https://fuchinwang33-beep.github.io/signal-lab/#/study/2) | 冲激响应、卷积和、卷积积分、微分方程与差分方程 |
| [三　傅里叶级数](https://fuchinwang33-beep.github.io/signal-lab/#/study/3) | 谐波分解、周期脉冲、吉布斯现象、平均功率 |
| [四　连续时间傅里叶变换](https://fuchinwang33-beep.github.io/signal-lab/#/study/4) | 脉冲与频谱、变换性质、频率响应 |
| [五　离散时间傅里叶变换](https://fuchinwang33-beep.github.io/signal-lab/#/study/5) | 离散频率、周期频谱、频谱取样、序列滤波 |
| [六　系统的时域与频域特性](https://fuchinwang33-beep.github.io/signal-lab/#/study/6) | 相位与失真、群延迟、理想与实际滤波器 |
| [七　采样与通信](https://fuchinwang33-beep.github.io/signal-lab/#/study/7) | 采样重建、混叠、载波、调制与解调 |
| [八　拉普拉斯变换](https://fuchinwang33-beep.github.io/signal-lab/#/study/8) | 收敛带、零极点、部分分式、反馈与初始状态 |
| [九　Z 变换](https://fuchinwang33-beep.github.io/signal-lab/#/study/9) | 收敛环、单位圆、序列反演与系统实现 |

按 **Ctrl + K** 或 **⌘ + K** 搜索概念和公式，点击每节标题后可以从地址栏复制直达链接。先独立完成练习，再展开解答核对过程，打印时当前页面会一并显示解答。

自测选择和外观偏好保存在当前浏览器中，禁用本地存储时仍可阅读和作答。

## 运行方式

这是完整的静态网站。离线使用时请保留根目录与所有资源文件，在解压目录运行本机静态服务器，例如使用 Python 3 执行 `python -m http.server 8080 --bind 127.0.0.1`，在浏览器打开 http://127.0.0.1:8080/ 。

[组件与字体许可](THIRD_PARTY_NOTICES.txt)　·　[楷体许可](type/OFL.txt)
