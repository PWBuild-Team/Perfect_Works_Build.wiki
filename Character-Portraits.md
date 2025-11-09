# What does this do?

Xenogears was released at a time when aspect ratio was not particularly well understood in games development, so there are some inconsistencies in the game's presentation. One such inconsistency is that when the original ROM runs at its native (or storage) aspect ratio, the character portraits used for the main cast's dialogue display as perfect 64x64 pixel squares but the artwork within the squares is stretched along the x-axis, resulting in slightly squashed-looking characters. In contrast, with the same display settings the portraits in the game menu have the correct proportions.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/portraits_unpatched.png" height="537" width="263"></a><br/>
_Dialogue portraits vs menu portraits, without patch_

It's possible that the developers noted the variation from the native aspect ratio when the game was displayed on TVs, and tried to find a compromise that would look best on the majority of home equipment of the time.

The "Resized portraits" option in the patch will correct all character portraits when running the game at its native aspect ratio, and bring them into line with the proportions seen in the menu.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/portraits_patched.png" height="537" width="263"></a><br/>
_Dialogue portraits vs menu portraits, with patch_

__NOTE:__ If your emulator or scaler is stretching the game's overall aspect ratio to 4:3, there is probably no need to apply this fix on top of that - see what looks the most natural on your setup - but be aware that in 4:3 the menu portraits look slightly off (stretched vertically), and so will many other visual elements throughout the game. If you are running the Perfect ART Works pack or other texture replacement that already improves the portraits, do not select this option.

This patch includes fixes for the minor transparency issues in some portraits (the most well known being adult Emeralda's eyebrow).

# How do I know if I'm playing the game at its native aspect ratio?

To check the aspect ratio of the game, trigger a battle while in the Gears. When your Gear gets a turn, check the shape of the command ring and the semi-transparent moving reticle. To play at native aspect ratio, adjust your graphics settings until these elements appear as perfect circles and not ovals. 

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/battle_43.jpg" align="centre" height="197" width="263"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/battle_SAR.jpg" align="centre" height="197" width="290"></a>

The portraits patch exists to complement this aspect ratio, which is approximately 3:2. ePSXe will show the game with these proportions by default when you use its "ePSXe core GPU". Other emulators will vary.

# PW Roni option

Selecting this option will replace Roni Fatima's "recoloured Sigurd" portrait with his more unique design from Perfect Works. The portrait will be sized according to whether the "Resized portraits" option is also selected or not.