This page covers differences made to the battle executable (0038) between the original game and the Perfect Works build's item/party patch. It will act both as a reference for players to know what was changed, and for developers to know where they are located.

|Offset|Original instruction|PW instruction|Information|Version modified|
|------|--------------------|--------------|-----------|----------------|
|0x00011A48|0C026A91 (JAL 0x0026A91)|0C026CEB (JAL 0x0026CEB)|Billy Ether ammo bug fix (was JAL 0x0026CE9)|0.4.5|
|0x000258AC|00000000 (nop)|A7A00012 (SH $zero 0x0012 $sp)|Gear damage calculation fix with X attacks (was SH $zero 0x0010 $sp)|0.4.5|
|0x00025920|00000000 (nop)|10800008 (BEQ $a0 $zero 0x0008)|Gear damage calculation fix with X attacks (was BEQ $a0 $zero 0x000B)|0.4.5|
|0x00025B38|3C025555 (LUI $v0 0x5555)|3C020000 (LUI $v0 0x0000)|Overhaul Elly's Ether mechanics|0.5.0|
|0x00025B3C|34425556 (ORI $v0 $v0 0x5556)|34420002 (ORI $v0 $v0 0x0002)|Overhaul Elly's Ether mechanics|0.5.0|
|0x00025B48|00001010 (MFHI $v0)|00001012 (MFLO $v0)|Overhaul Elly's Ether mechanics|0.5.0|
|0x00028F98|3402000A (ORI $v0 $zero 0x000A)|34020014 (ORI $v0 $zero 0x0014)|Weltall's attack is no longer halved|0.5.2|
|0x0002BAC0|3410000A (ORI $s0 $zero 0x000A)|34100019 (ORI $s0 $zero 0x0019)|Increase Chu-Chu's crit rate to 25%|0.5.1|
|0x0002BB14|3410003C (ORI $s0 $zero 0x003C)|34100064 (ORI $s0 $zero 0x0064)|Bart Jr Doll sets Chu-Chu's crit rate to 100%|0.5.1|
|0x0002CB20|3C03AAAA (LUI $v1 0xAAAA)|3C030000 (LUI $v1 0x0000)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB28|3463AAAB (ORI $v1 $v1 0xAAAB)|34630002 (ORI $v1 $v1 0x0002)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB40|00001010 (MFHI $v0)|00001012 (MFLO $v0)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB44|00021042 (SRL $v0 $v0 0x01)|00000000 (nop)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002D7FC|3C025555 (LUI $v0 0x5555)|3C020000 (LUI $v0 0x0000)|Overhaul Elly's Ether mechanics|0.5.0|
|0x0002D800|34425556 (ORI $v0 $v0 0x5556)|34420002 (ORI $v0 $v0 0x0002)|Overhaul Elly's Ether mechanics|0.5.0|
|0x0002D80C|00001010 (MFHI $v0)|00001012 (MFLO $v0)|Overhaul Elly's Ether mechanics|0.5.0|