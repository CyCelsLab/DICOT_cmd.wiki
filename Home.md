Welcome to the DICOT_cmd wiki!

A. How to get started:
1. In the MATLAB command line open or the file "DICOT_main_all.m"
1. To run type the command in the Command Window
           
            >>run DICOT_main_all 
1. This will trigger a file-open window that will ask you to choose an input image-series. The image series must be in multi-page TIF (grayscale) format. If it isn't, you will need to export your movie using FIJI to save it as one. For a test, please use the file 

           "test_image.TIF"

1. This will throw up a warning that the code will output all analysis statistics in a folder created as a sub-folder in the same directory where your image file is located. For example if your image was 

            /home/username/Data/test_image.TIF

1. Then the programme will create an output in (or overwrite) the folder:

             /home/username/Documents/Data/msg-test_image/

1. The code now throws up the first choice- that for filtering as a prelude to segmentation. The choices are:

             Enter filter size: 9 (pixel units)
             Sigma: 1.25, 2.25 (in case of Gaussian, iLoG and SoG, only the first value is needed and used)
             Enter the sensitivity factor: -0.01 (only relevant for SoG)
             Black (-1) or white (+1) objects: 1
             Filter type: SoG, LoG, DoG
             Apply region max: Y/N

1. A warning to continue with the set parameter allows a final ok. Trying to break the code to go back is not yet implemented (on the wish list).

1. Tracking parameters will now be thrown up.

            Gating/linking threshold: 10 (pixel units)
            Scaling factor: 1.0 (micrometers per pixel)
            Distance unit: px (pixels)
            Time unit: s (seconds)
            Time interval: 1 (value of the time-interval between frames)

1. The code will throw a progress box stating that it is "Tracking objects"

1. It will ask if you want to save the tracking output.

1. The code stores the following files in the output folder:

            trackingmovie.tif (movie with reconstructed tracks)
            trajectories.txt (XYT trajectories) 
            untracked.txt (those segmented points not tracked)
            segmentedmovie.tif   (the movie of points segmented)
              


