# I have Igor 6.37 and "old" Irena, are Igor experiments from current Irena compatible with my old Igor and Irena versions? 

Irena has been upgraded and current version requires at least 7.05 version of Igor. 

Files from Igor 8 and current version of Irena can be opened in Igor 6.37 and used there - **IF you are NOT using long names**. Igor 8 introduced ability to name folders and waves/strings/variable with more than 32 characters (original Igor 1 - 7.07 limit). Now they can be 256 characters long. Igor experiments with these long names cannot be read by older versions of Igor Pro. Note, that there is switch in new version of Irena which user has to check to use long names, so by default this should be off and you should have no problems. 
  
If experiment would have newer panels opened, you may see some weird behavior and usability issues. I try to protect against presence of old panel versions, but protecting user against newer ones is not possible. But if student would close all Irena panels in Igor 8 before passing the file to you, and assuming the experiment is not using long names, it should open without complaints in Igor 6.37. 

Also note, that some tools added new capabilities. If student would use new Irena upgraded Size distribution tool, which added Power law background and stored result, this result would not be meaningful on old Irena version where the tool has only flat background. It would not recover correct way and it could be bit of a mess. But I am not sure if regular user will hit this issue routinely. 

***
On the other hand, Igor 8 is faster and better handles high resolution displays and Windows 10. Future versions of OSX will not even run Igor 6 (its 32 bits only). If you can upgrade, it may good thing to do.  
