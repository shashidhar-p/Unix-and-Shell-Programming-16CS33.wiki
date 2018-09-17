
# Name
ntfscmp - compare two NTFS filesystems and tell the differences

# Description
The ntfscmp program makes a comparison between two NTFS filesystems from all aspects and reports all variances it finds. The filesystems can be on block devices or images files. Ntfscmp can be used for volume verification however its primary purpose was to be an efficient development tool, used to quickly locate, identify and check the correctness of the metadata changes made to NTFS. 

# Options
+ -P, --no-progress-bar 
Don't show progress bars. 
+ -v, --verbose 
More informational output

# Explanation
ntfscmp command compares two file systems.Using the option P displays the comparison result without the progress bar and using v option displays the comparison result with more information.

![](https://github.com/shashidhar-p/Unix-and-Shell-Programming-16CS33/blob/master/Screenshot%20from%202018-09-17%2018-00-13.png)
