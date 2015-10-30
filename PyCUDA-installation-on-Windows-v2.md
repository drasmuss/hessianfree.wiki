Steps to install PyCuda on Win7 64bit (works as of Nov. 2015)?

Assumes default installation locations, adjust as appropriate.

1. Install `python`, `numpy`

2. Install Visual Studio Express 2013 for Desktop (https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
  1. run visual studio once to perform initial setup

5. Go to `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin`      
  1. Rename the `x86_amd64` folder to `amd64`

7. Go into the "amd64" folder
  1. Rename `vcvarsx86_amd64.bat` to `vcvars64.bat`

7. Add the following to system path: `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\amd64;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin;C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE;`

3. Install CUDA (http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-microsoft-windows/#axzz3RTeEcNTV)
  1. ignore warning about not finding visual studio(?)

8. Go to C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.5\bin
  1. open nvcc.profile
  2. change the line starting with INCLUDES to:   
`INCLUDES        +=  "-I$(TOP)/include" "-I$(TOP)/include/cudart" "-IC:/Program Files (x86)/Microsoft Visual Studio 12.0/VC/include" $(_SPACE_)`

4. Install PyCUDA
  1. download .whl file from http://www.lfd.uci.edu/~gohlke/pythonlibs/#pycuda
  2. rename file to "...-cp27-none-win_amd64.whl" (i.e. replace the "cudaxxxx" part)
  3. pip install ...filename...

