This page covers differences made to the battle executable (0038) between the original game and the Perfect Works build's item/party patch. It will act both as a reference for players to know what was changed, and for developers to know where they are located.

|Offset|Original instruction|PW instruction|Information|Version modified|
|------|--------------------|--------------|-----------|----------------|
|0x00001C80|9422CD6C (LHU $v0 0xCD6C $at)|9422CE0E (LHU $v0 0xCE0E $at)|Booster now works as intended|0.7.0|
|0x00011A48|0C026A91 (JAL 0x0026A91)|0C026CEB (JAL 0x0026CEB)|Billy Ether ammo bug fix (needs confirmation) (was JAL 0x0026CE9)|0.4.5|
|0x00024A30|1040000A (BEQ $v0 $zero 0x000A)|00000000 (nop)|Booster now works as intended (was ADDU $v0 $v0 $v1)|0.7.0|
|0x00024A34|00000000 (nop)|00431021 (ADDU $v0 $v0 $v1)|Booster now works as intended (was LBU $v0 0x5FA0 $v0)|0.7.0|
|0x00024A38|3C02800C (LUI $v0 0x800C)|90425FA0 (LBU $v0 0x5FA0 $v0)|Booster now works as intended (was BEQ $s1 $s4 0x0001)|0.7.0|
|0x00024A3C|00000000 (nop)|02808820 (ADD $s1 $s4 $zero)|Status heal fix|0.5.4|
|0x00025810|00000000 (nop)|94820080 (LHU $v0 0x0080 $a0)|Fix Koga freeze (was LHU $v0 0x0080 $a1)|0.7.1|
|0x00025818|A4620080 (SH $v0 0x0080 $v1)|00001021 (ADDU $v0 $zero $zero)|Fix Confusion bug (was ANDI $v0 $v0 0x4040)|0.8.0|
|0x0002586C|00000000 (nop)|00431823 (SUBU $v1 $v0 $v1)|Fix Wither underflow (was SUBU $v1 $v1 $v0)|0.7.1|
|0x000258AC|00000000 (nop)|A7A00012 (SH $zero 0x0012 $sp)|Gear damage calculation fix with X attacks (needs confirmation) (was SH $zero 0x0010 $sp)|0.4.5|
|0x00025920|00000000 (nop)|10800008 (BEQ $a0 $zero 0x0008)|Gear damage calculation fix with X attacks (needs confirmation) (was BEQ $a0 $zero 0x000B)|0.4.5|
|0x00025B38|3C025555 (LUI $v0 0x5555)|3C020000 (LUI $v0 0x0000)|Overhaul Elly's Ether mechanics|0.5.0|
|0x00025B3C|34425556 (ORI $v0 $v0 0x5556)|34420002 (ORI $v0 $v0 0x0002)|Overhaul Elly's Ether mechanics|0.5.0|
|0x00025B48|00001010 (MFHI $v0)|00001012 (MFLO $v0)|Overhaul Elly's Ether mechanics|0.5.0|
|0x000278B0|30A2FFFF (ANDI $v0 $a1 0xFFFF)|08026CF0 (J 0x0026CF0)|Gear damage calculation fix with X attacks (needs confirmation) (was J 0x0026CEE)|0.4.5|
|0x000281A8|02221025 (OR $v0 $s1 $v0)|00000000 (nop)|Fix ground Weaken bug|0.7.2|
|0x00028F98|3402000A (ORI $v0 $zero 0x000A)|34020014 (ORI $v0 $zero 0x0014)|Weltall's attack is no longer halved|0.5.2|
|0x0002B3C4|94820124 (LHU $v0 0x0124 $a0)|94820126 (LHU $v0 0x0126 $a0)|Booster will still reduce fuel in a gear (was J 0x0026E77)|0.5.0|
|0x0002B888|94820124 (LHU SH $a3 0xEDB4 $at)|00000000 (nop)|Pierce Deathblows properly zeroes defense instead of attack (needs confirmation) (instructions are pushed forward starting from ADDU $at $at $v0)|0.4.5|
|0x0002BAC0|3410000A (ORI $s0 $zero 0x000A)|34100019 (ORI $s0 $zero 0x0019)|Increase Chu-Chu's crit rate to 25%|0.5.1|
|0x0002BB14|3410003C (ORI $s0 $zero 0x003C)|34100064 (ORI $s0 $zero 0x0064)|Bart Jr Doll sets Chu-Chu's crit rate to 100%|0.5.1|
|0x0002BEEC - 0X0002BF3F|34020100 - 10A20007 (ORI $v0 $zero 0x0100 - BEQ $a1 $v0 0x0007)|00000000 (nop)|Booster will still reduce fuel in a gear (was LUI $a3 0x800C - J 0x0026BAF)|0.5.0|
|0x0002CB20|3C03AAAA (LUI $v1 0xAAAA)|3C030000 (LUI $v1 0x0000)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB28|3463AAAB (ORI $v1 $v1 0xAAAB)|34630002 (ORI $v1 $v1 0x0002)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB40|00001010 (MFHI $v0)|00001012 (MFLO $v0)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB44|00021042 (SRL $v0 $v0 0x01)|00000000 (nop)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002D7FC|3C025555 (LUI $v0 0x5555)|3C020000 (LUI $v0 0x0000)|Overhaul Elly's Ether mechanics|0.5.0|
|0x0002D800|34425556 (ORI $v0 $v0 0x5556)|34420002 (ORI $v0 $v0 0x0002)|Overhaul Elly's Ether mechanics|0.5.0|
|0x0002D80C|00001010 (MFHI $v0)|00001012 (MFLO $v0)|Overhaul Elly's Ether mechanics|0.5.0|
|0x000539B0|80095BAC (LB $t1 0x5BAC $zero)|80095AE4 (LB $t1 0x5AE4 $zero)|Status heal fix (was LB $t1 0x59B0 $zero)|0.5.4|