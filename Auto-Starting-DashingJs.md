#Auto Starting DashingJs
The methods below describe ways to automatically start you DashingJs on boot, and even ways to keep it running in case of a failure. 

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

###Make a DashingJs start script.
To use PM2 in combination with DashingJs, we need to make a simple shell script. Preferable, we put this script outside the DashingJs folder to make sure it won't give us any issues if we want to upgrade the dashboard.
````
cd ~
nano dashing.sh
````
Add the following lines:
````
cd ~/dashingJs
DISPLAY=:0 npm start
````
Save and close, using the commands `CTRL-O` and `CTRL-X`.
Now make sure the shell script is executable bij performing the following command:
````
chmod +x dashing.sh
````
You are now ready to the DashingJs using this script using PM2.

###Starting your DashingJs with PM2
Simply start your dashboard with the following command:
````
pm2 start dashing.sh
````
You dashboard should now boot up and appear on your screen after a few seconds.

###Enable restarting of the DashingJs script.
To make sure the DashingJs restarts after rebooting, you need to save the current state of all scripts running via PM2. To do this, execute the following command
````
pm2 save
````

And that's all there is! Your DashingJs should now reboot after start, and restart after any failure.

###Controlling your DashingJs via PM2.
With your DashingJs running via PM2, you have some handy tools at hand:
#### Restarting your DashingJs 
````
pm2 restart dashing
````
#### Stopping your DashingJs 
````
pm2 stop dashing
````
#### Show the DashingJs logs
````
pm2 logs dashing
````
#### Show the DashingJs process information
````
pm2 show dashing
````