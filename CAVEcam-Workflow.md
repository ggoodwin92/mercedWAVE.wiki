- Seperate photos to L and R folders, and back them up onto PEGASUS drive. The data structure scheme for PEGASUS is as so:
 > CaveCamSourceImageBackup/StereoPanoramicPhotographsSourceImagesBackup/(location)/(date)/(session)/(left or Right)


     e.g. the first set of photos from the left camera taken in Monterey on Oct 13, 2018 would be saved in:
   > CaveCamSourceImageBackup/StereoPanoramicPhotographsSourceImagesBackup/Monterey/20181013/Session00/Left


 - Open two instances of the application "Adobe Bridge"
   In one of them, open the folder with the left images, and in the other, open the folder with the right images.
   The photos should be in portrait mode, not in landscape. So select all the photos that are in landscape, and rotate them to portrait. There may also be photos that are test shots included in the folder if the camera handler forgot to reset the file number. These must be deleted at this step.

 - Now open PTGuiPro and load all the images for either left or right camera (click "Load images," go to the directory that the images are in, click the first image, then shift click the last image). Open another window of PTGuiPro and do the same for the other camera (left or right). Make sure both sets of images have 98 images, and that they are all in portrait mode. Also make sure that they are roughly the same looking perspective (they'll be slightly different of course, because they are each taken from different cameras, the left camera, and the right camera). Now, on the keyboard click "command"+"G" (mac). A window that says "Align to Grid" shows up. The way the CAVEcam works is that it has 7 rows with 14 pictures for each row. So next to where it says "Grid," type in 7. To the right of that it should say "rows x" and then a blank. Type in 14 to that blank. Now, under Horizontal axis, to the right of where it says "Spacing," check in the box that says "Stretch to a 360 panorama." Now, under Vertical axis, and next to "Spacing," check the box that says "Spaced by" and in the blank to the right of it, type in 29. Now, click "apply." You may close the window that says "Align to Grid."
   - This should be double bullet
     - Triple Bullet

  - After the Panaorama has been created, the .tif file must be copied over to the head node in calvr@169.236.196.10:/home/calvr/CVRPlugins/calit2/PanoViewLOD/panoproc. The entire command must be
  "scp -r (location copied from) calvr@169.236.196.10:/home/calvr/CVRPlugins/calit2/PanoViewLOD/panoproc"
  The user must then put in the admin password.


