We are pleased to release the PerceptIn Ironsides dataset captured using the [Ironsides](https://www.perceptin.io/ironsides), a high-quality device with synchronized stereo camera and IMU data, with millimeter-accuracy groundtruth from robot arm.

This data is published in:
> Feng Zheng, Grace Tsai, Zhe Zhang, Shaoshan Liu, Chen-Chi Chu, Hongbing Hu, PI-VIO: Robust and Efficient Stereo Visual Inertial Odometry using Points and Lines, International Conference on Intelligent Robots (IROS 2018). [[arxiv preprint](https://arxiv.org/abs/1803.02403)]

Our calibration is defined with a tree structure using JSON file. IMU is the child of root. Left camera is the child of imu. And Right camera is the child of left camera. In each section, it includes id, model, calibration, transform etc. 


