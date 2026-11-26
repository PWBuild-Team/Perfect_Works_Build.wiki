This page highlights changes that are always applied to the ROM, either with the 'bug fixes only' option or any other combination of patches selected by the user. The changes primarily deal with bugs or oddities in the original release.

# Battle
* Citan's sword animations are faster.
* A bug with Deus' first fight which can freeze the game if he tries to use his HP halve move from a side angle has been fixed.
* A bug has been fixed with the Gear shop where, if the Parts menu was opened, Ether amp boosts from a Gear's equipment were removed.  
* Billy's Ether ammo will now change the element of the Ether gun when re-equipped. Offset changed: 2B888-2B8F3.
* Def Up abilities now work. Offset changed: 27C28.

# UI
* New Game is no longer one word in the title screen.
* Skills are now referred to as Deathblows in the menu.
* In battle, 'total damage' text has been changed to just 'total', since some attacks can heal.
* Defense in the command ring during battle has been renamed to Defend.
* A rogue pixel in the Gear battle interface has been removed.
* MP has been corrected to EP in the character-selection screen.
* The Power Shut Down alert has been changed to Stall.
* The Eth Eng Out of Control alert has been changed to Ether-machine Fault.
* The Eth Eng Shutdown alert has been changed to Ether Amp Down.
* The Out of Fuel alert has been changed to Low On Fuel.
* The selection arrow no longer overlaps the text on the shops' Buy/Sell/Exit screen.
* A bug which prevented inclusion of a final 's' when naming a character or Gear has been fixed.
* The confirmation arrow in battle dialogues is no longer stretched and now matches that of non-battle dialogues.

# Dialogue/portraits
* Various character portraits have been added to their dialogues in scenes where they were missing.
* Several dialogues are now allowed to finish and be cleared from the screen before transitions into other scenes.
* Dialogue windows from the Raider Boys in Breidablik no longer overlap.
* Rue Cohen and her grunts now have regular dialogue windows at the end of Fei's battling sign-up scene.
* The overlap of dialogue windows when Rico jumps the three guards in Noatun A Block has been minimised. A bug that made Rico vanish for ten frames in this scene has also been fixed.
* An optional line of dialogue from Elly in the Church infirmary has been made easier to trigger.
* A fix has been applied to prevent triggering two of Billy's dialogues at once in his room at the orphanage.
* Text boxes in the Church HQ data-bank sequence no longer overlap.
* A fix has been applied to prevent triggering multiple dialogues at once from the nuns in Margie's room in Fatima Castle.
* Fei's sad portrait is used instead of his regular one in the disc 2 scene where he is despondent and talks to Wiseman.
* Some dialogues during sequences in Fei's mind have been repositioned to make it clearer who's speaking.
* The timing of Grahf's dialogue when he appears in Bethlehem has been adjusted to give it the focus for longer.

# Event scripting
* When Fei hears Elly being attacked by the Rankar, a fade-in has been used to mask his sprite loading.
* The Av soldier Fei steals a motorcycle from no longer disappears before the scene has fully faded out.
* The orientation of the party when entering the Nisan cathedral main hall from the upper doors has been corrected.
* A graphical glitch during the first scene in Fei's mind has been fixed.
* A minor camera glitch has been fixed where the dormitory is loading after the Baptismal Ceremony.
* When meeting up with Rico again after the sewer section, Citan no longer despawns before the scene has fully faded out.
* In Geburah's discussion scene after the Hecht mission briefing, camera angles are now changed automatically. 
* In the Yggdrasil engine room scene, control is not returned to the player until after Citan's dialogue finishes.
* The party now automatically follow Billy through the first door in Church HQ when he shows them around.
* The orientation of the party when entering the orphanage from the world map has been corrected.
* HP/EP is automatically restored before the Verus ship mission, meaning Billy now joins the party with full health.
* Scenes that take place on the Babel mirror platform now have improved visual and audio continuity.
* Various minor camera and sprite glitches during the Jasper cannon mission have been fixed.
* The glitch that allows post-Shakhan access to the earlier Nisan shop menu by loading a save there has been fixed (you can use the rebalanced-gameplay patch to get the rare accessories instead).
* An additional event with the broken fan in the Fatima Castle mess hall has been reinstated.
* The party's sprites have been repositioned for better visibility during the final scene in Solaris, and will now load correctly during Id's subsequent appearance.
* Several minor changes have been made to the Merkabah section to improve camera transitions, character sprites/animations, and continuity.
* A camera glitch at the start of the scene showing Fei alone in the carbonite prison has been fixed.
* Camera glitches during the fade-in of two Roni/Lacan/Karellen campfire scenes have been fixed.
* In the portrait room scene, Rene now calls to the others _before_ they turn to the door.
* In the scene where Lacan drops his paintbrush his sprite no longer glitches out.
* Fei and Bart advance sprites in better sync with their dialogue during the Merkabah-mission briefing on the Excalibur.
* The Yggrasil vs Merkabah FMV sequences now have seamless white fades between them.
* A bug where Midori's Ring could be picked up multiple times has been fixed.

# Graphics
* The signpost outside Citan's house now reflects his localised name.

# Audio
* A bug which cancelled the crowd noise in Breidablik market after entering the menu has been fixed.
* The music when Fei rests after the Baptismal Ceremony no longer cuts off.
* A bug which muted one of the music channels when entering Shevat palace has been fixed.
* _Lost... Screeching Shards_ now plays correctly on Shevat's Deep-Sea Bros jukebox.
* Background music now plays seamlessly between rooms when exploring Nisan during the Fort Jasper event.
* Background music now restarts after staying at the inn in Nisan.
* A bug which prevented Emeralda's theme from playing during her first scene on the Yggdrasil has been fixed.
* The faster version of Elly's theme now persists when loading a save in the Nisan shop before Solaris.
* Our Wounded Bodies Shall Advance Towards the Light plays when Regulus arrives at Golgotha as in the Japanese version, instead of Foreboding.
* When encountering Amphisbaena in Merkabah, the sound effect when it beats its fists now stays in sync (precision depends on the emulator).