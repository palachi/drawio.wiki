# How to clone and run this repository locally to allow debugging
1. This is only possible in Firefox (not Chrome) as far as I know so you need to have Firefox
2. Open Firefox and type in the address bar about:config
3. Search for privacy.file_unique_origin and set it to false

Now you should be able to run draw.io by giving a path to index.html file for example on my system this is:
file:///Users/epalachi/drawio/src/main/webapp/index.html

However, you won't be able to debug since it loads a minified file call app.min.js which is created by running Ant on build.xml (found under drawio/etc/build). This file has all the names shortened as well as indentations which makes it very hard to debug.

To solve this draw.io has a dev=1 mode by adding dev=1 parameter to the index.html file. I.e. in my system I have to go to the URL
file:///Users/epalachi/drawio/src/main/webapp/index.html?dev=1

But to make this work I had to do the following:
1. Clone MxGraph2 to my local filesystem - this is the development version of MxGraph. You need to have it at the same level as your local draw.io repository. For example, in my system I have both drawio and mxgarph2 folder under my home directory.<br>
The clone command: _git clone https://github.com/jgraph/mxgraph2.git_
2. Next I had to change index.html (in drawio/src/main/webapp/index.html) line 249 from <br>
mxDevUrl = '../../../../../mxgraph2'; <br>
To:<br>
mxDevUrl = '../../../../mxgraph2';<br>
So it will load the mxgraph2 scripts.<br>
<br>
Now I can go to file:///Users/epalachi/drawio/src/main/webapp/index.html?dev=1 and debug, although I am getting a message box when loading the site ([Dev] Bootstrap script change requires update of CSP) - I am just ignoring it for now.