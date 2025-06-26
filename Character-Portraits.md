# What does this do?

When the original Xenogears ROM runs at its native aspect ratio, the character portraits used for the main cast dialogue display as perfect 64x64 pixel squares, but for some reason the artwork within the squares is stretched along the x-axis, resulting in slightly squashed-looking characters. In contrast, with the same display settings the portraits in the game menu have the correct proportions.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/screenshots/portraits_unpatched.png" height="537" width="263"></a><br/>
_Dialogue portraits vs menu portraits, without patch_

It's not clear why this was done, and notably not all of the portraits are stretched to the same degree, suggesting they each might have been resized individually. It's possible that the developers noted some variation from the native aspect ratio when the game was displayed on TVs, and tried to find a compromise that would look best on the majority of home equipment of the time. It's also possible that someone was ordered to just fill up as much of the horizontal width in each square as they could, with no real attention to the image proportions. Or were the portraits simply squashed a little to match the chibi style of the sprites?

In any case, this option in the patch will correct all character portraits when running the game at its native aspect ratio, and bring them into line with the proportions seen in the menu.

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/screenshots/portraits_patched.png" height="537" width="263"></a><br/>
_Dialogue portraits vs menu portraits, with patch_

__NOTE:__ If your emulator or scaler is already applying some kind of correction to the game's overall aspect ratio, there is probably no need to apply this fix on top of that - see what looks the most natural on your setup - but be aware that in this case the menu portraits look slightly off (stretched vertically). It also doesn't need to be applied if you are running the Perfect ART Works pack as that corrects the portraits already.

This patch also fixes minor transparency issues in some portraits (the most well known being adult Emeralda's eyebrow), and replaces Roni Fatima's "recoloured Sigurd" portrait with his unique design from Perfect Works.

# How do I know if I'm playing the game at its native aspect ratio?

To check the aspect ratio of the game, trigger a battle while in the Gears. When your Gear gets a turn, check the shape of the command ring and the semi-transparent moving reticle. To play at native aspect ratio, adjust your graphics settings until these elements appear as perfect circles and not ovals. 

<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/screenshots/battle_43.jpg" align="centre" height="197" width="263"></a>
<a><img src="https://raw.githubusercontent.com/NoharOSP/Perfect_Works_Build/main/screenshots/battle_SAR.jpg" align="centre" height="197" width="290"></a>

The portraits patch exists to complement this aspect ratio, which is approximately 3:2. ePSXe will show the game with these proportions by default when you use its core GPU. Other emulators will vary.