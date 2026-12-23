[raymondkkxx/graduation-project](https://github.com/raymondkkxx/graduation-project)





[1. STM32写字机-立创开源广场-链接](https://oshwhub.com/xuuuu404/stm32-writing-machine?jspm=hub.ss.lb.gc4&jlc_vid=FFBXBldTQQNXUlBRFgVaAgIHEwQLUgUFQVFWVVNSTwcxVlNfT1FdX1JWTllaVjsOAxUeFF5JWBYZEEoBGA4JCwFIFA4DSDsOAxUeFF5JWA4dDxMOAgNABAsLSAsDWgwTFU8JBA%3D%3D "null")

C语言、嵌入式C、单片机、STM32、STM32F407、STM32CubeMX、STM32CubeIDE、HAL库、ARM GCC、FreeRTOS、LVGL、Grbl、G-code、串口通信、UART、GPIO、TIM定时器、PWM、中断、FSMC、I2C、EEPROM、AT24C64、ILI9341、XPT2046、触摸屏驱动、触摸校准、步进电机控制、舵机控制、TMC2209、运动控制、轨迹规划、CoreXY运动学、限位开关、回零、上位机联调、PCB、原理图、硬件调试、ST-Link、示波器、逻辑分析仪、机械结构、SolidWorks

项目源码: https://github.com/Hui404/CoreScribe


如果做这个的话, 打算照着开源的把基础功能跑通（CoreXY结构+步进电机+舵机+串口收G代码），自己重新画一遍主控板PCB（把电源隔离、滤波和接口按自己焊接习惯改一下）。后续改进的话，想加个蓝牙或Wi-Fi模块，能直接用手机发字脱机写；再把触摸屏的LVGL界面自己改改，加上暂停续写、速度微调的功能。

[2. 桌面暖手神器-轻量级暖风机 - 立创开源硬件平台-链接](https://oshwhub.com/em_16x/emdh-desktopheater?jspm=hub.ss.lb.gc635&jlc_vid=FFBXBldTQQNXUlBRFgVaAgIHEwQLUgUFQVFWVVNSTwcxVlNfT1FaV1BVQFdaUztWKAkaExQVTU5BCBcOAAkbBUoFGAxRDQlbHxQMSRcV "null")

- **主控**：STM32F103CBT6

- **供电**：Type-C 5 V@2 A

- **显示**：1.14 寸 135×240 TFT 屏，抗锯齿 UI

- **交互**：美上美 SIQ 编码器，旋转 + 短按 + 长按

- **外壳**：嘉立创FA商城铝合金外壳- **安全**：NTC 温度检测 + 主动限流


这个复刻起来最简单，但感觉直接做的话工作量可能不太够本科毕设。如果做这个方向，我打算加点东西：比如改用PID恒温控制、加个温湿度传感器和倾倒断电/人体感应（人走了自动停），或者连个Wi-Fi用手机远程控温。

[3. 数字图传遥控器系统 - 立创开源硬件平台-链接](https://oshwhub.com/phantom001/limerc3-1_release?jspm=hub.ss.lb.gc844&jlc_vid=FFBXBldTQQNXUlBRFgVaAgIHEwQLUgUFQVFWVVNSTwcxVlNfT1FaV1BVQFdaUztWKAkaExQVTU5BCBcOAAkbBUoFGAxRDQlbHxQMSRcV "null")

一款基于STM32的迷你数字图传遥控器系统，由遥控器和接收机两部分构成：

- 遥控器由用户手持

- 接收机放置于被遥控的小车上（如车模玩具等）

- 接收机可通过Mult-BUS接口输出遥控器摇杆信息到小车，以实现控制小车运动功能，目前支持以下协议输出：

  - DBUS

  - SBUS

  - PP

  - DEBUG

接收机上包含一枚摄像头，可采集前方画面并通过接收机回传到遥控器屏幕，并流畅地显示。
遥控器UI界面采用LVGL9.3图形库搭建，搭配特殊优化的驱动，可实现流畅的过渡动画以及不低于60帧每秒的屏幕刷新率 空旷无干扰环境可实现40米稳定图传。



涉及双板联调、无线图传和摄像头，调试难度比写字机大不少。打算先查清楚原项目用的具体芯片好不好买、好不好焊，能复刻的话，准备自己再配个简易小车底盘演示，在遥控器屏幕上加上小车电量、信号强度或者丢包率显示，最后测试不同距离和隔墙情况下的图传帧率和延迟。