## Tasks
Pipeline 2 performs the following actions:
- Matches the ostracods in each frame
- Calculates the focal length with a given stereo rectification map
- Calculates Z distance of each ostracod
- Writes the data to a text file for blender

## Before Running Pipeline 2:
- Make sure to pass the left and right videos through [[Pipeline 1|Pipeline 1]]
- If Pipeline 1 does not offer good enough results you can edit the videos yourself. See [[Video Editing|Video Editing]].

## Running Pipeline 2
There are two versions of pipeline 2. One that uses temporal data such as the frame number that the ostracod first appears and another that matches ostracods simply based on information in the current frame. The temporal version of pipeline 2 is named pipeline2.py and the non temporal version is called pipeline2_old.py. **Note: baseline is in mm**

Temporal Matching:  
`python pipeline2.py left_video_stereo_rectified right_video_stereo_rectified baseline -y sr_map` 
 
Non Temporal Matching:  
`python pipeline2_old.py left_video_stereo_rectified right_video_stereo_rectified baseline -y sr_map`

If you are running this sequentially after pipeline1 the sr_map should be a file called `sr_map.yml` in the same directory as pipeline 1 and 2.

If you are cropping the videos yourself and **not** using an sr_map run the command as:  
`python pipeline2.py left_video_stereo_rectified right_video_stereo_rectified baseline`.

## Output
This script will output a text file named `frame_pulse_data.txt` in the `wall-e/mapping_3d` directory

### Next Step: [[Blender|Blender]]
