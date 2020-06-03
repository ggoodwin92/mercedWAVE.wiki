This step-by-step tutorial aims to describe the workflow for using Metashape with the WAVE cluster. The traditional standalone workflow and cluster processing are not fundamentally different, just the initial steps change a bit. 

 
1/ From the WAVE room: 

Where to put my photos and my Photoscan processing folder? 

The ONLY folder where you can put your data to be processed is here: 

Data. … 

  

There is a text file on the desktop that is called Photoscan where you can copy-paste the command lines 

  

## Steps: 

# 1. open terminal  

# 2. run:  

`ps -ef | grep -i photo`   (check there is no Photoscan process running in the background) 


`cd /photoscan-pro`    (go to Photoscan directory) 

`/bin/bash ./start-pspclus.sh` (run Jeff’s script that connects the nodes together, you should read: ‘node connects…’) 


# 3. open new terminal window by right-clicking (so you stay in the same directory) 

# 4. in the new window run: 

`pwd` (make sure you are in photoscan directory) 
`./photoscan.sh`  (launch software) 

-in a new directory 
# 5. run:  
`./monitor.sh `  (This is just to monitor what the nodes are doing. When the new monitor-window pops up, click the button CONNECT) 


# 6. Photoscan windows are open now: one with the monitor of the cluster and the other one is the normal Photoscan Interface (pics). 

In order to have the nodes working together you need to create a ‘.psx’ file, if you begin a new project, load your pictures and save your project in the processing folder. If you do not save your project initially, only the principal node will do the photos alignment. 

  

Now you open a Batch Process (pic), add the different processing steps you want to do and click ‘yes I want to process on the network’ (pic). 