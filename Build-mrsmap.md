# Dependencies

The source code has been tested on Ubuntu Linux 14.04 LTS Trusty Tahr and the following third party libraries which must be installed in this order:

1. **CMake**  
**Version:** 2.8.12.2  
**Website:** [http://www.cmake.org/](http://www.cmake.org/)  
**Ubuntu/Debian:** `sudo apt-get install cmake`

2. **PCL - Point Cloud Library**  
**Version:** 1.7  
**Website:** http://pointclouds.org/    
**Ubuntu/Debian:**   
    `sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl`  
    `sudo apt-get update`  
    `sudo apt-get install libpcl-all`
 
3. **GSL - GNU Scientific Library**  
**Version:** 1.16  
**Website:** http://www.gnu.org/software/gsl/  
**Ubuntu/Debian:** `sudo apt-get install libgsl0-dev`

4. **TBB - Threading Building Blocks**  
**Version:** 4.2  
**Website:** https://www.threadingbuildingblocks.org/  
**Ubuntu/Debian:** `sudo apt-get install libtbb-dev`

5. **OpenCV**  
**Version:** 2.4.8  
**Website:** http://opencv.org/  
**Ubuntu/Debian:** `sudo apt-get install libopencv-dev`

6. **Boost**  
**Version:** 1.54.0.1  
**Website:** http://www.boost.org/  
**Ubuntu/Debian:** `sudo apt-get install libboost-all-dev`

7. **CSparse**  
**Version:** 1:4.2.1-3  
**Ubuntu/Debian:** `sudo apt-get install libsuitesparse-dev`

8. **G2O**   
`http://github.com/RainerKuemmerle/g2o`  
Follow the instructions in the README.
If you have trouble with compatibility of g2o, you can try out rev 67d5fa7:

    `git clone http://github.com/RainerKuemmerle/g2o`

    `cd g2o`

    `git checkout 67d5fa7`

9. **OctreeLib**  
`https://github.com/ais-hilgert/octreelib.git`  
Follow the instructions in the README.

# Build
Compiling can be done by the following commands:
* `mkdir build`
* `cd build`
* `cmake ../`
* `make`
* `sudo make install`  (optional! dont use with catkin)

