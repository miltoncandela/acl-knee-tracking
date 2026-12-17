# acl-knee-tracking

Leveraging [OpenPose](https://github.com/cmu-perceptual-computing-lab/openpose) to track knee flexion angle in real-time
during a Drop Vertical Jump (DVJ) to assess Anterior Cruciate Ligament (ACL) injury risk. The system consisted in `bash` commands, 
`python` scripts, and `pyrealsense2` to stream both RGB and depth images from a single [Intel RealSense L515 LiDAR Camera](https://www.realsenseai.com/wp-content/uploads/2025/06/Intel_RealSense_LiDAR_L515_Datasheet_Rev003.pdf).

## Results

Real-time skeleton streaming using `OpenPose`. 
<div align="center"><img src="figs/fig1.png" width="50%"></div>

Real-time pipeline for knee angle biofeedback. 
<div align="center"><img src="figs/fig2.png" width="90%"></div>

`OpenPose` and LiDAR streaming during a half squat.
<div align="center"><img src="figs/fig3.png" width="90%"></div>

Real-time knee angle tracking during a Drop Vertical Jump (DVJ).
<div align="center"><img src="figs/fig4.png" width="50%"></div>

-----------------

Poster presentation at <em>21<sup>st</sup> Expo Ingenierias</em> and <em>BMEX: Engineering and Health Sciences Symposium</em>
(Monterrey, Mexico, 2023) as [<em>Real-Time Knee Flexion Angle for Anterior Cruciate Ligament Injury using Computer Vision</em>](https://miltoncandela.com/pres_2023bmex_knee.pdf) (in Spanish) [[poster]](https://miltoncandela.com/pres_2023bmex_knee_poster.pdf).
