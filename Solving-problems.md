# **1. 설치 중 발생한 에러에 관한 자료**
   ## TTY Permission Denied Error
      $ id
      $ sudo usermod -a -G dialout <UID>
      $ id
   > 참고자료 : http://js-cristo.blogspot.kr/2012/05/tty.html?m=1
   
   ## Ubuntu Time Setting Error
      $ sudo apt-get install ntp
      $ sudo apt-get install ntpdate
      $ sudo ntpdate ntp.ubuntu.com
   > 참고자료 : https://askubuntu.com/questions/214246/how-to-fix-wrong-system-time-and-date
  
   ## SSH PowerForwarding Setting
   > 참고자료 : http://ict-nroo.tistory.com/7
  
# **2. JetsonBoard에 관한 내용**
   ## JetsonBoard ROS Install
      $ git clone https://github.com/jetsonhacks/installROSTX2.git
      $ cd installROSTX2
      $ ./installROSTX2
   > 참고자료 : http://www.jetsonhacks.com/2017/03/27/robot-operating-system-ros-nvidia-jetson-tx2/

   ## JetsonBoard Setting
   > 참고자료 : https://blog.hoonyhan.com/2017/07/01/nvidia-jetson-tx2-developer-kit-%EA%B0%9C%EB%B4%89%EA%B8%B0/

   ## JetsonBoard CSI_Camera Install
      $ cd ~/catkin_ws/src
      $ git clone https://github.com/peter-moran/jetson_csi_cam.git

      $ cd ~/catkin_workspace/src
      $ git clone https://github.com/ros-drivers/gscam.git

      $ EXTRA_CMAKE_FLAGS = -DUSE_ROSBUILD:BOOL=1 -DGSTREAMER_VERSION_1_x=On

      $ cd ~/catkin_ws
      $ catkin_make
      $ source ~/.bashrc
   > 참고자료 : https://github.com/peter-moran/jetson_csi_cam

# **3. roslaunch에 관한 내용**
   ## roslaunch Option
   > 참고자료 : http://enssionaut.com/xe/board_robotics/974

# **4. OpenCV Extra Modules에 관한 내용**
   ## OpenCV Install
   > 참고자료 : http://dejavuqa.tistory.com/117
