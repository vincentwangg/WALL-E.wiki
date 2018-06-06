## Tasks
Pipeline 2 performs the following actions:
- Matches the ostracods in each frame
- Calculates Z distance of each ostracod
- Writes the data to a text file for blender

## Before Running Pipeline 2:
- Make sure to pass the left and right videos through [[Pipeline 1|Pipeline 1]]
- If Pipeline 1 does not offer good enough results you can edit the videos yourself. See [[Video Editing|Video Editing]].

## Running Pipeline 2
There are two versions of pipeline 2. One that uses temporal data such as the frame number that the ostracod first appears and another that matches ostracods simply based on information in the current frame. The temporal version of pipeline 2 is named pipeline2.py and the non temporal version is called pipeline2_old.py.
Temporal Matching:  
`python pipeline2.py left_video_stereo_rectified right_video_stereo_rectified baseline`  
Non Temporal Matching:  
`python pipeline2_old.py left_video_stereo_rectified right_video_stereo_rectified baseline`  

## Output

### Next Step: [[Blender|Blender]]
