For Synology on bare metal and intel CPUs only.

This patch is intended for original [ch_cpuinfo](https://github.com/FOXBI/ch_cpuinfo) script to work offline (with no internet) or with limited access to internet or some internet resources (such as CPU producer's site).

## Issue with original script when applying with no internet connection

![alt](https://github.com/arabezar/ch_cpuinfo/blob/master/wiki_images/info_center_cpu_info_old.png "Control panel's Information center")

There is:
- no Code Name, just parentheses
- general URL for all products instead of specific CPU

## How to apply the fix
1. Download and unpack the script the same way as you do for original script
1. Go to [intel Product Specifications site](https://ark.intel.com/content/www/us/en/ark.html#@Processors), find you CPU page specification and save the web page with the name `cpu_info_patch.txt` (as text) in your browser
1. Copy just saved text file to the script folder
1. Grand the following access rights to the file: `chmod 444 cpu_info_patch.txt`
1. Run the script `ch_cpuinfo.sh` as usual and update your DSM web portal page with the Information center's CPU info. You'll get it as in the picture:

![alt](https://github.com/arabezar/ch_cpuinfo/blob/master/wiki_images/info_center_cpu_info_new.png "Control panel's Information center")

## References
[Issue fix @ Xpenology](https://xpenology.com/forum/topic/13041-корректное-отображение-cpuinfo-в-информационном-центре/?do=findComment&comment=451080) in Russian