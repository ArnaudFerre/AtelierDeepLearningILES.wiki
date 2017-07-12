# Welcome to the AtelierDeepLearningILES wiki!

## 1. Python installation

### 1.1 Via miniconda

[Miniconda](https://conda.io/miniconda.html) is a tool that allows you to easily create Python virtual environments for
your Python projects without the need to be root or to install packages system-wide.

To install it, follow these steps:

1. **Download the miniconda installation script**, for instance at the root of your home directory
```bash
$ cd ~
$ wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

2. **Install miniconda**
```bash
$ bash Miniconda3-latest-Linux-x86_64.sh
```

3. (Optional) Miniconda should have proposed you to add an extra line to your `.bashrc` file . If it is not the case or 
if you use another shell (e.g. zsh), **add the following line to your `.rc` file**
```bash
export PATH=/home/${USER}/miniconda3/bin:$PATH 
```

4. That's it! You can now create virtual environments on the fly. After having reloaded your terminal (close and open again),
follow these instructions to **create one environment for the workshop**:
```bash
$ conda create --name DP01 python
Fetching package metadata .........
Solving package specifications: .

Package plan for installation in environment /home/tourille/miniconda3/envs/DP01:

The following NEW packages will be INSTALLED:

    openssl:    1.0.2l-0     
    pip:        9.0.1-py36_1 
    python:     3.6.1-2      
    readline:   6.2-2        
    setuptools: 27.2.0-py36_0
    sqlite:     3.13.0-0     
    tk:         8.5.18-0     
    wheel:      0.29.0-py36_0
    xz:         5.2.2-1      
    zlib:       1.2.8-3      

Proceed ([y]/n)? y

#
# To activate this environment, use:
# > source activate DP01
#
# To deactivate this environment, use:
# > source deactivate DP01
#

```

5. You can now use this environment and install needed packages (and configure your IDE to use this environment)
```bash
$ source activate DP01
$ pip install keras
$ pip install gensim
$ pip install requests
$ pip install notebook
```