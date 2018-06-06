# WALL-E Code Base
###  Introduction
This code was developed by the 2018 WALL-E Capstone group!  
Team Members: **Franklin Tang**, **Karli Yokotake**, **Veena Chandran**, **Karthik Kribakaran**, **Vincent Wang**, **Wesley Peery**  
Special Thanks: **Todd Oakley**, **Yoga Isukapalli**, **Caio Motta**

#### Overview
This code uses Python 2.7 and 3.5 with OpenCV and Blender to analyze footage taken from the WALL-E Unit (shown below). Some tasks include Frame Matching, Stereo Rectification, Ostracod Detection and 3D Mapping. This Guide will show you through how to effectively use our code base. This guide will walk through the directory structure and then provide a detailed manual for each feature of the code base. With any luck you will be matching ostracods in no time!

#### Dependencies
- OpenCV 3.3: https://opencv.org
- Blender: https://www.blender.org
- Python Modules: Pillow, Numpy and Tkinter (install with pip)

## Directory Structure
    .
    ├── assets            # Logos and such, ignore
    ├── images            # A place to store images
    ├── sr_maps           # A place to store different stereo rectification maps
    ├── videos            # A place for to store videos locally
    ├── wall-e            # All of our source code is in here
    └── README.md

### wall-e src
    .
    ├── ...
    ├── wall-e      # Source Code
    │   ├── config                  # Handles the setup of key codes for the openCV waitKey() function
    │   ├── frame_matching          # Handles syncing of frames
    │   ├── gui                     # gui code
    │   ├── mapping_3d              # Takes matched ostracods and calculates attributes in the real world
    │   ├── ostracod_detection      # Handles locating and matching of ostracods between left and right videos
    │   ├── stereo_rectificaion     # Handles stereo rectification of two videos
    │   ├── testing                 # Sand box area to test different scripts
    │   ├── todds_scripts           # This directory contains legacy scripts that Professor Todd Oakley wrote
    │   ├── utilities               # This directory contains stand alone tools for video editing
    │   └── utils_general           # This directory has tools that are used by other scripts in the code base
    │   __init__.py             # Empty file that turns the dir into a module
    │   definitions.py          # Contains global path variables
    │   demo.py                 # script that walks through pipeline 2 on a single frame
    │   pipeline1.py            # CLI script that handles frame matching
    │                           # and stereo rectification all in one step
    │   blender_script.py       # a python script that starts blender on Linux
    │   pipeline1_gui.py        # GUI version of pipeline1
    │   pipeline2.py            # CLI script that handles ostracod detection, matching, and mapping
    │   pipeline2_old.py        # Similar to pipeline2.py but it does not take into account temporal data
    └── ...

## What You Need to Pay Attention To:
The directory structure may seem overwhelming at first but unless you are developing the code (improving/adding new features) there are actually very few things you need to worry about. For the most part everything is done in 3 scripts: 

**Notes:** 
- If you are getting weird import errors you may need to add `PYTHONPATH=.` at the beginning of each cli command. 
Example: `PYTHONPATH=. python utils_general/video_clip_generator.py left_file_name right_file_name -s start_frame -e end_frame`
- Its best to isolate video clips around 30 seconds or else it may take hours to process. See [[Video Editing| Video Editing]]
### Full Pipeline
- **[[pipeline1|Pipeline 1]]:** This Pipeline handles video correction. Pass it a video with a checkerboard at the beginning and it will frame match(sync the left and right video feeds), correct for fisheye and stereo rectify both videos so common feature line up on the same y coordinate. After running this script it will generate two new videos that you can pass to pipeline2 for further processing. This can be ran by either CLI or GUI.
- **[[pipeline2|Pipeline 2]]:** This pipeline takes in two corrected videos, matches up the ostracods in each video and generates a text file using attributes such as brightness, 3D coordinates, and radius. The text file can be turned into a blender model by using blender_pulse_mapper.py
- **[[mapping_3d/blender_pulse_mapper.py|Blender]]:** This script reads from the text file generated in pipeline 2 and creates a blender model. Note that this script is meant to be ran in blenders own python interpreter. It will not work in vanilla python 2.7/3.5!

### What if I Want to Analyze the Videos at Each Step in the Process?

![alt text](https://raw.githubusercontent.com/vincentwangg/WALL-E/master/assets/this_took_a_long_time.jpg "Dangerous!!!")

### Tasks(Coming Soon):
- **[[Video Conversion]]**
    - Converting videos to MKV files with Handbrake
- **[[Frame Matching]]**
    - Calculating the offset Automatically
    - Calculating the offset Manually
- **[[Stereo Rectification|Stereo Rectification]]**
    - Correcting for fisheye distortion
    - Generating a stereo rectification map
    - Applying the stereo rectification map to generate new videos
- **[[3D Mapping]]**
    - Locating the ostracods in each video
    - Matching up the located ostracods
    - Generating a 3D blender model
- **[[Video Editing]]**
    - Creating a video clip
    - Pseudo stereo rectification through cropping
- **[[Blender]]**
    - Using ostracod data to generate a 3D model
