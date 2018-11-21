```Note: All folders references are within the installation folder```

## Generate Color Permutations of a SVG

This script generates different SVGs based on an original and some given color schemes. 

Input Location for files: *templates*

Output Location: *svg_output*

Tip #1: Define your own Custom color schemes in color_schemes.txt
Colors must be defined using Hexadecimal Format (no # symbol).

Tip #2: The script assumes that the colors you want to swap out are #cf211b #64c93f #4b90e5. If you would like to change the colors there, put a line at the top of your file starting with '>', you can then specify the colors you would like to replace instead.

## Convert SVGs to Wonderdraft PNG

This script generates trees or symbols for Wonderdraft from the svgs produced with the previous script.
Outputs in 'trees' or 'symbols' accordingly.

## Prepare City Map for Wonderdraft
 * Create a map here: https://watabou.itch.io/medieval-fantasy-city-generator
 * Export > SVG
 ** Two Options
   * Place into templates/ folder and generate some color variants with the other script
   * Place directly into svg_output
 * Run the script and it will produce a png for you to import in your symbols folder