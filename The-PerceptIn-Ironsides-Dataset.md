We are pleased to release the PerceptIn Ironsides dataset captured using the [Ironsides](https://www.perceptin.io/ironsides), a high-quality device with synchronized stereo camera and IMU data, with millimeter-accuracy groundtruth from robot arm.

This data is published in:
> Feng Zheng, Grace Tsai, Zhe Zhang, Shaoshan Liu, Chen-Chi Chu, Hongbing Hu, PI-VIO: Robust and Efficient Stereo Visual Inertial Odometry using Points and Lines, International Conference on Intelligent Robots (IROS 2018). [[arxiv preprint](https://arxiv.org/abs/1803.02403)]

### Downloads
| Dataset  | ROS bag                                                                                             | Zipped                                                                                                 | Comment                              |
|----------|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------|
| PI_3030  | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_3030.bag)  | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_3030.tar.gz)  | Medium. Random motion.               |
| PI_3058  | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_3058.bag)  | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_3058.tar.gz)  | Difficult. Random motion.            |
| PI_S1_X1 | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_X1.bag) | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_X1.tar.gz) | Easy. Pure translation along X axis. |
| PI_S1_X2 | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_X2.bag) | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_X2.tar.gz) | Easy. Pure rotation along X axis.    |
| PI_S1_Y1 | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Y1.bag) | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Y1.tar.gz) | Easy. Pure translation along Y axis. |
| PI_S1_Y2 | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Y2.bag) | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Y2.tar.gz) | Easy. Pure rotation along Y axis.    |
| PI_S1_Z1 | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Z1.bag) | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Z1.tar.gz) | Easy. Pure translation along Z axis. |
| PI_S1_Z2 | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Z2.bag) | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_Z2.tar.gz) | Easy. Pure rotation along Z axis.    |
| PI_S1_R1 | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_R1.bag) | [Link](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/PI_S1_R1.tar.gz) | Medium. Random motion.               |

### Calibration and Groundtruth
* Calibration: 
  * Download link: [https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/calibration.tar.gz](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/calibration.tar.gz)  
  * Our calibration is defined with a tree structure using JSON file. IMU is the child of root. Left camera is the child of imu. And Right camera is the child of left camera. In each section, it includes id, model, calibration, transform etc. 
* Groundtruth: 
  *  Download link: [https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/groundtruth.tar.gz](https://s3-us-west-1.amazonaws.com/perceptin-ca/data/Ironsides_Dataset_Release/groundtruth.tar.gz)


