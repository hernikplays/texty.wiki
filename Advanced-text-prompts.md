This page shows stuff you can do inside text prompts

## Colors
You can put color codes into a text prompt using `&CODE` format. The code will be replaced with a color from the [colorama](https://pypi.org/project/colorama/) library.

Currently you can only color the foreground (the text).

| Code         | Color     |
|--------------|-----------|
| &a      | GREEN      |
| &b      | CYAN  |
| &c      | RED  |
| &e      | YELLOW |
| &f      | WHITE |
| &5      | MAGENTA |
| &9      | BLUE |
| &r      | RESET |

## Animations
You can include text animations, that appear before the text prompt. The ascii animations are text files, one per each frame, inside a zip with a `.asc` extension. Currently they reside inside the `assets` folder. (Unzip the example for more)

You can either draw yourself or use software like [JAVE](http://www.jave.de/) to make the process more easier (supports exporting frame by frame animations).

To show the animation before the text prompt, simply add `{ascfilename}` anywhere in the text prompt. Check out the example for more.