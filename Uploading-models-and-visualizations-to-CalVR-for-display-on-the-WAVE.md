 

TO USE POINTS2ARCHIVE: 

  

First, confirm that the file is ASCII and not Binary. Some Point Cloud softwares will export to Binary incidentally and this will crash PointsOOC. In this document, Points2Archive is synonymous with PointsOOC. 

        

       If you're not sure if the program worked or not, read Appendix 2. 

  

       If the file is ASCII, you may skip to Section II.  

       If the file is not ASCII, please begin at Section 1.  

       If you're unsure of the status of the file, please see Appendix 1, at the bottom of the document. 

  

       PLEASE MAKE SURE THE PLY FILE IS CENTERED AT 0,0,0. PLY2ASCII CANNOT HANDLE HIGH GRANULARITY OF FLOATING POINTS AND WILL DESTROY THE OUTPUT FILE.  

  

SECTION 1: Converting a Binary PLY to ASCII 

    For this step, we will use plytools, an open source package that has been precompiled in this directory for you. I've already compiled it for you, and extractd the only file you need, which is PLY2ASCII. 

    PLY2ASCII is a tool that works through Standard Input/Output. This means you must pipe the file in and out, otherwise your console will be flooded. Consider the command below: 

           

          `./ply2ascii < your_binary.ply > ascii_to_be_created.ply  `

  

    The < indicates piping IN to the software, and the > indicates piping OUT to the file. In this case, your_binary.ply is the PLY someone sent you that is Binary. The ascii_to_be_created.ply is simply the path you want to dump the new file to.  

    Once you've completed this step, verify the conversion using APPENDIX 1, and then continue to SECTION 2. 

  

SECTION 2: Converting a PLY to an Open Scene Graph 

    There are two important things to know. 

          POINTSOOC DOES NOT RUN IN SUPER USER. It must be run as CalVR, or any other non-root enabled user in the userspace of CH755 or less.  

          Any errors PointsOOC makes, it will not inform you at all. It will always dump a BIN and an OSG file, even if it DOESN'T EVEN FIND YOUR FILE TO BEGIN WITH. 

          

    These details can be infuriating, so be patient. The other thing is that PointsOOC provides no progressbar, or metric for ETA. It takes "a while". Grab a coffee or ten. 

     

    Here is the base command: 

       ` ./Points2Archive -i Laser_with_Drone_Aligned-Cleaned.ply -o Laser_with_Drone_Aligned-Cleaned -input_format xyzrgbi -output_format xyzrgb -color_scale 1.0 -intensity_scale 0.165 -skip_header 13 `

     

    There are a few things to note here, learned the hard way. 

          -i                     The Input file you want to use. It must be NON-SPACED, and IN THE SAME DIRECTORY AS POINTS2ARCHIVE. 

          `-o`              The Output file you want to generate. IT CANNOT HAVE A FILE EXTENSION, OR THE PROGRAM WILL FAIL. 

          `-input_format   `    To determine this, see Appendix 3.  

          `-output_format  `    Should ALMOST ALWAYS be xyzrgb. 

          `-color_scale `     Should always be 1.0.  

          `-intensity_scale `     Should be 0.165. Don't ask me why, I have no idea. It's just what the source recommends. 

          `-skip_header `      To determine this, see Appendix 3. 

  

    Last things last, this program uses some serious dark magic. This means that it cannot be invoked by a script, called from outside it's directory, or looked at funny from across the room. It's very tempermental. This means that unless I specifically said to do something in this document, IT PROBABLY WILL FAIL. 

  

    After this step, proceed to Section III. 

  

SECTION III: Adding the OSG file to CalVR. 

    We wil now use the command line to edit waveucmerced.xml. It is located in ~/CalVR/config/waveucmerced.xml. 

       1) Make a backup: `cp waveucmerced.xml waveucmerced_THE_DATE.xml `

       2) Edit the file: `nano waveucmerced.xml `

        

       Once you do this, locate an area a little down the file that looks like this: 

             <PointsOOC value="on"> 

                        <ConfigDir value="/data/philip/" /> 

                        <Files> 

                                <BalboaPark value="/data/philip/momcore.osga" /> 

                                <Tunnel value="/data/philip/tunnel.osga" /> 

                                <Campus value="/data/philip/Campus.osga" /> 

                                <Tikal value="/data/philip/Tikal.osga" /> 

                                <Balad value="/data/philip/balad.osga" /> 

                        </Files> 

                </PointsOOC> 

  

    This is the section of the XML where we will put our new files. To do this, we must first copy our OSGA file to the network directory that is visible to all CalVR nodes. 

    3) `cp your_osga.osga /data/philip/your_osga.osga `

    4) Make a new entry in the XML file inside the <Files> tag, that looks like this: 

       <NameNoSpaces value="/data/path/to/your/osga.osga" /> 

    5) Make sure that this tag is located inside the <Files> section, like this: 

            <PointsOOC value="on"> 

                        <ConfigDir value="/data/philip/" /> 

                        <Files> 

                                <BalboaPark value="/data/philip/momcore.osga" /> 

                                <Tunnel value="/data/philip/tunnel.osga" /> 

                                <Campus value="/data/philip/Campus.osga" /> 

                                <Tikal value="/data/philip/Tikal.osga" /> 

                                <Balad value="/data/philip/balad.osga" /> 

                <Name value="/data/path.osga" /> 

                        </Files> 

                </PointsOOC> 

    6) Note that if you want to use a directory besides Philip, you must modify the ConfigDir value tag above to match the new directory. This will make all the files in philip defunct and they must be moved as well to the new directory.  

    7) Start up the WAVE like you normally do. See Appendix 5 for troubleshooting.  

  

  

APPENDIX 1: Determining if a PLY is Point Cloud. 

     To determine if a file is binary, we will use the "head" command. Open Terminal and navigate to the directory of your file. Then, run the command as follows, below: 

         ` head -n 100 your_ply.ply `

  

     If the file appears to be gibberish, it is Binary. If the file is legible rows and columns of numerics, the file is already ASCII. Please note that in either format, THE HEADER WILL STILL BE ASCII. 

  

APPENDIX 2: DiD iT wOrK?!? 

     Here are some indications you're going to be upset. 

          1) The command executed instantly and took no time. 

          2) The file(s) it created are small (5 MB) or way smaller than the input file. 

          3) The command indicates that it processed 0 points. 

     If any of these things happened, you've made a horrible horrible mistake. Fret not, start at the top of the document, and start again. You can always email me at jaboulhosn@ucmerced.edu or text me at (925)-963-6826 to talk about your emotional distress with this software.  

  

APPENDIX 3: How to determine input_format and skip_header. 

     To determine these values, we will use the head command. Consider the following: 

           

         [calvr@wave PointsOOC]$ head -n 20 Laser_with_Drone_Aligned-Cleaned_ascii.ply  

         ply 

         format ascii 1.0 

         comment Author: CloudCompare (TELECOM PARISTECH/EDF R&D) 

         obj_info Generated by CloudCompare! 

         element vertex 9066004 

         property float64 x 

         property float64 y 

         property float64 z 

         property uint8 red 

         property uint8 green 

         property uint8 blue 

         property float32 scalar_Intensity 

         end_header 

         1.83531e+06 613833 51.7156 95 102 109 nan  

         1.83531e+06 613834 51.9698 51 57 61 nan  

         1.83531e+06 613833 51.7069 52 52 55 nan  

         1.83531e+06 613833 51.9726 41 42 46 nan  

         1.83531e+06 613832 51.4819 80 88 91 nan  

         1.83531e+06 613832 51.8501 71 104 125 nan  

         1.83531e+06 613834 51.9353 73 94 107 nan  

  

    This is the output of a ASCII PLY file. If your output is gibberish, you need to see Appendix 1. To determine input format, simply see the "property" section of the header. 

    In this case, the input_format is xyzrgb and then an arbitrary character "i" that I append to account for scalar_intensity. You can see that in the subsequent lines, the scalar is NaN, or negative infinity.  

    This means that we won't be needing it in the output format. For our purposes, just know that the output_format must ALWAYS BE XYZRGB. If you have a header that's formatted differently, such that the scalar may occur between 

    xyz and rgb, then you will change the input format accordingly (xyzirgb).The header may include more information other than scalar_Intensity such as Sz, Sy, Sz as a random example, these values must be included in the 

    input at the correct location but can be assigned an abirtary character (same rules as for the scalar intensity) you just need to make sure thereare no duplicated charaters used (r,g,b,x,y,z or i generally). We just need to 

    map the input xyzrgb values to output and use spacer characters for junk data.  

  

    This tells us input_format. However, to determine skip_header, we must use head again. This time, we want to get the -n # to be such that the last line displayed is "end_header". In this case, running the command again with -n 13 does this. 

    Therefore, our skip_header is 13. You can now return to Section II armed with this new insight and continue constructing your command.  

  

APPENDIX 4: What's in the box? 

     This directory includes the following.  

          Points2Archive: The software of nightmares, used to create OSG files for CalVR. 

          ply2ascii: A helpful tool to convert Binary PLY to ASCII. 

          Laser_with_Drone_Aligned-Cleaned.ply: A test file from a dataset I've included for you, in case you want to test ply2ascii. This file is PLY BINARY. 

          Laser_with_Drone_Aligned-Cleaned_ascii.ply: A test file from the file above, converted with ply2ascii, and ready to be used with Points2Archive. This is in case you want to test your command on a file that already works. 

  

APPENDIX 5: Is the WAVE working? 

     Once you start CalVR, you will see no new errors. This is a good sign.  

      

     You may also see errors from the nodes indicating it is unable to locate the file. Check your path in the XML file or on the disk to confirm your work. 

     Furthermore, if you've made an error in PointsOOC with input_format or output_format, the cloud can appear to not exist. In reality it is pitch black. Confirm your color settings in input_format and output_format to confirm this. Again, if the file is tiny, it most likely is simply empty. If the file is large, it's probably messed up colors. 

      

     You can access the new file from the same place the other point clouds are in the WAVE Menu.  