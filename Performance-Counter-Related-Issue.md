Welcome to the CloudOpsPlatform-Windows wiki!
[PerfMon_Counter Issue.docx](https://github.com/MasthaNisar/CloudOpsPlatform-Windows/files/8673729/PerfMon_Counter.Issue.docx)

### ### ### ********Issue Description:********### ### ### 
Application or Monitoring team reporting as, in “perfmon” certain parameter is not enabled, due to discovery getting failed.  (As shown below)
### ### ## ********Discovery Failure :********### ### ### 
Affected Application Class : NT_CACHE
Reason : The performance object ’Cache’ is not loaded or enabled
Possible Resolution : Enable and load performance object ’Cache’.

Affected Application Class : NT_CPU
Reason : The performance object ’Processor’ is not loaded or enabled
Possible Resolution : Enable and load performance object ’Processor’.

Affected Application Class : NT_REGISTRY
Reason : The performance object ’Registry’ is not loaded or enabled
Possible Resolution : Enable and load performance object ’Registry’.

Affected Application Class : NT_SERVER
Reason : The performance object ’Server’ is not loaded or enabled
Possible Resolution : Enable and load performance object ’Server’.

In the below screenshot if you see, process counter is not visible in order to enable the parameter to capture or monitor the process in perfmon console.
![image](https://user-images.githubusercontent.com/105395765/167957487-c6c89296-c1f2-4088-87c9-fd65b6185159.png)
 

### ### ### **Resolutions Method 1:**### ### ### 
1.	Open Regedit
2.	Find the key HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PerfProc\Performance
3.	Check the value of ‘Disable Performance Counters’. Any value other than 0 causes the performance counter to be disabled 
4.	Change the value to 0 and save.
5.	Open the command prompt as admin – run gpupdate /force
6.	Stop and restart the Performance Logs and Alerts service 
**if no performance counter running then we are free to restart the service anytime
(Advisable to restart the service during non-business hours because if the performance jobs which is currently running will gets impacted) 
            o	net stop pla
            o	net start pla
(Below screen is for your reference to check the performance counter/jobs that are running)
            
![image](https://user-images.githubusercontent.com/105395765/167957784-b4d6cdf2-dcda-4a5c-a2fc-6af41d7f4d77.png)

Which are not running (stopped state)
           
![image](https://user-images.githubusercontent.com/105395765/167957848-dc876957-37e2-47a9-9fb2-f653b7d7c7f4.png)

## ## ## Validation after Fix applied: ## ## ## 
After enabled the registry key, the process counter is now available to set in perfmon as shown below for quick validation.

      
![image](https://user-images.githubusercontent.com/105395765/167957941-e379a663-f4db-419d-888f-dbc625611702.png)
![image](https://user-images.githubusercontent.com/105395765/167957951-214177fc-6f7a-4e02-a35c-ada3e6f1404a.png)
![image](https://user-images.githubusercontent.com/105395765/167957965-b111d21d-157a-4f73-95ed-e0cb79d9d1eb.png)
![image](https://user-images.githubusercontent.com/105395765/167957981-026a97d4-b8e1-41f1-8a69-0717237f0c55.png)
![image](https://user-images.githubusercontent.com/105395765/167957988-1133233a-f79b-466a-96d0-8b1dc5cd7eea.png)

Above screenshot confirms that missing parameter of process is now visible

--------------------------------------_End of Resolution Method 1_-------------------------------------------------
**_**_**Resolutions Method 2:**_**_**
If above steps didn’t solve the issue, you will have to rebuild the counter in the following steps which required server reboot: Advisable to perform during downtime.
To rebuild performance counters: 

1.	Rebuild all performance counters

       a.	%windir%\system32\lodctr /R
       b.	%windir%\sysWOW64\lodctr /R

2.	Resync the counters with Windows Management Instrumentation (WMI):

        %windir%\system32\wbem\winmgmt.exe /resyncperf

3.	Stop and restart the Performance Logs and Alerts service.

        o	net stop pla
        o	net start pla

4.	Stop and restart the Windows Management Instrumentation service.

        o	net stop winmgmt
        o	net start winmgmt

5.	if not able to restart the Windows Management Instrumentation service, then go with server reboot

6.	Post Reboot validate the same (refer validation after fix applied steps above)

