## Tasks
Pipeline1 performs the following actions:
- frame matching 
- stereo rectification
- stereo rectifying an entire video

Pipeline 1 can either be ran through a **GUI** or through a **CLI**. In this page we will go over both versions but the **GUI is highly recommended**.

## Before Running Pipeline 1 you must:
- [[Convert the input videos to mkv|Video Conversion]]
- Make that you have left and right calibration videos that contain a checkerboard

## CLI Version
There are two ways to run the pipeline 1 from the cli. The first is with separate calibration videos and the second is where the left and right videos already contain the checkerboard.  
`python pipeline1.py -lc left_calibration_video -rc right_calibration_video left_video right_video`  
or  
`python pipeline1.py left_video right_video`

## GUI Version
To run the gui version simply run the pipeline1_gui.py without any arguments.  
`python pipeline1_gui.py`

## Output 
Pipeline1 should output two new videos with the format  
`leftvid_stereo_rectified.mkv` and `rightvid_stereo_rectified.mkv`

### Next Step: [[Pipeline 2|Pipeline 2]]


