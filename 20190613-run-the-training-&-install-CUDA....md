鬼知道我经历了什么...
### Install CUDA
1. remove everything  
use every command you found to **remove** the current driver or CUDA or anything related to Nvidia
including:
```
(To remove CUDA Toolkit)
sudo apt-get --purge remove "*cublas*" "cuda*"
(To remove NVIDIA Drivers)
sudo apt-get --purge remove "*nvidia*"
(I also did)
sudo apt remove --autoremove nvidia-*
sudo apt autoremove
(and cd into /usr/local see any remain)
```
2. Before restart  
Reminding that your computer might **need an Nvidia driver** to **boot** properly, so my choice is to install one after clean everything, in "Software and Updates" -> Other Drivers  
This ppa seems helpful to get some opensource new drivers
```
sudo add-apt-repository ppa:graphics-drivers/ppa
```
3. restart and before install CUDA  
**THINK AGAIN WHAT VERSION YOU NEED** to satisfy other packages such as **tensorflow**

4. install the CUDA following the official documents and install cuDNN

* links might be useful  
https://askubuntu.com/questions/1077061/how-do-i-install-nvidia-and-cuda-drivers-into-ubuntu  
https://developer.nvidia.com/cuda-10.0-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=deblocal
https://docs.nvidia.com/cuda/archive/10.0/cuda-installation-guide-linux/index.html#runfile-uninstallation
https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#removing-cuda-tk-and-driver