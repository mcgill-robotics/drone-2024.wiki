Here are the steps to install OpenCV 4 onto Ubuntu!

##  Step 1: Install OpenCV 4 dependencies on Ubuntu
Go onto Ubuntu and open a terminal
1. First we are going to update our system
    ```
    $ sudo apt-get update
    $ sudo apt-get upgrade
    ```

2. Next we're going to install developer tools:
    ```
    $ sudo apt-get install build-essential cmake unzip pkg-config
    ```

3. Next we will install a handful of image and video I/O libraries. These libraries will enable us to load images from disk as well as read video files.
    ```
    $ sudo apt-get install libjpeg-dev libpng-dev libtiff-dev
    $ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
    $ sudo apt-get install libxvidcore-dev libx264-dev
    ```

4. Install GTK for our GUI backend
    ```
    $ sudo apt-get install libgtk-3-dev
    ```

5. Install two packages which contain mathematical optimizations for OpenCV
    ```
    $ sudo apt-get install libatlas-base-dev gfortran
    ```

6. Install Python 3 development headers
    ```
    $ sudo apt-get install python3-dev
    ```

## Step 2: Download OpenCV 4
Now we are going to actually download OpenCV.

1. Do this to download both `opencv` and `opencv_contrib` code
    ```
    $ cd ~
    $ wget -O opencv.zip https://github.com/opencv/opencv/archive/4.0.0.zip
    $ wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.0.0.zip
    ```

2. Unzip the archives:
    ```
    $ unzip opencv.zip
    $ unzip opencv_contrib.zip
    ```

3. We are also going to rename the directories:
    ```
    $ mv opencv-4.0.0 opencv
    $ mv opencv_contrib-4.0.0 opencv_contrib
    ```

## Step 3: Configure your Python 3 virtual environment for OpenCV 4

1. Install pip, a Python Package manager
    ```
    $ wget https://bootstrap.pypa.io/get-pip.py
    $ sudo python3 get-pip.py
    ```

2. Install `virtualenv` and `virtualenvwrapper` which allow us to create and manage Python virtual environments
    ```
    $ sudo pip install virtualenv virtualenvwrapper
    $ sudo rm -rf ~/get-pip.py ~/.cache/pip
    ```

3. To finish the install of these tools, we need to update our `~/.bashrc` file:
    ```
    $ echo -e "\n# virtualenv and virtualenvwrapper" >> ~/.bashrc
    $ echo "export WORKON_HOME=$HOME/.virtualenvs" >> ~/.bashrc
    $ echo "export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3" >> ~/.bashrc
    $ echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.bashrc
    ```

4. Now source the `~/.bashrc` file:
    ```
    $ source ~/.bashrc
    ```

5. Next we will create your OpenCV 4 + Python 3 virtual environment by creating a Python 3 virtual environment named `cv`:
    ```
    $ mkvirtualenv cv -p python3
    ```

6. Let's verify that we're in the `cv` environment by using the `workon` command:
    ```
    $ workon cv
    ```

7. Install NumPy:
    ```
    $ pip install numpy
    ```

## Step 4: CMake and compile OpenCV 4 for Ubuntu
For this step, we're going to setup our compile with CMake followed by running `make` to actually compile OpenCV. This is going to be the most time consuming step.

1. Navigate back to your OpenCV repo and creat + enter a `build` directory:
    ```
    $ cd ~/opencv
    $ mkdir build
    $ cd build
    ```

2. Now let's run CMake to configure the OpenCV 4 build:
    ```
    $ cmake -D CMAKE_BUILD_TYPE=RELEASE \
	-D CMAKE_INSTALL_PREFIX=/usr/local \
	-D INSTALL_PYTHON_EXAMPLES=ON \
	-D INSTALL_C_EXAMPLES=OFF \
	-D OPENCV_ENABLE_NONFREE=ON \
	-D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
	-D PYTHON_EXECUTABLE=~/.virtualenvs/cv/bin/python \
	-D BUILD_EXAMPLES=ON ..
    ```
Once CMake finishes, it's important that you inspect the output. Your output should look similar to the one below:

![](https://pyimagesearch.com/wp-content/uploads/2018/06/install-opencv-ubuntu-cmake.jpg)

Take a second to ensure that the `Interpreter` points to the correct Python 3 binary. Also check that `numpy` points to our NumPy package which is installed inside the virtual environment.

![](https://pyimagesearch.com/wp-content/uploads/2018/08/opencv4-ubuntu-nonfree.png)

Also be sure to check the CMake output to ensure that the `Non-free algorithms` will be installed.

3. Compile OpenCV 4:
    ```
    $ make -j4
    ```

4. Install OpenCV 4 with two additional commands:
    ```
    $ sudo make install
    $ sudo ldconfig
    ```

## Step 5: Link OpenCV 4 into your Python 3 virtual environment

1. Before we make a symbolic link to link OpenCV 4 into our Python virtual environment, let's determine our Python version:
    ```
    $ workon cv
    $ python --version
    Python 3.8
    ```

2. At this point, your Python 3 bindings for OpenCV should reside in the following folder:
    ```
    $ ls /usr/local/python/cv2/python-3.8
    cv2.cpython-35m-x86_64-linux-gnu.so
    ```
**The line that is outputed from 2. will look a bit different than what is shown above. Make sure that when you write the second line in 3. that it matches the output from 2.**

3. Let's rename them to simply `cv2.so`:
    ```
    $ cd /usr/local/python/cv2/python-3.8
    $ sudo mv cv2.cpython-35m-x86_64-linux-gnu.so cv2.so
    ```

4. Sym-link our OpenCV `cv2.so` bindings into our `cv` virtual environment:
    ```
    $ cd ~/.virtualenvs/cv/lib/python3.8/site-packages/
    $ ln -s /usr/local/python/cv2/python-3.8/cv2.so cv2.so
    ```

## Step 6: Test your OpenCV 4 install on Ubuntu
Let's do a quick sanity test to make sure everything is ready to go:
    ```
    $ workon cv
    $ python
    >>> import cv2
    >>> cv2.__version__
    '4.0.0'
    >>> quit()
    ```

If you see that you have version 4.0.0 installed, then YAYYYY it worked.