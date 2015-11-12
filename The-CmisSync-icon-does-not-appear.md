A few users have reported that the CmisSync icon stops appearing in the task bar a few days after having installed FreeFileSync.

It seems that FreeFileSync sometimes removes the permissions of your `C:\Users\<youruser>\` folder, it is a bug of FreeFileSync. These corrupted permissions prevent CmisSync from starting correctly.

The solution is to restore the permissions. The steps should be something like this:

![](http://i.imgur.com/s7P8ESN.png)

![](http://i.imgur.com/A8Cz7jO.png)

![](http://i.imgur.com/uzODDsz.png)