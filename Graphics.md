__NOTE:__ If you are running the Perfect ART Works pack (for RetroArch with Beetle PSX HW core) or other texture replacement that already affects the portraits, __do not__ select any of the portrait-related options below (Resized portraits, Portrait fixes, or PW Roni).

# Resized portraits

Xenogears was released at a time when aspect ratio was not particularly well understood in games development, so there are some inconsistencies in the game's presentation. One such inconsistency is that when the original ROM runs at its native (or storage) aspect ratio, the character portraits used for the main cast's dialogue display as perfect 64x64 pixel squares but the artwork within the squares is stretched along the x-axis, resulting in slightly squashed-looking characters. In contrast, with the same display settings the portraits in the game menu have the correct proportions.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/portraits_unpatched.png" height="537" width="263"></a><br/>
_Dialogue portraits vs menu portraits, without patch_

It's possible that the developers noted the variation from the native aspect ratio when the game was displayed on TVs, and tried to find a compromise that would look best on the majority of home equipment of the time.

The "Resized portraits" option in the patch will correct all character portraits when running the game at its native aspect ratio, and bring them into line with the proportions seen in the menu.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/portraits_patched.png" height="537" width="263"></a><br/>
_Dialogue portraits vs menu portraits, with patch_

__NOTE:__ If your emulator or scaler is stretching the game's overall aspect ratio to 4:3, there is probably no need to apply this fix on top of that - see what looks the most natural on your setup - but be aware that in 4:3 the menu portraits look slightly off (stretched vertically), and so will many other visual elements throughout the game.

This patch includes the same fixes for the minor transparency issues in some portraits mentioned below.

## How do I know if I'm playing the game at its native aspect ratio?

To check the aspect ratio of the game, trigger a battle while in the Gears. When your Gear gets a turn, check the shape of the command ring and the semi-transparent moving reticle. To play at native aspect ratio, adjust your graphics settings until these elements appear as perfect circles and not ovals. 

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/battle_43.jpg" align="centre" height="197" width="263"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/battle_SAR.jpg" align="centre" height="197" width="290"></a>

The resized-portraits patch exists to complement this aspect ratio, which is approximately 3:2 (letterboxed within a 10:7 display aspect ratio). ePSXe will show the game with these proportions by default when you use its "ePSXe core GPU". Other emulators will vary.

# Portrait fixes

This option fixes rogue pixels in some of the default character portraits. It is available for players who do not wish to use the resized portraits, meaning the two features are mutually exclusive. The edited portraits are listed below.

Fei's Sad Portrait - it was missing black pixels on the back of his neck where his hair is.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0493.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/493.png" align="centre"></a>

Adult Emeralda - missing a few black pixels in her right eyelash.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0517.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/517.png" align="centre"></a>

Id - missing black pixel from eyelash.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0521.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/521.png" align="centre"></a>

Miang - 4 stray pixels near the bottom right edge of her portrait. Added 1 pixel to the bottom of her bang on the left side.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0534.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/534.png" align="centre"></a>

Karen - an area of brown pixels top left corner outside her apparent outline, removed them and seems to look right... esp. compared to Khan.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0540.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/540.png" align="centre"></a>

Vanderkaum - missing black pixels in his beard/suit.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0551.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/551.png" align="centre"></a>

Shakhan - missing black pixels on his jawline.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0552.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/552.png" align="centre"></a>

Renk - had stray pixels with a large gap of empty space in lower right corner, moved them down into bottom and cut extra on top.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0553.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/553.png" align="centre"></a>

Breur - removed 1 pixel off edge of cheek.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0554.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/554.png" align="centre"></a>

Stratski - colored in missing pixels on shoulder pad.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0555.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/555.png" align="centre"></a>

Franz - missing few black pixels in eye, removed couple black pixels on top of nose.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0567.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/567.png" align="centre"></a>

Yui - colored in 3 missing pixels from right eye.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0569.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/569.png" align="centre"></a>

Midori - missing 1 black pixel from pupil.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0570.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/570.png" align="centre"></a>

Chief Lee - missing 1 black pixel from chin.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0571.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/571.png" align="centre"></a>

Alice - colored in missing pixels around eyes.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0573.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/573.png" align="centre"></a>

Timothy - missing 1 black pixel on left eye.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/original_portraits/0575.png" align="centre"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/portraits/fixed_portraits/575.png" align="centre"></a>

# PW Roni

Selecting this option will replace Roni Fatima's "recoloured Sigurd" portrait with his more unique design from Perfect Works. The portrait will be sized according to whether the "Resized portraits" option is also selected or not.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/screenshot17.png" align="centre"></a>

# Emeralda cafe fix

When visiting the Breidablik cafe with Emeralda in the party, the original game uses her nanoreactor sprite when ordering food, ostensibly as a deliberate easter egg. This additional option will display her normal sitting sprite in this scenario instead.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/images/screenshots/screenshot18.png" align="centre"></a>