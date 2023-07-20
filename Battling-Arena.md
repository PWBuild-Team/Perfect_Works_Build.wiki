# Introduction
I have been fond of competitive games since infancy, but would dare not call myself a pro at such. My expertise lies in being able to break games down as an analyst to help others learn and improve. I have been rebalancing niche fighters for the past decade, finding uncharted territory fun to explore. If I knew about Xenogears back then, I would have been in heaven with this minigame despite being a kusoge.

With Xenogears being an RPG, the plan is to keep the minigame simple. Several measures were taken in order to "balance" gameplay, but most hurt rather than helped. Those who like competitive games should be able to enjoy it without complicating things for the larger, casual audience. Most adjustments here are made with players of all skill levels in mind and remove exploits only certain characters could abuse.

Improving every Gear will certainly shake the game up. That said, 49 is too massive and diverse for everyone to be similar in power, although some of the lesser Gears will be fleshed out more. At the very least, the Gears who remain unviable become a bit harder when fought in Special Mode 2. Care has been put in to make all major Gears solid as to not alienate any fans.

-Streetwize
***
# Gameplay Changes
#### Currently implemented
- Damage redistributed for all Gears with Strings: all attacks leading to enders deal between the first two tiers of damage, and enders use the third tier. The increased damage on the first hit helps out combos, and Strings with two attacks do more damage overall. Damage was also adjusted based on the attack's speed for further balancing.
- The half-second cooldown after completing a String has been removed; tapping L1 or Circle mid-attack still lets you buffer a new string.
- Infinites removed by adjusting accumulated stun without changing actual hitstun:
  - Stun cap raised from 38 to 96; Drain remains one point every tick
  - Stun from melee hits raised from 120% damage to 220%
  - Stun from projectiles raised from 60% to 100%
- The combo counter only applies for projectiles with the limit remaining 4 hits.
- Projectiles hitting from behind does 150% damage rather than 200%, and Guarding properly halves that.
- The Heat drain for desert-immune Gears lowered from 8 to 4, giving the normal penalty on sand rather than none at all.
- Popup attacks cause a vertical knockdown if they surpass the stun limit, preventing another form of infinites.
- The game remembers the position of Bonus Battling after each battle for faster rematches.
- The AI "rests" for 1.3 seconds rather than 3.
- It is now possible to jump or attack while guarding, but not in blockstun.
- Most attacks end sooner to help reduce clunkiness and make strings flow faster. Blockstun cap reduced from 20 to 15 to compensate.
- Each Gear gets their own "combo stun" cap to force knockdowns on all strings. All but the secret Gear were given the most leeway possible, while ranged Gears have low limits.
- Popup attacks cause a vertical knockdown if they surpass said cap.
- "Combo stun" drain doubled when not in stun to restore the original's pacing.
- Damage while downed altered: melee 80%, range 75%.
- While downed, projectiles do not add to hit counter and ignore the back-check for extra damage.
- Blocked projectiles from behind do 50% base damage rather than halve the boosted damage.
- Heat cooldown while running buffed, with Dash cost increased to offset.
- Terrain modifies cooldown by 1 in all instances rather than 2 only while running.


#### Future Planned Changes
- Tone down downed hits: Halve damage taken, prevent double damage from back hits, and stop any stun accumulation.
- Figure out how to prevent blockstun infinites.
***
# Gear Changes

#### Terminology
- d: Damage
- h: Active duration/Projectile start
- e: End point (cancel)
- #: Any attack leading to this
- (New): A combo not present in the original

#### Weltall
- A: d 10 > 16
- B: d 10 > 16
- AA: d 20 > 15, e 18 > 17
- AB: d 20 > 16
- BA: d 20 > 16
- BB: d 20 > 16,
- AAA: Hit trail improved
- AAB: d 25 > 30
- ABA: Second hit made a bit more consistent
- ABB/BBB: d 25 > 22
- BAA: d 25 > 26
- BBA: d 25 > 24

I want to say he's an average Gear with a slight emphasis on strength. As the Gear you use for the Kislev arc, making sure he's good was imperative. A few quirks were fixed to make his attacks far more reliable with less inconsistencies.

#### Vierge
- A: d 10 > 15, e 20 > 17
- B: d 10 > 15, e 17 > 15, Hit trail improved
- AA/BB: d 20 > 14, e 25 > 21, Hit trail improved
- AB: d 20 > 15, e 25 > 22
- BA: d 20 > 15, h 10-13 > 10-14, e 31 > 27
- AAA/ABB: d 25 > 24
- ABA: d 25 > 26, Hit trail improved
- BAA: d 25 > 22	
- BAB: d 25 > 19
- BBA: d 25 > 28
- BBB: d 25 > 24, h 10-13 > 10-14, e 31 > 27
- Ether: d 20 > 24, h 15 > 13

She originally felt a bit clunky even though her attacks chained. Her new speed is a welcome change with her enders taking a small hit in return. She also had her Ether buffed to better represent Elly's prowess. All of this resulted in a nice foil to Weltall.

#### Heimdall (Heimdal)
- A/B: d 10 > 12
- AA/AB/BA/BB: d 20 > 10
- AAA/AAB/ABB/BBB: d 25 > 22
- ABA/Ether: d 20 > 18
- BAA/BAB/BBA: d 25 > 20

This Gear attacks incredibly fast, so I decided to lower his damage in order to create more emphasis on combos utilizing the Blank mechanic, as well as weaken his ranged game. If you want an aggressive fighter, this is a great choice.

#### Brigandier
- A: d 10 > 15, e 25 > 21
- B: d 10 > 18, e 25 > 23, no pushback
- AA: d 20 > 15
- AB: d 20 > 15, e 25 > 24
- BA: d 20 > 15, e 38 > 35
- BB: d 20 > 15, e 31 > 27
- AAA: d 25 > 30
- AAB: h 11-15 > 11-19, 15-29 > 20-28
- ABA: d 25 > 22
- BAA/BAB: d 25 > 28

I don't dislike Bart, but I do not find his Gears interesting to use. They're mid-range fighters, yet inconsistent, clunky, and gimmicky. This Gear's BA enders don't combo at all. They seem to be a mixup that might be interesting if it weren't for the fact that you fight on a 3D plane. I've fixed both Gears up to the best of my ability.

#### Renmazuo
- A: d 6 > 8
- B: d 10 > 14
- BA: d 20 > 14
- BB: d 20 > 14, h 7-8 > 6-8
- AAB: d 10 > 11
- ABB: d 8 > 9
- BAA: d 25 > 22
- BAB/BBB: d 25 > 20
- BBA: d 25 > 24
- Ether: d 20 > 16

Being a ranged fighter doesn't exactly mean much when non-homing projectiles are easy to dodge. At the very least, it does mean you can keep people away while they need to stay on the move, which lets you cool off faster than your opponent. This Gear had lower damage than his Omnigear counterpart, but I decided to improve his ranged damage since it was slower.

#### Stier
- A: d 15 > 20, e 19 > 18
- B: d 15 > 20
- AA/AB/BB: d 25 > 20
- BA: d 25 > 18
- AAB/BAA: d 30 > 35
- ABA: d 30 > 28
- BAB: d 30 > 32
- BBB: Hit trail improved
- Ether: e 30 > 28

This Gear needed to remain good to some extent as your final opponent. His power and speed are still intact, and he now recovers just a bit faster from Ether Bullets, which remains his weakness.

#### Bladegash
- A: d 10 > 15, Hit trail improved
- B: d 10 > 15
- AA: d 20 > 15, h 1-6 > 3-7
- AB: h 7-13 > 6-12
- BA: d 20 > 15
- BB: d 20 > 15
- AAA: h 4-12 > 4-13
- AAB: d 25 > 24
- ABB: d 25 > 20, h 7-13 > 6-12
- BAA/BAB: Hit trail improved
- BBB: d 25 > 22

A Gear that seems really strong, although her sword could easily miss the opponent. There have been some attempts to fix that and it's better than it originally was, despite not being 100% consistent. I haven't figured how to make her stand out yet as far as damage is concerned.

#### Siebzehn (Seibzehn)
- A: d 20 > 22, e 32 > 29
- B: d 42 > 44
- AA: e 36 > 32
- AB: d 24 > 20, e 29 > 27
- AAA: d 28 > 48
- AAB: d 28 > 24
- ABA: d 28 > 50

This Gear is among the best in combat, but pitiful in the Arena. His strings did underwhelming damage for how slow he was, and only one actually worked. His ranged attacks, while decent, weren't good enough to make up for that. His improved speed allows for a second working string, and the enders that remain too slow now do a substantial amount of damage to compensate.

#### Crescens
- A: d 10 > 15
- B: d 10 > 15, e 19 > 16
- AA/AB/BB: d 20 > 15
- BA: d 20 > 15, h 12-16 > 12-17, lower dive, pushback added
- AAB: d 25 > 20
- BAA: d 25 > 24
- BAB: d 25 > 28
- BBA: d 25 > 22

I'm not sure where exactly to go with this Gear yet. I'd love to give her aerial prowess, but sadly, jumping strikes don't exist, contrary to what the game might tell you. Her only major issue was her BA attack whiffing, which is now far less likely to happen.

#### Chu-Chu
- A: Punch, d 20 > 28, e 31 > 30
- B: Kick, d 20 > 30, e 31 > 30
- #A: Long Hop. d 30 > 18, e 31 > 30
- #B: Hip Bump, d 30 > 20, e 31 > 30
- ##A: Small Hop, d 35 > 38, e 31 > 30
- ##B: Flip Kick, d 35 > 32, e 31 > 30

Another awful character. What she had originally seemed arbitrary and created many gaps in her attacks. Streamlining her strings not only lets her combo properly, she can mix them to optimize damage or speed. Her six attacks now each correspond to a certain part of her AAA and BBB strings.

#### Weltall 2
- A/B: d 10 > 16
- AA: d 20 > 15, e 18 > 17
- AB/BA/BB: d 20 > 16
- AAA: Hit trail improved
- AAB: d 25 > 30
- ABA: Second hit has Hit trail improved
- ABB/BBB: d 25 > 22
- BAA: d 25 > 26
- BBA: d 25 > 24

There are subtle differences in speed between the two Weltalls, but the larger size is a double-edged sword as far as reach and consistency are concerned. It's a shame there aren't any other differences to help make them more unique, as I'd like to switch up the strings and give this Gear attacks Fei learned past this point.

#### Xenogears
- A: d 10 > 15, e 28 > 27
- B: h 13 > 14
- AA: d 20 > 15, e 28 > 27
- AB: d 20 > 15
- BA: d 7 > 5, h 4 > 5
- AAA: d 15 > 16
- BBA: d 10 > 8
- BBB: d 15 > 12

The titular Gear was part of the reason why back-hits were nerfed. Being able to shoot homing projectiles without using heat is strong, which this Gear had in spades. His melee strings remain inconsistent unlike other Gears to give him some sort of weakness and balance his zoning potential. While still powerful, he should be easier to approach.

#### El-Regulus (El-Regrs)
- A/B: d 10 > 14
- AA/AB/BB: d 20 > 14
- BA: d 20 > 16, h 5-21 > 7-22, e 29 > 27
- AAA/AAB/ABB/BAA/BAB/BBA/BBB: d 25 > 22
- ABA: d 25 > 10, each hit lasts longer
- Ether: d 20 > 24

As a semi-hidden Gear, it's disappointing that she is a mixed bag. Her attacks are inconsistent despite being fast: A doesn't properly cover in front of her, and some strings flow poorly. This has been fixed mostly, although her lowered damage does allow for more combos.

#### El-Fenrir
- A: d 10 > 16, h 8-12 > 8-13, e 24 > 23, no longer hits twice
- B: d 10 > 14, h 10-15 > 10-16, e 21 > 20
- AA: d 20 > 16, 
- AB: d 20 > 12, h 4-8 > 4-9
- BA: d 20 > 18
- BB: d 20 > 16, e 17 > 16
- AAB: d 25 > 30
- ABB: d 28 > 30
- BAA: d 25 > 28
- BAB: d 18 > 14, h 17-27 > 17-28
- BBB: d 25 > 18, h 2-8 > 2-6, e 20 > 19
- Ether: d 20 > 18

This Gear retains some aspects of Heimdall, but he hits harder when using his blade. Part of the reason why is because he doesn't have the same agility. His strings are sensitive to slopes that his thin weapon makes hard to address, but it seems like a fair weakness.

#### El-Andvari
- A: d 10 > 15, e 28 > 27
- B: d 10 > 15, e 17 > 16
- AA: d 20 > 15, e 28 > 27
- AB: d 20 > 15, e 25 > 23
- BA: d 20 > 15, e 24 > 21
- BB: d 20 > 15
- AAB/ABA: Hops up instead of forward
- BAB: h 17-27 > 17-28
- Ether: d 12 > 15

Like Brigandier, I don't quite know what to do with this Gear. I do believe this one is better than the predecessor, however, although BAA needs some adjustment to properly hit in front. I also fixed him up to the best of my ability.

#### El-Renmazuo
- A: d 8 > 6
- B: d 10 > 15
- BA/BB: d 22 > 14
- AAA: d 10 > 8
- AAB: d 10 > 9
- ABA/BAA: d 25 > 22
- ABB: d 10 > 7
- BAB: d 25 > 19
- BBB: d 25 > 22, h 1-6 > 2-7
- Ether: d 20 > 16

I had no idea how to balance this Gear until I took a closer look at the speed of the Renmazuos' attacks. With this Gear being the faster shot, I decide to give that damage to his weaker counterpart and keep his strikes stronger instead. Viable? I don't know, but he's certainly unique.

#### El-Stier
- A: d 15 > 20, e 19 > 18
- B: d 15 > 20
- AA: d 25 > 20, e 22 > 21
- AB: d 25 > 20
- BA: d 25 > 20, e 18 > 17
- BB: d 25 > 18
- AAB/BAB: d 30 > 35
- BAA: d 30 > 32
- BBA: d 30 > 28
- Ether: e 30 > 28

Being Rico's Gear, he received similar tweaks to the predecessor to keep him on the same level. His altered moveset does little to change his overall strengths and weaknesses.

#### Ganador
- A: d 10 > 20
- B: d 10 > 22
- #A: d 20 > 25
- AB: changed to match BB
- #B: d 20 > 30
- ABA/ABB: Removed

My favorite Gear, and the first tournament fight (not that it matters as a scripted battle). Slow attacks, but fast Ether shots. Some extra damage was all he needed for his strings to work. His 3-attack strings did the same damage as his 2-hit enders to keep him balanced, but were removed for more flexibility via Blanking. The route can be done by pressing A, L1/O, B. Curiously, he has damage for a BBB attack in his table despite not having one.

#### Titan
- A: d 10 > 15, e 51 > 48, first hit has no pushback
- B: d 10 > 18, e 25 > 19
- AA: d 20 > 15
- AB: d 20 > 15, e 25 > 19
- BA: d 20 > 28
- BB: d 20 > 25
- AAA/ABA: d 25 > 28
- Ether: d 20 > 24

This Gear received some tweaks to make most of his combos works, but he still has a few issues. He should be less of a pushover now.

#### Wind Shaver (WShaver)
- A: d 10 > 18
- B: d 10 > 25
- AA/BB: d 20 > 15
- AB: d 20 > 18
- BA: d 20 > 25
- AAA/ABB/BBA: d 25 > 18
- ABA/BAB: d 25 > 15
- Ether: d 20 > 22

Another Gear with seemingly arbitrary strings. No attempt has been made to streamline them since he only has 3 attacks, but at the very least, they are improved and now do consistent damage regardless of where they are in the string.

#### Firewheel
- A: d 10 > 15
- B: d 10 > 14, e 21 > 19
- AA: d 20 > 14, e 21 > 19
- AB/BA: d 20 > 15
- BB: d 20 > 18
- AAA: d 25 > 35
- ABB: d 6 > 8
- BAA/BBB: d 25 > 28
- BBA: d 25 > 22

He has a rather neat design, and does have a few things holding this Gear back. Being perceived as easy despite being so far in the tourney prompted a few buffs to hopefully put him on the same level as Hatamoto.

#### SilverStar
- A: d 10 > 14
- B: d 10 > 12
- AA/AB/BA/BB: d 20 > 12
- AAA/BAA/BAB/BBB: d 25 > 20
- ABA: d 25 > 18
- ABB: d 25 > 22
- BBA: d 25 > 14
- Ether: d 20 > 18, h 15 > 16

Undoubtedly deserving of the penultimate story fight with speed outclassing Stier's. His damage was lowered to compensate for his fast attacks, but remains just as dangerous with the new mechanics in place.

#### Musha
- A: d 10 > 25, e 31 > 30, has slightly more reach
- B: d 10 > 12, e 31 > 30
- BA: d 10 > 16, e 31 > 30
- BB: d 8 > 10

This Gear received buffs to be somewhat competitive in case people actually liked zoning. This makes him more challenging for the story, but his aggression stays the same.

#### Hatamoto
- A: d 10 > 16
- B: d 10 > 15, e 25 > 24
- #A: d 20 > 15
- #B: d 20 > 18
- AAB/ABA: e 25 > 24
- #BB: d 25 > 18

Thought of as solid in the original, he has been tweaked only slightly to remain such, although his signature twirls were adjusted for consistency and to prevent making #BA always the optimal combo.

#### Backfirer
- A: d 8 > 10, shoots 1 frame later
- B: Homes in on the enemy

An intentionally-weak Gear made decent on accident with one change. The cannon shot was way too slow to ever actually hit, so I made it home. I somewhat regret making this change since its core issue of being so easy to dodge was fixed too well. There's no reason to remove it, so I toned down the side turret instead.

#### Shinobi
- A: d 15 > 18
- B: d 16 > 20
- AA: d 30 > 20
- AB: d 30 > 18
- Ether: d 23 > 24

I think I nerfed his enders because they were too similar in frame data, but I haven't gotten around to the real improvements for him yet. He's going to chain faster, and will stick further out during AB. 

#### Wyrm
- A: d 10 > 12
- B: d 10 > 18
- AA: d 20 > 18
- AB/BA: d 20 > 15
- BB: d 20 > 10
- AAB: (New) d 10
- ABA/BAB: d 25 > 20
- BBA: (New) d 14

It's based on the Germanic dragons that appear like worms. I was reluctant to even select this monster at first, but grew adjusted to it when I learned it can slip through opponents between their legs. Crude humor aside, it is an interesting way to confuse your opponent. It has a full set of moves now even though some strings are still too slow to work. I'm not sure how much I can do to fix that, but I'll try.

#### Tin Robo
- A: d 10 > 15
- B: d 10 > 15, e 30 > 25
- AA/BA: d 20 > 25
- BA: d 20 > 25
- BB: d 20 > 15, e 29 > 24
- AAA: Removed
- ABB: d 25 > 20

I saw some room for improvement despite being intentionally bad to some degree. It remains quite linear, but is no longer awful with faster B strings and the removal of its useless AAA attack.

#### Rankar
- A/B: d 10 > 20
- AAA/ABA/BAA/BBB: d 25 > 28

I don't think I can make him viable, but I did give him a nice damage buff to at least let him have something in return for his stiff attacks.

#### Etone
- A/B: d 10 > 18
- AB/BA: d 20 > 28

Despite having fast projectiles, this Gear's physical attacks are too slow and unreliable for him to be viable. It's a shame, honestly. Who would have that the longer weapon would be inferior?

#### Neo Etone
- A: d 10 > 20
- B: d 10 > 12
- AB/BA: d 20 > 15

The only reason this Gear is decent is because B and BA are easy to spam. His A and AB are quite slow. Even though it may seem like the Etones could be a fun or equal matchup, it's rather one-sided.

#### Golem
- A/B: d 10 > 15
- AA/AB/BA/BB: d 20 > 15

A surprisingly solid monster with fast attacks. Even though his AAA is too slow to be of any practical use, it's a useful gimmick to teach newer players the importance of movement.

#### Fixbot
- A/B: d 10 > 15
- AA/AB/BA/BB: d 20 > 15

I have absolutely no idea what I'm going to do with this Gear. He only has three unique attacks that are spread out through four linear strings. With all of them melee, there's little room for flexibility.

#### Worker
- B: d 10 > 20

A limited Gear who needs his melee combos fixed. Once that's done, he shouldn't be awful by any means.

#### Dozer
- A: d 15 > 18

This Gear might also benefit from chaining faster, but for now it gets a slight damage buff to make sure his string will work in the future. B will also home in on the opponent to make up for its slow speed.

#### Death(scythe)
- Unchanged

Already possessing high damage, the only real improvement it needs is to attack faster, which will come next update. I may also switch around B and AB to give it a decent poking attack.

#### Merman
- A: d 10 > 14
- B: d 8 > 12
- AA/AB: d 20 > 14
- AAA/ABA: d 25 > 22
- AAB: (New) d 25
- ABB: d 12 > 10

Another hidden high-tier Gear. His projectiles were absurd, but nerfing back-hits has helped level him out without needing to nerf them. AAB is quite situational right now and was added to fill out his moveset. It will get refined later.

#### Salvager
- A: d 10 > 18
- B: d 10 > 12, e 14 > 15
- AA: d 20 > 18
- AB: e 14 > 15
- BB: d 20 > 14, e 14 > 15
- AAA: d 25 > 22
- AAB: d 0 > 25
- BBB: d 25 > 20, e 14 > 15
- Ether: d 20 > 12

The best non-Hero Gear in the game. This small fellow could spam spins and Ether Bullets incredibly fast, and was used for 100% speedruns. Nerfs were inevitable, but hey: AAB does damage now.

#### Trooper
- B: d 10 > 12
- AB: d 10 > 14
- BA: d 20 > 25
- AAB: d 10 > 16

I'm not sure if I can fix this Gear's ability to combo, but maybe I can help it shoot sooner. Either way, this Gear is a good example of why there isn't a focus to make everyone balanced.

#### Twinburner
- A: d 10 > 15
- B: d 18 > 20
- AA: d 20 > 25
- AB: d 15 > 18
- BA: d 20 > 22

It's a shame this Gear is rather limited because he probably could have a really cool moveset. At the very least, what he has isn't bad at all. The damage buff he gets along with the universal buffs should let him be somewhat competitive.

#### Sand Trooper (S-Trooper)
- AB: d 20 > 35
- AAB: d 30 > 28

Probably my favorite low-tier Gear, even though I didn't have time to tweak him. He has some room for improvement with faster chains. His Ether damage is listed as 10 despite not having one, but I'll just make his normal shot home instead.

#### Sand Tripper (S-Tripper)
- Unchanged

Another Gear I didn't touch. Suggestive name aside, this Gear doesn't have too much. AA does decent damage, but his melee attacks are generally slow. His fast Ether speed does help with approaching. I'm probably going to make his B the gun when I fix him up since B and BA are worthless.

#### Sphar (Sufal)
- A: d 15 > 22
- B: d 10 > 20
- AA: d 20 > 25
- BA: d 20 > 30

One of the late bosses who is rather undercooked. I gave him a few tweaks to be better, but I have no intention of trying to make such a limited character competitive.

#### EG-Gunner
- Unchanged

Yet another Gear I haven't touched, but do intend to fix up now that I know how to modify Gears more. I'll try to simplifying his moveset a little since it's unintuitive and a bit awkward, especially now that the string cooldown is removed.

#### EG-Armor
- A: d 15 > 18
- B: d 10 > 15
- AA: d 20 > 18
- AB: d 20 > 15
- BBB: d 18 > 15

Having a full moveset is quite a surprise considering the two other EG Gears don't have such. B will have less recovery in the next update so he can use his ranged attacks more liberally.

#### Pedestal
- A: d 12 > 17
- AA/AB/BA: d 22 > 17
- AAA/ABA/ABB/BAA/BBA: d 25 > 28

Don't think too hard about where this Gear shoots Ether bullets from. Despite receiving more damage, it still can't do all of its combos properly. Fixing them enables infinites, so that will have to wait until I can make popup attacks properly knock down.

#### Edin
- A/B: d 10 > 14
- AA/BA/BB: d 20 > 14
- AB: d 20 > 18
- AAA/AAB/BAA/BAB/BBA/BBB: d 25 > 22
- ABA: d 35 > 32
- Ether: d 20 > 22

An interesting Gear you fight in the endgame. She bears some resemblance to Regulus, so I tweaked her damage similarly. Her AB, however, moves backwards instead of forwards, giving it even less range than it would have otherwise. Hopefully I can fix that soon. I'd also like to add separate hits on her BA string to make her more unique.

#### EG-Blade
- A: d 18 > 20
- B: d 10 > 15
- AA/AB/BA: d 20 > 22
- BB: d 20 > 15
- AAB: d 25 > 20
- ABA: d 25 > 22
- Ether: d 20 > 24

This Gear seems like people would sleep on it, but it definitely has a lot of potential. The damage adjustments help greatly, but it will be able to chain faster in the next update.

#### Argento
- A/B: d 18 > 22
- AA: Now the same punch as BA
- #A: d 26 > 22, e 18 > 17
- AB/BB: d 26 > 22
- AAA: h 10-15 > 10-16, hit trail improved
- AAB: d 28 > 26
- BAA: d 24 > 28
- BAB: d 28 > 24
- Ether: d 24 > 22

With fast attacks and high damage, he was likely intended to be OP, especially as the secret Gear. The problem was that the mechanics did not allow him to fully utilize his combos. He became far more powerful with that fixed, and was given changes to be somewhat of an alternative to Rico's Gears.