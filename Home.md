# WALL-E Code Base
###  Introduction
This code was developed by the 2018 WALL-E Capstone group!
Team Members: **Franklin Tang**, **Karli Yokotake**, **Veena Chandran**, **Karthik Kribakaran**, **Vincent Wang**, **Wesley Peery**
Special Thanks: **Todd Oakley**, **Yoga Isukapalli**, **Caio Motta**

#### Overview
This code uses Python 2.7 and 3.5 with OpenCV and Blender to analyze footage taken from the WALL-E Unit (shown below). Some tasks include Frame Matching, Stereo Rectification, Ostracod Detection and 3D Mapping. This Guide will show you through how to effectively use our code base. This guide will walk through the directory structure and then provide a detailed manual for each feature of the code base. With any luck you will be matching ostracods in no time!
![alt text][WALL-E]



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
    │   ├── config                  # 
    │   ├── frame_matching          # 
    │   ├── gui                     # 
    │   ├── mapping_3d              # 
    │   ├── ostracod_detection      # 
    │   ├── stereo_rectificaion     # 
    │   ├── testing                 # 
    │   ├── todds_scripts           # 
    │   └── utils_general           # 
    │   __init__.py             # Empty file that turns the dir into a module
    │   definitions.py          # Contains global path variables
    │   pipeline1.py            # CLI script that handles frame matching 
    #                           and stereo rectification all in one step 
    │   pipeline1_gui.py        # GUI version of pipeline1
    └── ...
