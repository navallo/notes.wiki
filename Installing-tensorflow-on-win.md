## 20170222

Following tutorial on _https://www.tensorflow.org/install/install_windows  _
reported _tensorflow-1.0.0-cp35-cp35m-win_x86_64.whl is not a supported wheel on this platform._  

run the following scripts and get the valid whl package name:  
    import pip
    print(pip.pep425tags.get_supported())

reported Collecting tensorflow, but timeout..