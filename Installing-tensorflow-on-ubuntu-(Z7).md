## 20170222  

Following [https://www.tensorflow.org/install/install_linux ](https://www.tensorflow.org/install/install_linux ) 

### install CUDA
Download CUDA Toolkits (1.9G)  
> $ sudo dpkg -i cuda-repo-<distro>_<version>_<architecture>.deb  
> $ sudo apt-get update  
> $ sudo apt-get install cuda

(one hour later)  
numerous warnings / no error :)

**reboot**
try nvcc -V  
try nvidia-smi

### install cuDNN
following [http://www.cnblogs.com/yaoyaoliu/p/5850993.html](http://www.cnblogs.com/yaoyaoliu/p/5850993.html)

> 下载后解压缩，转到该目录下，执行：

> sudo cp lib* /usr/local/cuda/lib64/
> sudo cp cudnn.h /usr/local/cuda/include/
> 更新软链接

> cd /usr/local/cuda/lib64/
> sudo rm -rf libcudnn.so libcudnn.so.5
> sudo ln -s libcudnn.so.5.1.3 libcudnn.so.5
> sudo ln -s libcudnn.so.5 libcudnn.so
> PS：根据你下载的cuDNN版本不同，需要对如上命令中的版本进行修改，以上展示的命令是对于cuDNN 5.1.3的。

(simply copy & paste files)