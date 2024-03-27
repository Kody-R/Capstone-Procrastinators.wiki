Mobile app blocking cannot work on Android devices (at least ones that haven't been rooted). 

Google has been enforcing policies in updates over the past decade that restrict interactions between apps. In order for two apps to communicate, the receiving app must be expecting to be observed by the observing app. 

https://issuetracker.google.com/issues/37091475

This issue shows how Google has removed third party apps' ability to request information about running processes directly without providing any special permissions to get around this. 

Furthermore, attempting to use side channels like Usage stats has also been disabled. 

https://developer.android.com/reference/android/app/usage/UsageStatsManager

![image](https://github.com/Kody-R/Capstone-Procrastinators/assets/34174088/af420dba-d3f8-4687-9cf4-5183bc552131)

UsageStatsManager has been delegated to system apps only and the constructor made private, so it is impossible to find which apps are running using it. 

It is clear that Google does not want apps to observe other apps, even if the user desires it. Attempting to reverse-engineer and hack at the Android API is beyond the scope of this project, so this venture will ultimately have to be scrapped. 