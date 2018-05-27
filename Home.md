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
    │   pipeline1.py            # CLI script that handles frame matching 
    │                           # and stereo rectification all in one step 
    │   pipeline1_gui.py        # GUI version of pipeline1
    │   pipeline2.py            # CLI script that handles ostracod detection, matching, and mapping
    └── ...

