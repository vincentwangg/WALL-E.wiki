Note: All commands are assumed to be run from the directory: `~/WALL-E/wall-e/mapping_3d`

## Installing Blender
**OSX:** Blender can be downloaded at the original website: `https://www.blender.org/download/`

**debian:** `sudo apt-get install blender`

### Useful Info
* The version of Blender used during WALL-E development was **2.79b** and **2.76**. Other versions may or may not work.
* Blender uses its own version of Python 3.

## Ensure Ostracod Data File Exists
Before running Blender, make sure a file of ostracod data exists. At the end of pipeline2.py, there should have been a file generated at the following path by default:
* `~/WALL-E/wall-e/mapping_3d/frame_pulse_data.txt`.

## Running Blender
Run the following command to start Blender:
`blender --python blender_pulse_mapper.py`

To run Blender with a data file not in the default location, run any of the following:  
`blender --python blender_pulse_mapper.py -- -f /path/to/data/file`

### Linux Only
If you are on a linux OS you may be able to run a script in the top_level of the `wall-e` directory that will use the subprocess  module to execute `blender --python blender_pulse_mapper.py` for you.  
Run it with the following command: `python blender_script.py`

After running Blender, if the file contains a lot of data, it might take a few minutes for Blender to register all of the data. Ideally the clips should be around 30 seconds. To show progress, there will be a percentage indicator in the console after script startup.

## Using Blender
[[/images/blender_screenshot.png|Blender Screenshot]]
* To go through the ostracod simulation, press play where it's circled in the screenshot.
* To adjust the frame range for the simulation (ostracod pulse data files are usually in 30 fps format), adjust the range where it's circled in the screenshot.
* Feel free to scroll the camera around to view the simulation. Ostracod coordinates are required to have positive Z values, so adjust the camera correspondingly.
