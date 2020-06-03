## Quick start guide for running CalVR 

  
First start your DTrack: 

Double click on the DTrack Flystick desktop icon. Start Dtrack in the GUI. 

 
There are two desktop icons, one for launching Calvr (CalVR logo) and one for killing your pods.  

to launch CalVR double click on the calvr desktop icon 

Calvr will begin to launch, it takes several seconds for the pods to deploy and launch. We will be working on a script that shows the status of the pod creation. 

For the time being you could use the following command to see your pods creation and status: 

`kubectl logs wave-head -c wave-head -n ucm-wave -f `

CalVR will launch and you can play away! 

by design the pods will respawn if CalVR fails, seg faults, etc... therefore to stop calvr you will double click on the Kill_CalVR (skull and bones) icon. 

--------------------------------------------------------------- 
Deeper concepts: 

Logs is a very useful tool, you can watch what is happening inside any pod.  

It can also be very useful to take a look and see which pods are: running, in the creation process, or have failed to create.  

You would run: 

`kubectl get pods -n ucm-wave `

If you would like to see which pods are running on which nodes then run  

`kubectl get pods -n ucm-wave -o wide `

you will see a pod for each node. The nodes have a unique name everytime CalVR is launched, except for the head which always is named wave-head 

if a pod fails to create you can run a couple other commands to check their status: 

`kubectl describe pod pod_name -n ucm-wave  `

and / or 

`kubectl logs pod_name -n ucm-wave `

  

if a pod has two containers running, such as our head (one for calvr and the other holds our vrpn) then you would have to log the pod name and the container name 

example: 

Logging a worker pod: `kubectl logs ucmwave-calvr-pod-42lm6 -n ucm-wave  `

Logging the head: `kubectl logs wave-head -c wave-head -n ucm-wave -f `

 
Another extremely useful command is to check on your nodes!  

`kubectl get nodes -n ucm-wave | grep wave `

To get into a pod for changing config files, or for pushing data you will use the exec command 

`kubectl exec -it wave-head -c wave-head -n ucm-wave bash `

you will be dropped into the pod  via terminal :-) 

  

***if you have followed the instructions on nautilus.optiputer.net and copied your config file to your ~/.kube folder you can run all these commands from your home computer*** 

  

----------------------------------------------------------- 

  


  

Using Gitlab 

  

Our config files live in Gitlab, please go to https://gitlab.nautilus.optiputer.net and register / log in. You will be added as an owner of the Merced-Wave repo. 

  

Click on your repo, you will see all the files that make your cave work.  

If you want to make changes to the calvr config file to add or remove calvr menu items then open the calvr_plugin_config folder, select the plugin that you are adding or removing items from click on edit and make the appropriate changes. Commit changes to save.  

  

--------------------------------------------------- 

  

Adjusting screen configs 

  

The screen configs get pulled into each pod from a directory on each node called /screencfg  

To make temporary changes launch your pods, look up which node is running which pod: kubectl get pods -n ucm-wave -o wide 

  

Use command [B2] into the pod on the node you want to adjust, open vi /root/calvr/config/ucmerced-screencfg.xml and make the desired changes. Save and relaunch calvr to see if changes took effect (in this context I do not mean kill your calvr pods, simply close to calvr window on the head and let it relaunch on its own). If you like the changes then, while still in the pod, open vi /root/screencfg/ucmerced-screencfg.xml and make the same adjustments. Since that directory is mounted in from the host machine the change will be permanent.  

  

Good luck and have fun! 

  

-------------------------------------------------- 

  

**** Commands List **** 

  

Commands for the head require you to specify the pod you would like to examine, hence the second wave-head listed  

  

[A1]` kubectl get nodes -n ucm-wave | grep wave `

[A2] `kubectl get pods -o wide -n ucm-wave | grep wave `

[A3] `kubectl exec -it wave-head -c wave-head -n ucm-wave bash `

[A4] `kubectl logs wave-head -c wave-head -n ucm-wave` (runs logs and closes) 

[A5] `kubectl logs wave-head -c wave-head -n ucm-wave -f `(runs logs and remains open until you ctrl c out) 

[A6 ] `kubectl describe pod wave-head wave-head -n ucm-wave `

  

Commands for the worker nodes do not need the additional wave-head added but since the pods are unique on every launch you should run a kubectl get pods -o wide  to see which pods are running on which node 

  

[B1] `kubectl get pods -o wide -n ucm-wave | grep wave `

[B2] `kubectl exec -it [pod name from get pods command] -n ucm-wave bash `

[B3] `kubectl logs [pod name from get pods command] -n ucm-wave` (run logs and closes) 

[B4] `kubectl logs [pod name from get pods command] -n ucm-wave -f` (run logs and remains open until you ctrl c out) 

[B5] `kubectl describe [pod name from get pods] -n ucm-wave `