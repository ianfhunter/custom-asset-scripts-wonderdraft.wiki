### Installation

Install Python3 (https://www.python.org/downloads/windows/)
You can install using requirements.txt and pip3

For the imagemagick engine (windows), download here http://www.imagemagick.org/script/download.php#windows

### Required Python packages

**tqdm** - https://pypi.org/project/tqdm/  
**svglib _ver 0.9.0 Beta_** - https://pypi.org/project/svglib/  
**pycairo** - https://pypi.org/project/pycairo/  

### Switching Render Engines

A default is set for both Windows and Unix, but you may wish to change this for performance or other feature reasons.

Currently to change this you must change the `RENDER_ENGINE` variable to the appropriate string.

You may also need to change PATH_TO_IMAGEMAGICK & PATH_TO_INKSCAPE if they do not match up.