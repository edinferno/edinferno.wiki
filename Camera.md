# Capturing images with OpenCV on the NAO
You should replace `/usr/lib/libopencv_highgui.so.2.3.1` on the robot with [this one](https://drive.google.com/file/d/0B8FD-SqruoMxVW94a3ZZa2VlYlE/view?usp=sharing). If you are interested why keep reading.

### Recompiling OpenCV
The Linux Gentoo driver, which is running on the V4 head, has limited capabilities and using the VideoCapture class of OpenCV to capture images leads to crashes. In order to fix that a slight change of the OpenCV highgui module is required. 
First, download the OpenCV 2.3.1 from [here]( http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.3.1/OpenCV-2.3.1a.tar.bz2) with wget on the VM. Extract the archive with `tar -xvjf ./OpenCV-2.3.1a.tar.bz2` and open the file `./OpenCV-2.3.1/modules/highgui/srccap_v4l.cpp`. Now find all occurrences of  `V4L2_FIELD_ANY` (at lines 719, 1434 and 1437) and change them to `V4L2_FIELD_NONE`. This tells the V4L driver that the video is not interlaced. The `V4L2_FIELD_ANY` lets the V4L driver to decide on its own, but the gentoo implementation does not support that feature (as discussed [here](http://stackoverflow.com/questions/13922022/video4linux-is-crashing-when-start-capturing)). Now, build OpenCV as follows: <br>
`$ cd OpenCV-2.3.1` <br>
`$ mkdir build` <br>
`$ cd build` <br>
`$ cmake ./..` <br>
`$ make -j4` <br>
After completion copy the `~/OpenCV-2.3.1/build/lib/libopencv_highgui.so.2.3.1` from the virtual machine to `/usr/lib/libopencv_highgui.so.2.3.1` on the robot. Now you can capture images using the VideoCapture from either camera.
