# Common Issues

## Problems Setting Up the Repository
<a name="none_of_the_submodules_loaded"></a>**None of the submodules loaded**<br>
Try:<br>
`git submodule update --init --recursive`

## Console Errors
**Uncaught SyntaxError: Unexpected token <**<br>
This probably means the browser attempted to load a JavaScript file that was missing.  Angular returns the home page HTML file instead which causes a SyntaxError. Verify the file actually exists.<br>
If the file is missing and is part of a submodule (e.g. Popcorn) see: [[None of the submodules loaded|Common-Issues#none_of_the_submodules_loaded]].

**TypeError: Cannot read property 'farm' of undefined**<br>
This is not a critical error, but usually means the Flickr API key is missing in the config.

## Other Problems
**Vagrant API Won't Run**<br>
Currently several dependencies seem to be missing from requirements.txt. Try:<br>
`vagrant ssh`<br>
`sudo pip install Werkzeug`<br>
`sudo pip install jinja2`<br>
`sudo pip install itsdangerous`<br>
`sudo pip install httplib2`<br>
`sudo pip install oauth2`<br>
`sudo pip install simplejson`<br>
`sudo pip install requests`<br>
`sudo pip install pycaption` (Note: pycaption seems to be already mentioned in requirements.txt)<br>

**Vagrant Won't Set Up Video Symlinks**<br>
Some versions of VirtualBox have trouble with symlinks. Try updating to the latest version.

**Vagrant Error: Unknown configuration section 'hostsupdater'.**<br>
Install the hostsupdater plugin:<br>
`vagrant plugin install vagrant-hostsupdater`