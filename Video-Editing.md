# Table of Contents
- [Making a Video Clip](#making-a-video-clip)
- [Cropping a Video](#cropping-a-video)

This page will cover some of the tools in the 'wall-e/utils_general' folder for editing videos

## Making a Video Clip
Processing the whole video can take a very long time. It is preferable to split up the video into clips of interest that are around 30 seconds. `wall-e/utils_general/video_clip_generator.py` will allow you to make video clips of your choosing!

#### To Run:
Run this command while in the `wall-e` directory.
`PYTHONPATH=. python utils_general/video_clip_generator.py left_vid right_vid -s start_frame_number -e end_frame_number`
#### Output:
This will output two new videos with `_clip_startframe_endframe.mkv` at the end of the original file name.

## Cropping a video
If there is not a checkerboard calibration video at your disposal you can crop the video to pseudo stereo rectify the videos. This cropping script takes in a crop value and crops the top of the left video and the bottom of the right video.

**Before:**

<img src="https://raw.githubusercontent.com/vincentwangg/WALL-E/master/images/left_image.png" width="425"/> <img src="https://raw.githubusercontent.com/vincentwangg/WALL-E/master/images/right_image.png" width="425"/> 

**After applying a crop value of 40:** 

<img src="https://raw.githubusercontent.com/vincentwangg/WALL-E/master/images/cropped_left_image.png" width="425"/> <img src="https://raw.githubusercontent.com/vincentwangg/WALL-E/master/images/cropped_right_image.png" width="425"/> 

#### To Run:
Run this command while in the `wall-e` directory.
`PYTHONPATH=. python utils_general/video_clip_generator.py left_vid right_vid cropvalue`
#### Output:
This will output two new videos with `_cropped.mkv` at the end of the original file name.

