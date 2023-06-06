# Introduction

In this example, you will create a cronjob that makes a backup of `/Desktop/important`, `/Desktop/work` and `/Pictures/Holiday-12-03-2016`.

After this example cronjob you should be able to utilize cronjob on your own.

## Requirements

For this example you need following script `backup-personal.sh`. You'll also need the ability to execute this script. This can be done with the following command:
     
     sudo chmod +x scriptname.sh

The contents of the script are hold very simple, it checks if the contents are still there, if not it tries to find them. If it found the contents it will begin to create a backup in form of a tar-ball.

