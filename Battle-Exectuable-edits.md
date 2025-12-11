This page covers differences made to the battle executable (0038) between the original game and the Perfect Works build's item/party patch. It will act both as a reference for players to know what was changed, and for developers to know where they are located.

|Offset|Original instruction|PW instruction|Information|Version modified|
|------|--------------------|--------------|-----------|----------------|
|0x00025810|00000000 (nop)|94820080 (LHU $v0 0x0080 $a0)|Fix Koga freeze (was LHU $v0 0x0080 $a1)|0.7.1|
|0x00025818|A4620080 (SH $v0 0x0080 $v1)|00001021 (ADDU $v0 $zero $zero)|Fix Confusion bug (was ANDI $v0 $v0 0x4040)|0.8.0|
|0x0002586C|00000000 (nop)|00431823 (SUBU $v1 $v0 $v1)|Fix Wither underflow (was SUBU $v1 $v1 $v0)|0.7.1|
|0x000281A8|02221025 (OR $v0 $s1 $v0)|00000000 (nop)|Fix ground Weaken bug|0.7.2|
|0x0002CB20|3C03AAAA (LUI $v1 0xAAAA)|3C030000 (LUI $v1 0x0000)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB28|3463AAAB (ORI $v1 $v1 0xAAAB)|34630002 (ORI $v1 $v1 0x0002)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB40|00001010 (MFHI $v0)|00001012 (MFLO $v0)|Increase Deathblow Hyper Mode points|0.8.2|
|0x0002CB44|00021042 (SRL $v0 $v0 0x01)|00000000 (nop)|Increase Deathblow Hyper Mode points|0.8.2|