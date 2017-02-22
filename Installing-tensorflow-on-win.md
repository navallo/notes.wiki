## 20170222

Following tutorial on _https://www.tensorflow.org/install/install_windows_  
reported _tensorflow-1.0.0-cp35-cp35m-win_x86_64.whl is not a supported wheel on this platform._  

Following _http://stackoverflow.com/questions/42266094/tensorflow-1-0-windows-64-bit-anaconda-4-3-0-error_  
`Apparently python 3.5 is very important. Since the latest Anaconda3 distribution is 3.6, you have to do this:`

`> conda create -n tensorflow python=3.5`

`and it seems the 1.0 package is available on pip now, so you can just do this:`

`..> activate tensorflow`
`...> pip install tensorflow-gpu`
`Collecting tensorflow-gpu`
  `Downloading tensorflow_gpu-1.0.0-cp35-cp35m-win_amd64.whl (43.1MB)`
    `100% |################################| 43.1MB 31kB/s`
`Collecting protobuf>=3.1.0 (from tensorflow-gpu)`
`...`

`I've successfully run the 'hello world' commands in the python 3.5 shell and tf.__version__ shows as '1.0.0'`