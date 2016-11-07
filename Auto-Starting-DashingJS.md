#Auto Starting DashingJS
The methods below describe ways to automatically start you DashingJS on boot, and even ways to keep it running in case of a failure. 

##Using PM2
PM2 is a production process manager for Node.js applications with a built-in load balancer. It allows you to keep applications alive forever, to reload them without downtime and to facilitate common system admin tasks. In this case we will use it to keep a shell script running.

###Install PM2
Install PM2 using NPM:
````
sudo npm install -g pm2
````

###Starting PM2 on Boot
To make sure PM2 can do it's job when (re)booting your operating system, it needs to be started on boot. Luckily, PM2 has a handy helper for this. 
````
pm2 startup
````
PM2 will now show you a command you need to execute.

###Make a DashingJS start script.
To use PM2 in combination with DashingJs, we need to make a simple shell script. Preferable, we put this script outside the DashingJS folder to make sure it won't give us any issues if we want to upgrade the dashboard.
````
cd ~
nano dashingJs.sh
````
Add the following lines:
````
cd ~/dashingJs/installers
DISPLAY=:0 npm start
````
Save and close, using the commands `CTRL-O` and `CTRL-X`.
Now make sure the shell script is executable bij performing the following command:
````
chmod +x dashingJs.sh
````
You are now ready to the DashingJs using this script using PM2.

###Starting your DashingJS with PM2
Simply start your dashboard with the following command:
````
pm2 start dashingJs.sh
````
You dashboard should now boot up and appear on your screen after a few seconds.

###Enable restarting of the DashingJS script.
To make sure the DashingJS restarts after rebooting, you need to save the current state of all scripts running via PM2. To do this, execute the following command
````
pm2 save
````

And that's all there is! Your DashingJS should now reboot after start, and restart after any failure.

###Controlling your DashingJS via PM2.
With your DashingJS running via PM2, you have some handy tools at hand:
#### Restarting your DashingJS
````
pm2 restart dashingJs
````
#### Stopping your DashingJS
````
pm2 stop dashingJs
````
#### Show the DashingJS logs
````
pm2 logs dashingJs
````
#### Show the DashingJS process information
````
pm2 show dashingJs
````