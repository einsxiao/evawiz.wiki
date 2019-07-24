Welcome to the evawiz wiki!

基于Cuda-C和OpenMP的科学计算框架。高可读性，简洁易编写易调试；一份代码两种模式，原生Cuda性能。提供更直接易用的矩阵数据结构，科学数据处理支持，灵活的输入输出及计算调度控制，让精力用在计算而不是编程上。

EVAWIZ开发语言为Cuda-C，尝试为科学计算代码提供交流沟通方法，使研究者能够以非常小的成本将他人的计算程序复用而不必阅读理解其代码。 EVAWIZ为科学计算的特殊性做编程上的改进与抽象，使得研究工作者们能够不必关心有关程序语言本身的复杂性和其技术上的特殊性。

EVAWIZ提供提供便利的IO和流程控制辅助功能和接口，使得用户只需要关心具体的计算任务。

EVAWIZ同时提供GPU和多线程计算的代码抽象，使得用户只需要很少的代码就能实现高性能的并行或者Gpu程序，而并用关心数据或者是具体代码细节问题。

EVAWIZ也尝试提供沟通各种计算工具的机制。譬如可以在EVA脚本中，直接调用Matlab，获得计算结果，并将其用于其他模块的计算输入。

GPU并行pragma:

  Matrix arr;
  arr.Init(2,3,3);
  arr= 3.14;
  cout<<arr<<endl;
  arr.HostToDevice();
#pragma evawiz launch kernel<<<i:3,j:3>>>(Matrix mat:arr)
  {
    mat(i,j)*=i*10+j;
  }
  arr.DeviceToHost();
  cout<<arr<<endl;