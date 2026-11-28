<img src="ressources/images/lambda.png" alt="Lambda logo" height="100" >

Lambda is an experimental userland for the Numworks graphing calculator. It allows you to have numerous graphical customization features and ensures a permanent backup of your files even after a reset.  

<img src="ressources/images/example_os.gif" width=320 alt="Example userland">  

For installation instructions, please refer to the [installation guide](#installation-guide)

# Clarifications
A userland differs from an OS because it is more restricted. The difference between Lambda and Upsilon or Omega is therefore that the latter two are operating systems.
A userland is not permanent after a reset. During a reset, the calculator reverts to Epsilon. This is not the case with a bootloader such as Upsilon or Omega.
- Epsilon is the official OS of Numworks.
- Lambda is a fork of Epsilon but nevertheless remains a userland.
- During a reset, lambda does not disappear, you just need to relaunch it using the launcher.
- The compatible Numworks calculators are `N0110`, `N0115`, and `N0120`. For `N0100`, it hasn't been tested, but permanent storage and runtime theme import should cause the calculator to crash.

---

# Table of Contents
- [Features](#functionalities)
- [Launcher](#launcher)
- [Clock](#clock)
- [Lambda App](#lambda-app)
- [Customization](#customization)
- [Shortcuts](#shortcuts)
- [Python](#python)
- [All wallpapers](#all-backgrounds)
- [Animations](#animation)
- [Permanent storage](#permanent-storage)
- [Tutorials](#tutorials)
- [Installation guide](#installation-guide)

---

# Presentation
## Functionalities
Lambda offers you several features :
- Themes integrated directly into the userland.

To change them you need to go into the [Lambda](#lambda-app) application.
Below are some examples :  
**Classic Lambda**  
<img src="ressources/images/lambda_classic_theme.png" alt="Lambda classic theme">  
**Lambda 2**  
<img src="ressources/images/lambda_2_theme.png" alt="Lambda 2 theme">  
**Town**  
This theme is animated. However, the animation remains basic, with lights flashing on the buildings.
<img src="ressources/images/town_theme.gif" alt="Town theme">  
**Epsilon**  
<img src="ressources/images/epsilon_theme.png" alt="Epsilon theme">  

**Community Wallpapers :**  
<img src="themes/ghibli/home_1.png" alt="Home 1">  
<img src="themes/ghibli/home_2.png" alt="Home 2">  
<img src="themes/ghibli/home_3.png" alt="Home 3">  
<img src="themes/ghibli/explorer.png" alt="Explorer">  
<img src="themes/ghibli/menu.png" alt="Menu">  

[See more here](https://github.com/100Sp4rk100/Lambda-OS/tree/master/themes)

- Other wallpapers are also included.

See [all wallpapers](#all-backgrounds).

- A Clock

This feature remains experimental. Indeed, when the calculator is turned off, it shuts down. Therefore, there is an `OFF` application to prevent this.

- Different types of icons

You can change it from the [Lambda](#lambda-app) application.
The icons are available in the most classic square format or in a round format which gives a more modern effect.  
<img src="ressources/images/square.png" alt="Square icons">  
<img src="ressources/images/circle.png" alt="Circle icons">  

- The ability to create and load your own theme at runtime.

For more information, see the [customisation](#customization) section.

- the ability to add a custom animation to the home screen.

An example of animation is this Minecraft creeper animation :  
<img src="ressources/images/creeper.gif" alt="Creeper">  

This animation is available in the folder: `apps/animation/animations/creeper.bin`.

To create your own, see the [customisation](#customization) section.

- A permanent storage system to prevent data loss after a reset. This storage is also significantly larger than the official system.
For more information, see the [permanent storage](#permanent-storage) section.

## Launcher
The launcher is only useful for those using a calculator with the official Numworks bootloader. With a bootloader like Upsilon or Omega, the launcher will be useless and may even cause the device to crash.

The calculator `N0100` is not supported by userland.

The launcher allows you to fully utilize the userland. Without it, you won't be able to use runtime theme loading to its full potential, and the permanent file system will be unusable.

To install it, download it [here](https://raw.githubusercontent.com/100Sp4rk100/Lambda-OS/master/ressources/Lambda_OS.nwa) and install it from the [Numworks external apps installer](https://my.numworks.com/apps). You will need to be logged into your Numworks account to do this.

Finally, open it and press 1.

Before install the launcher, you need to follow the [installation guide](#installation-guide).

## Clock
You now have the time on your calculator.
This feature remains experimental. Indeed, when the calculator is turned off, it shuts down. Therefore, there is an `OFF` application to prevent this.

> [!WARNING]
> The clock drain the battery very fast. You shouldn't use it all the time.

## Lambda App
This application contains all the settings related to the functionalities added by the Lambda userland.
You can set the clock and reset it. You can also change themes, icon visuals, and enable or disable animation on the home screen.

The main menu :  
<img src="ressources/images/lambda app.png" alt="Lambda app">  
The themes menu :  
<img src="ressources/images/lambda app 2.png" alt="Lambda app theme menu">  
The menu for selecting the theme :  
<img src="ressources/images/lambda app 3.png" alt="Lambda app select theme">  
The clock menu :  
<img src="ressources/images/lambda app 4.png" alt="Lambda app clock menu">  

## Customization

### Dynamic Profile
You can create and load dynamic profiles from this [website](https://100sp4rk100.github.io/Lambda-Theme-Maker-WebSite/).

The loaded theme will then be called `profile.theme`. If you want to store several, rename it with another name ending in `.theme` and you will be able to activate it from the `Explorer` application.

You can import a `.theme` using [Lambda File Exchanger](https://100sp4rk100.github.io/Lambda-File-Exchanger/) or [Upsilon File Exchanger](https://yaya-cout.github.io/Numworks-connector/#/)

For more information on how to create a dynamic profile, refer to the [tutorials](#tutorials) section.

[See somes users theme here](https://github.com/100Sp4rk100/Lambda-OS/tree/master/themes).

### Add a wallpaper
To add a background by recompiling the userland, you need to add your image in `PNG` format to this folder: `apps/theme_gestion/customs_backgrounds`.
Then, to use it with a dynamic profile, you will need to calculate its background number as follows: `position in the folder` + 4.
For example, for `apps/theme_gestion/customs_backgrounds/example.png`, which is in the first position in the folder, you need to enter `1+4=5`.

Note that you can still add a wallpaper using the dynamic profile without recompiling everything. This option is useful if you want several custom wallpapers.

## Shortcuts
Shortcuts are only available on the start screen.
There are two of them :
- `Toolbox` to open the `Lambda` application
- `Ans` to open the `settings`

## Python
Clock management has been added to the `time` module.
*To set time :*
```python
import time
time.setTime(15, 2, 59) # h, m, s
```

*To get time :*
```python
import time
time.getTime()
```

*To reset time :*
```python
import time
time.resetTime()
```

## All Backgrounds
To use it in a `dynamic profile` you have to put the number of the background. It works with integrated backgrounds and all the backgrounds you add.

- 1  
<img src="ressources/images/lambda_classic.png" alt="Lambda classic">  

- 2  
<img src="ressources/images/lambda_2.png" alt="Lambda 2">  

- 3  
<img src="ressources/images/town.png" alt="Town">  

- 4  
<img src="ressources/images/blossom.png" alt="Blossom">  

- 5  
It's an image adding in forlder `apps/theme_gestion/customs_backgrounds`.  
<img src="ressources/images/example.png" alt="Blossom">  

## Animation
To select an animation, you need to go to the `Explorer` application and select a `.anim`.
To stop it, you need to go into the `Lambda` application.
You can import a `.anim` file using [Lambda File Exchanger](https://100sp4rk100.github.io/Lambda-File-Exchanger/) or [Upsilon File Exchanger](https://yaya-cout.github.io/Numworks-connector/#/)
For more information on creating a custom animation, see the [tutorials](#tutorials) section.

# Permanent Storage
> [!WARNING]
> The first time or after installation with a binary file, you need to format the flash.

Permanent storage management is in the `Explorer` application.
Within the application, there are two categories :
- So-called temporary files
- Internal files  

<img src="ressources/images/explorer app.png" alt="Explorer app">  

The temporary files correspond to the Epsilon base files.
Internal files are part of the Lambda system.
Formatting temporary or internal files will irreversibly delete all associated system files.

When you select a file, you get this interface :  

<img src="ressources/images/explorer app 2.png" alt="Explorer app select file">  

- The field containing the name allows you to rename the file
- The delete button will irreversibly delete the file
- The move button moves the file to the other file system. For example, if it's an internal file, it will be moved as a temporary file.
- The copy button copies the file to the other file system.
- The `Unavailable` button is only usable for `.theme` and `.anim` files. It will then activate the file and will be marked as `Activate`. For a `.theme` file, this will activate the file's theme, and for a `.anim` file, it will activate the animation on the home screen.

For internal files, you will find important information at the bottom :  
<img src="ressources/images/explorer app 3.png" alt="Explorer app internal">  
The green text indicates the space occupied by visible files. The red text indicates the space occupied by deleted files. To actually delete them, you must use Lambda File Exchanger.

---
# Tutorials
## Create a dynamic profile
You can create and load a dynamic theme with this [site](https://100sp4rk100.github.io/Lambda-Theme-Maker-WebSite/).

- In this first section, we will define the colors of the theme:

<img src="ressources/images/maker_1.png" alt="Theme Maker all colors">

For this step, it's up to you to test and experiment.  
Note that some colors have a specific purpose:

- `TextHillightColor` which is used when you select an application from the home screen.
- `TextColor` which is the color of the application names from the home screen.
- `BackgroundColor` which corresponds to the background colors on the home screen only if you do not activate the wallpaper or if exam mode is activated.
- `BackgroundColorHilight` which corresponds to the background color of selected text on the home screen only if you do not activate the wallpaper or if exam mode is activated.  

To help you, on `Lambda Classic` theme, we change theses colors :  
- `YellowDark` = `0x4AC514`  
- `YellowLight` = `0x66ed2a`  
- `GrayWhite` = `0x3B3B3B`  
- `GrayVeryDark` = `0x4AC514`  
- `Select` = `0x5d5d5d`  
- `WallScreen` = `0x3B3B3B`  
- `WallScreenDark` = `0x5d5d5d`  
- `PopUpTitleBackground` = `0x4AC514`  
- `KDColorBlack` = `0x4AC514`  
- `KDColorWhite` = `0x3B3B3B`  
- `TextHillightColor` = `0x0000FF`  
- `TextColor` = `0x4AC514`  
- `BackgroundColor` = `0x3B3B3B`  
- `BackgroundColorHilight` = `0x5d5d5d`  

- Next, there's a section to further customize the home screen:

<img src="ressources/images/maker_2.png" alt="Theme Maker personalization of style">

Here, `Icons in a circle` changes the shape of the icons. If the box is checked, the icons will be circular; otherwise, they will be square. The square shape is the default shape for Epsilon.

If the `Dynamic colors on images` option is checked, the icons will adapt in color. This means that the yellow part of the Epsilon icons will be replaced by the color you defined in `YellowDark`.
If this option is not selected, you will be asked to choose an icon profile. You will have the choice between Epsilon icons or Lambda icons.

- In the next section, we will focus on the wallpaper :  
<img src="ressources/images/maker_3.png" alt="Theme Maker personalization of background">  

You have the option to enable or disable the wallpaper.
If you activate it, you will have the choice between choosing a wallpaper integrated into the userland or importing one yourself.
If you do not import one, to get its number, refer to the section [all wallpapers](#all-backgrounds).
You can also add your own wallpapers during compilation, as explained in the "Add a wallpaper" section. This will allow you to add more than one.

- Finally, you will be able to change the icons to your own images :  
<img src="ressources/images/maker_4.png" alt="Theme Maker personalization of icons">  
You simply need to import your images, which will be automatically resized. You don't have to change all the icons. Those that remain unchanged will be those defined by the icon profile or by `Dynamic colors on images`.

To flash your theme, simply connect the calculator and click `Upload`. You also have the option to remove the calculator's theme.

If you want to share your theme with friends, click on `Download theme`, and then simply import it with `Import theme`.

**Tips:**
If you want to test a theme with a custom background or icons, first test the colors without the icons and background, as this will significantly speed up the theme download to the calculator. Once you've selected the desired colors, re-enable the icons and background.

[See somes users theme here](https://github.com/100Sp4rk100/Lambda-OS/tree/master/themes).

## Create a custom animation
<img src="ressources/images/creeper.gif" alt="Creeper">  

For this tutorial, you will need the files located in the `resources/Python` folder of the repository or in the `apps/animation/python` folder after compiling the userland. The second option will allow you to access the creeper animation example, which is significantly more complex than what we will cover here.

I suggest we create a simple cube that flashes in 2 colors.
To do this, you need to create a 16x16 image :  
<img src="ressources/images/anim_1.png" alt="Animation base image" style="height: 100px;">  
I kept it simple, just a blue cube.
Now we need to convert this image into binary format. To do this, we will use the program `img2bin.py`.
To do this, we will run this command :

```sh
python img2bin.py base.png
```
We therefore obtain a file `base.bin`.

To check if this worked correctly, you can do the following:

```sh
python bin_viewer.py base.bin
```

Now we need to create a `JSON` file that will contain our animation.
The base file should look like this :
```json
{
    "base":"base.bin",
    "time":1000,
    "replacement_color":"0xFFFFFF",
    "position":[50, 208],
    "animation":[]
}
```
Here, in the `base` field, you need to define the path to our previously created binary image. In `time`, the animation's refresh rate in milliseconds. In `replacement_color`, the color that will be considered transparent. This won't be useful to us, but in the creeper example, it was `0xED1C24`. In the `position` field, we define the animation's position.
It is the `animation` field that will allow us to animate our cube.
We will now add our first frame to the animation. To do this, we will add the following to the `animation` list :
```json
{
    "comment": "Red",
    "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
    "colors": ["0xED1C24", "0xED1C24", "0xED1C24", "0xED1C24"],
    "codes": []
}
```
The `comment` field is optional but allows for better readability.
Don't panic, I'll explain !
We defined the list of pixels that change in this frame. To do this, we entered their coordinates into the image.
In the `colors` field, we entered their new colors, which are `0xED1C24`. If we wanted them to become transparent, we would have entered `0xFFFFFF`.
At this frame, the image will therefore be :  
<img src="ressources/images/anim_2.png" alt="Animation frame 1" style="height: 100px;">  

Don't panic when trying to compile the pixel list. If you have a large change, simply have the two frames as an image and use the `pixels_diff.py` script :

```sh
python pixels_diff.py frame_1.png frame_2.png
```

You will get the list of pixels and colors that changed between frame 1 and 2.

We just want to make the red dots blink, so we'll define the frame's action. To do this, we'll simply return to the initial state using `loop`.
So we get this :
```json
{
    "comment": "Red",
    "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
    "colors": ["0xED1C24", "0xED1C24", "0xED1C24", "0xED1C24"],
    "codes": [["loop", []]]
}
```
We have added a code. Each code must have its own list of arguments (even if empty!).
Note that you must use an exit code for each frame. You can choose between `loop`, `next`, or `jump`.

Here are all the possible codes :
| Code | Arguments | Use |
|------|-----------|-------------|
| loop |[]| returns to the initial state by resetting the variables to 0 |
| move | [x, y] | moves the animation by x and y pixels |
| next | [] | move to the next frame |
| jump | [frame] | jumps to the given frame |
| add_0 | [value] | adds `value` to the variable 0 |
| add_1 | [value] | adds `value` to variable 1 |
| add_2 | [value] | adds `value` to variable 2 |
| add_3 | [value] | adds `value` to variable 3 |
| case | [variable/ value, operation, variable/ value] | performs the condition given between argument 0 and argument 2. There are 3 possible operations |
| set_0 | [value] | sets the variable 0 to `value` |
| set_1 | [value] | sets variable 1 to `value` |
| set_2 | [value] | sets variable 2 to `value` |
| set_3 | [value] | sets the variable 3 to `value` |

Possible operations :
| Operation | Explanation |
|------------|--------------|
| "lower" | Corresponds to < |
| "higher" | Corresponds to > |
| "equal" | Corresponds to = |

In the case of a `case`, you can enter either a numeric value or a variable. To specify a variable, use the following :
| Variable |
|----------|
|var_0|
|var_1|
|var_2|
|var_3|

The `case` statement executes the first code after it if the result is true, and the second if it is false. Therefore, it is necessary to place two actions after a `case` statement.

Now that you know the codes, let's do something more complex.
We will make our cube blink red 4 times then green 4 times before returning to red.
We will therefore create a second frame with the pixel change highlighted in green :
```json
{
    "comment": "Green",
    "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
    "colors": ["0x00FF00", "0x00FF00", "0x00FF00", "0x00FF00"],
    "codes": []
}
```

This gives us the following code :
```json
{
    "base":"base.bin",
    "time":1000,
    "replacement_color":"0xFFFFFF",
    "position":[50, 208],
    "animation":[
        {
            "comment": "Red",
            "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
            "colors": ["0xED1C24", "0xED1C24", "0xED1C24", "0xED1C24"],
            "codes": []
        },
        {
            "comment": "Green",
            "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
            "colors": ["0x00FF00", "0x00FF00", "0x00FF00", "0x00FF00"],
            "codes": []
        }
    ]
}
```

Let's move on to the programming.
To make the red pixel blink 4 times, we will use a variable :
```json
{
    "comment": "Red",
    "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
    "colors": ["0xED1C24", "0xED1C24", "0xED1C24", "0xED1C24"],
    "codes": [
        ["add_0", [1]],
        ["case", ["var_0", "lower", 4]],
        ["jump", [0]],
        ["next", []]
    ]
}
```
Here, we start by incrementing the variable 0 by 1, then we check if it is less than 4. If so, we jump to frame 0, that is, the same frame, otherwise we move on to the next one.

Let's code the following frame :
```json
{
    "comment": "Green",
    "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
    "colors": ["0x00FF00", "0x00FF00", "0x00FF00", "0x00FF00"],
    "codes": [
        ["add_1", [1]],
        ["case", ["var_1", "lower", 4]],
        ["jump", [1]],
        ["loop", []]
    ]
}
```
We repeat the same pattern but with variable 1. When changing frames, we use `loop` to return to the initial state by resetting the variables.

The final code is therefore :
```json
{
    "base":"base.bin",
    "time":1000,
    "replacement_color":"0xFFFFFF",
    "position":[50, 208],
    "animation":[
        {
            "comment": "Red",
            "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
            "colors": ["0xED1C24", "0xED1C24", "0xED1C24", "0xED1C24"],
            "codes": [
                ["add_0", [1]],
                ["case", ["var_0", "lower", 4]],
                ["jump", [0]],
                ["next", []]
            ]
        },
        {
            "comment": "Green",
            "pixels": [[8, 8], [9, 8], [8, 9], [9, 9]],
            "colors": ["0x00FF00", "0x00FF00", "0x00FF00", "0x00FF00"],
            "codes": [
                ["add_1", [1]],
                ["case", ["var_1", "lower", 4]],
                ["jump", [1]],
                ["loop", []]
            ]
        }
    ]
}
```

Now, let's compile the animation. To do this, we'll run this command :
```sh
python make_animation.py animation.json
```
We will obtain a file named `animation.anim`.

To view the animation without flashing it on the calculator, you can run this command :
```sh
python animation_viewer.py animation.anim
```

And there you have it, all you have to do now is flash your animation with [Lambda File Exchanger](https://100sp4rk100.github.io/Lambda-File-Exchanger/) or [Upsilon File Exchanger](https://yaya-cout.github.io/Numworks-connector/#/).

## Using Lambda File Exchanger
Lambda File Exchanger allows you to manage your files in permanent and temporary storage.
As a reminder, so-called external files are not permanent to the rest, unlike internal files.
When connecting the calculator, loading internal files takes time; please wait until this loading is complete before performing any operation.

Managing external storage is quite simple :  
<img src="ressources/images/manager_1.png" alt="File Exchanger external">  
You can add, delete, and upload a file.
You also have the option to format the storage, which will delete all files.

Let's now look at internal storage management :  
<img src="ressources/images/manager_2.png" alt="File Exchanger internal">  
The green bar indicates the space occupied by visible files. The red bar indicates the space occupied by deleted files.
You can also format the storage and download the files.
When you delete or import a file, to synchronize it with the calculator, you must click on `Synchronize files`. Since this operation takes time, it is advisable to make all the desired changes before clicking.

---

# Installation Guide
You have 2 options to compile and install Lambda OS.
> [!TIP]
> Method 1 is recommended because of its simplicity.

**Method 1:**
The first method requires a GitHub account.
Note that if you want to modify the code yourself, you will need to use the second method.

1) Download the [github-actions-compile.yml](https://github.com/100Sp4rk100/Lambda-OS/blob/master/ressources/github-actions-compile.yml) file.

2) Go to GitHub and create a new repository like this:
<img src="ressources/images/compilation_git_action_1.png" alt="Compilation github action create repository">  

> [!CAUTION]
> Please make sure your repository is private to comply with the Epsilon/Lambda OS license !

3) Then create a new file like this:  
<img src="ressources/images/compilation_git_action_2.png" alt="Compilation github action create new file">  

In the name field, copy and paste `.github/workflows/github-actions-compile.yml`

Then drag the previously downloaded `github-actions-compile.yml` file into the text area to upload it.
<img src="ressources/images/compilation_git_action_3.png" alt="Compilation github action upload file">  

Click on `Commit changes`, add a message, then click `Commit changes` again.
<img src="ressources/images/compilation_git_action_4.png" alt="Compilation github action commit file">  

4) Go back to the root of the repository and click on `Actions`.
<img src="ressources/images/compilation_git_action_5.png" alt="Compilation github action action button">  

5) Click on `Github Actions Compile lambda OS`, then click on `Run workflow`.

Fill in the required information :
- `Version of Epsilon`
- `Model of NumWorks`
- Choose whether you want the ability to install external applications
- If so, you will need to enter the addresses provided by `Lambda Installer`.

You can find all the necessary information on [NumWorks Infos](https://100sp4rk100.github.io/Numworks-Infos/):  
<img src="ressources/images/compilation_git_action_9.png" alt="Compilation github action numworks-infos">  

> [!WARNING]
> To find out the model, look at the back of your NumWorks calculator. It should look like N0xxx.

> [!WARNING]
> The version with external apps is very unstable ! You may experience random crashes.

<img src="ressources/images/compilation_git_action_6.png" alt="Compilation github action options">  

After entering all the required information, click on `Run workflow`.

6) Wait for the compilation to finish (when the dot turns green).
Then click on `compile`:
<img src="ressources/images/compilation_git_action_7.png" alt="Compilation github action clic compile">  

7) Scroll down to `Download BIN file` and click on the link to download it.
<img src="ressources/images/compilation_git_action_8.png" alt="Compilation github action download file">  

Then extract the binary file from the ZIP archive.

8) Go to the [WebDFU](https://ti-planet.github.io/webdfu_numworks/n0110/) website to install the OS.
- Reset your calculator using the button on the back while holding down 6.
- Connect your calculator.
- Import the binary file.
- Click on `Flash Slot B Userland (0x90410000)`.

<img src="ressources/images/compilation_git_action_10.png" alt="Compilation github action webdfu">  

Once the installation is complete, you will have Lambda.  
If you still on Epsilon you can check if lambda is installed by reconnect your calculator and clic on `Boot Slot B Userland (0x90410000)`. If it's OK go to the next step.

> [!IMPORTANT]
> After the installation, your calculator may remain stuck on the NumWorks/rescue screen. If this happens, update your calculator and repeat step 8. If your calculator was not up to date, you will need to start again from step 5 (after updating it).

9) Finally, go to the settings, select reset, and install the [launcher](#launcher).

**Method 2:**
**On Windows you need to use WSL or [MSYS2](https://www.msys2.org/) app.**
For MSYS2 use the `MINGW64` terminal.

To obtain the lambda userland code, you need to get the official Numworks code. To do this, run these commands in a terminal :
```sh
git clone https://github.com/numworks/epsilon.git
cd epsilon
```

---
**This part is optionnal :**

Then install require tools with :
```sh
chmod +x tools/setup.sh && tools/setup.sh
```
Maybe you need to commit somes changes :
```sh
git add .
git commit -m "somes changes"
```
---

Now we switch to the correct branch :
```sh
git checkout version-23
```

Next you need to download the patch file: <a href="https://raw.githubusercontent.com/100Sp4rk100/Lambda-OS/master/ressources/epsilon-v23.patch" download>epsilon-v23.patch</a>, in the `ressources/epsilon-v23.patch` folder or from the `release` section.

Move it to the `epsilon` folder and run the command :
```sh
git apply epsilon-v23.patch
```

It is important to change the target version in the `build/config.mak` file.
To do this, turn on your calculator and go to Settings, then `About`, and note the `Software version`. Finally, in the `build/config.mak` file, replace `EPSILON_VERSION` with the one you found earlier.

Now we need to compile the userland. To do this, run these commands :
***For the calculator :***
Clean :
```sh
make clean
```
Compile the userland :
```sh
make -j16 MODEL=your_model userland.B.dfu
```
Note that `-j16` corresponds to the number of cores in your processor. In this case, 16. 

Flash the userland :
```sh
python3 build/device/dfu.py -s 0x90410000:leave -D output/release/device/your_model/userland/userland.B.dfu
```

If you want to have external apps, you should run these commands instead :
```sh
make clean
make -j16 MODEL=your_model userland.allow3rdparty.B.dfu
python3 build/device/dfu.py -s 0x90410000:leave -D output/release/device/your_model/userland/userland.allow3rdparty.B.dfu
```

> [!WARNING]
> The version with external apps is very unstable ! You may experience random crashes.

**Finally**, go to settings and reset it. Then use the [launcher](#launcher) to relaunch userland.


If you encounter problems with flash with Python, compile the userland with this command :
```sh
make -j16 MODEL=your_model userland.B.bin
```
And flash the file `output/release/device/your_model/userland/userland.B.bin` with this [website](https://ti-planet.github.io/webdfu_numworks/n0110/) by clicking on button with this adress : `0x90410000`.

***For the simulator :***
```sh
make PLATFORM=simulator clean
make -j16 PLATFORM=simulator epsilon_run
```
