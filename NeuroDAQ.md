To install neurodaq:

1. First you need access to the institute's GitHub repo. Email scientific computing (Fritz) regarding that.
2. Then, you visit this website  https://gitlab.mpdcdf.mpg.de/mpibr/scic/neurodaq-analysis and download the code.
3. Create a python environment with python 3.10 and do a pip install of required packages using the requirements.txt file found in the code folder you downloaded from the repository.
4. Start neurodaq by moving to the code folder location and running 'python -m start'. 
5. To load files, go to the IPython tab, load your files (.npy, h5) and then import them to neurodaq using ndaq.store_data('name_of_your_array'). You should see 'data' appearing on the right-side column
6. Using the left-side file explorer column navigate to your video files and double click on them. The video file should appear on a column right next to the file explorer column. Drag it to the data column.
7. Go to the video tab. On top you will have the video and on the bottom a plotting space. Click on 'data' and it should show all the rows of your array. Click on one and then hit the button 'Plot' which is under the plotting area. 

Enjoy!
