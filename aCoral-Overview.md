# 1. aCoral 系统架构 
aCoral 由内核（kernel）和外围模块（Peripheral）两大部分组成。其中内核又包含中断管理系统、内存管理系统、线程管理系统和线程交互系统；外围模块包括驱动管理、图形用户界面（GUI）、文件系统和网络模块（Net）。如图所示

 <img src="https://github.com/spg-one/aCoral-riscv-cl/blob/master/doc/pic/aCoral%20architecture.png" width = "500" height = "540"/>
内核中:
* 中断管理系统负责响应并处理处理来自外部和内部的所有中断（异常），例如时钟中断、按键中断等；
* 内存管理系统负责SDRAM内存管理，包括内存的分配、回收算法的实现；
* 线程管理系统包括线程调度机制和线程调度策略两个部分，负责创建、挂起、杀死线程等操作以及按照何种策略来调度线程；
* 线程交互系统包括互斥量、信号量、邮箱、消息队列等线程间交互机制。 

外围模块目前aCoral暂时删除了文件系统、GUI，驱动管理和Net（LWIP）正在重新构建。

# 2. aCoral 文件结构
* include
  * acoral.h : aCoral对外总头文件，user文件夹下的用户应用通过包含该头文件，来使用aCoral提供的机制
  * autocfg.h : aCoral配置文件，本来是用于menuconfig图形界面配置aCoral的，现在没有图形界面了，只能手动配置
* src
  * driver : 驱动文件夹,存放系统的驱动程序
  * hal（Hardware Abstract Layer) : 硬件抽象层文件夹，将不同SOC抽象成一致的接口给内核使用。 
  * kernel : 内核文件夹 
    * include: 内核的头文件目录 
    * src: 内核的源码目录 
  * plugin : 项目扩展插件目录，比如文件系统，GUI，LWIP等等。 
  * lib : 库目录。 
  * user : 用户程序目录。 
    * user.c 中的 user_main 是用户程序的入口函数，可以在这个函数里添加自己的应用。 
  * test : 测试文件目录。主用用于内部测试。 
