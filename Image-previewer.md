NcursesFM ships a w3m-image based image previewer.  
Image previewing support is not, and never will be, perfect.  

Please consider these short notes before:  
* Terminal programs were never meant to display pictures. So issues are likely to come up.
* Every terminal handles its window's pixels differently, and behaves differently. Therefore a globally working image preview is very hard (probably impossible) to reach. Each terminal will have its small bugs while displaying pictures.  

You can see that a [previewer](https://github.com/FedeDP/ncursesFM/blob/master/Script/ncursesfm_previewer) script is installed in /usr/bin.  
In that script i try to read terminal pixels size. Unfortunately terminal pixels size disregards tab bar, menu bar and other things that will stole pixels.  
If you've got them, and image previews is not centered, please consider to hide every bar and give previewer another try.

Please note that i'm not a bash guru; for any kind of suggestion/bug report open an issue.