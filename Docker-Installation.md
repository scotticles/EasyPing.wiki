# Docker Installation

You can pull a image from dockerhub and set up EasyPing with a few changes. You lose some ability such as scripts that use more then just bash, lets say you wanted Python and Python libraries, you'll want to extend the image and make a custom image from it with the needed libraries.

You will need to mount two volumes, the first is the data folder, look at the repository to see whats in it. Rename the example files, this is talked about in the installation page.

To run it,
`docker run -it -v ~/path/to/data:/easyping/data -v ~/path/to/cron:/var/spool/cron/crontabs --name easyping scottscreations:easyping`
