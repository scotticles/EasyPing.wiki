# Docker Installation

You can pull a image from dockerhub and set up EasyPing with a few changes. You lose some ability such as scripts that use more then just bash, lets say you wanted Python and Python libraries...don't use the provided container. git pull the EasyPing repository, edit the Dockerfile and add in what you need for your scripts to run and then use that to build your image.

For those that just need bash, web, ping checks. This is how you do it:

You will need to mount two volumes, the first is the data folder, edit it how you would install easyping normally. The second is a cron folder, this will contain your crontab file. I tested it with a root filename. The repository has an example of one.

To run it,
`docker run -it -v ~/path/to/data:/easyping/data -v ~/path/to/cron:/var/spool/cron/crontabs --name easyping easyping`
