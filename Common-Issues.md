# Common Issues

## Problems Setting Up the Repository
<a name="none_of_the_submodules_loaded"></a>**None of the submodules loaded**<br>
Try:<br>
`git submodule update --init --recursive`

## Console Errors
**Uncaught SyntaxError: Unexpected token <**<br>
This probably means the browser attempted to load a JavaScript file that was missing.  Angular returns the home page HTML file instead which causes a SyntaxError. Verify the file actually exists.<br>
If the file is missing and is part of a submodule (e.g. Popcorn) see: [[None of the submodules loaded|Common-Issues#none_of_the_submodules_loaded]].