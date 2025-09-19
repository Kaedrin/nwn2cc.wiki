Remaining Work for 1.46

ToDo

Post 1.46
- [ ] Update credits (post 1.46)
- [ ] Update the wiki (post 1.46)
- [ ] Generate MP 2da files - need to add 3 to the tool
- [ ] Generate MP tlk file
- [ ] Generate non-English tlk files
- [ ] Only one of gui_ccs_player_levelup.nss and gui_ccs_player_levelup_SP.nss should be included from Script Master. SP for the single player version.
- [ ] Only one of ccs_pc_loaded_mp.nss and ccs_pc_loaded_sp.nss should be included from Script Master. SP for the single player version.
- [ ] Only one of cmi_mod_hb_sp.nss and cmi_mod_hb_mp.nss should be included from Script Master. SP for the single player version.
- [ ] Generate PW Docs
- [ ] Update cmi_options wiki page with current values, row 46-47, review suggested defaults as well
- [ ] Use Neverworker and update the AI categories of spells/feats
- [ ] **Create/Use robocopy scripts to automate some of the build process**

1.47.0
- [ ] **Create robocopy scripts to automate some of the build process**
- [ ] WM, AK, WoD, DivChamp, Hosp support for new weapon feats
- [ ] Review Divine Champion bonus feats vs Hospitaler/AK/WoD
- [ ] Check reserve feats for epic spell support
- [ ] Improved Reserve Feats changed to ignore 33% of a targets resists instead of 100%
- [ ] Add new damage function that can do a 1-100% immunity ignore instead of just 100%
- [ ] Tweak animations of some of the new weapons (such as Estoc stabbing 100% instead of slashing)
- [ ] Fold next two dispel fixes into a new customcasterlevel function (hex, assassin, bg, darkchamp, pal, ranger) - Bones for a core CL function for all scripts, allow CL bumps in new classes, etc
- [ ] Dispels (AE) half the CL for Pal/Rng at the top of the while not the iterator
- [ ] Dispel AoE creator needs to check for Pal/Rng
- [ ] New cmi_option for UsePatchCode in rest
- [ ] Move Rest repair code to legacy 1.46 cmi_option
- [ ] A new cmi_option has been added to control the cap on Fist of the Heavens (to enforce the +6 damage cap or a different value) (Default value changed to +2)
- [ ] A new cmi_option has been added to control the cap on Lightning Strikes Twice (to enforce the +4 AB cap or a different value) (Default value changed to +2)
- [ ] Update HandleReserveMeta to pass in PC object
- [ ] Update Rune reserve feats to use HandleReserveMeta
- [ ] Shuriken added the Weapon Mastery (Ranged) (tlk, feats done, need script support)
- [ ] [[Dark Champion]]
- [x] Flesh out class 2da files
- [ ] Fill in feat #s for cls_feat
- [ ] Implement class entry
- [ ] Implement new feats
- [ ] Implement new spells
- [ ] Update Dark Blessing/Aura of Despair scripts

1.47.1
- [ ] [[Feral Shifter]]
- [ ] Blackguard spell rework
- [ ] Blackguard 1 -  Bull's Strength, xMagic Weapon, xDoom, Cure Light Wounds, Blessed Aim*, Demonflesh*, Divine Sacrifice*
- [ ] Blackguard 2 - Inflict Serious Wounds, Cure Moderate Wounds, Veil of Shadow, Eagle's Splendor, xDeath Knell, Longstrider*
- [ ] Blackguard 3 - xContagion, Cure Serious Wounds, Protection from Energy, xSummon Creature III, Deific Bastion*, Investiture of the Steel Devil*, Weapon of the Deity*
- [ ] Blackguard 4 - Inflict Critical Wounds, Cure Critical Wounds, Poison, Freedom of Movement, Manifest Death*

1.47.2
- [ ]Scroll and Wand Expansion Project including Hexblade, Assassin, and Blackguard
- [ ] Allow BG/Hex/Assassin to work for Wands/Potions/Scrolls
- [ ] Light Pick (Martial, Light Mace, Piercing Damage, d4, 20, x4, One-Handed)
- [ ] Heavy Pick (Martial, Light Mace, Piercing Damage, d6, 20, x4, One-Handed)
- [ ] Pickaxe (Martial, Warmace, Piercing Damage, d8, 20, x4, Two-Handed)
- [ ] Integrate Pick models, add to credits
- [ ] Custom feats for all new weapons (write code to generate them)
- [ ] Fullblade (Exotic, Fullblade, Slashing Damage, 2d8, 19-20, x2, Two-Handed) Requires Fullblade feat to wield (which requires Exotic)
- [ ] GMW/MW can now affect ranged weapons/ammo stacks
- [ ] Thrown Weapon Review/Feats
- [ ] Test Creature finesse weapons
- [ ] Test Amulets with other AC types
- [ ] cmi_option for craft cost
- [ ] Test Combat Shield Test
- [ ] Test Weapon with Shield AC and Shield appearance
- [ ] Test Shuriken getting Str to damage
- [ ] Test WM allowing Weapon Focus (Unarmed)
- [ ] Test gloves with material types
- [ ] Test gloves with damage values
- [ ] Review mighty on thrown, turn off property
- [ ] [[Hulking Hurler]]
- [ ] [[Warsling Sniper | https://www.realmshelps.net/charbuild/classes/prestige/realms/warsling.shtml]] - Possibly all races
- [ ] Brutal Throw
- [ ] Power Throw
- [ ] Improved Power Throw
- [ ] Powerful Grip 
- [ ] Custom feats for new weapons in 1.46 and 1.47
- [ ] [[New Feat: Dead Eye (Xbow only)|https://dnd.arkalseif.info/feats/dragon-compendium--109/dead-eye--3345/index.html]]
- [ ] New Combat Style - [Throwing](https://www.d20pfsrd.com/classes/core-classes/ranger/ranger-combat-styles)

1.47.3
- [ ] Keep compat for Faerun races when possible
- [ ] New Races
- [ ] New Spell - Frost Burst
- [ ] New Spell - Mass Raise Dead

1.47.4
- [ ] [[Clockwork Adept]]
- [ ] Spirit Shaman tweaks (Review https://www.d20pfsrd.com/classes/3rd-party-classes/kobold-press-open-design/shaman/)
- [ ] Review Diss Chord bardic prc support
- [ ] Artist stacking bug with extra music?
- [ ] Add manual songs 21-30 for fixing epic song counts?
- [ ] Bardsongs over 20 fix for bard prcs

1.47.5+ 
- [ ] New Classes from [[1.47]]

1.47.x
- [ ] Check Khelgar crash (checked, can't see a way to fix, not sure why crashing, will keep looking)
- [ ] Check companion multiclass mod integration once working on EE
- [ ] Review - Change Epic Reserve Mastery from DC to damage per suggestion (+1 dice per 3 epic levels?)
- [ ] Clip unfinished baseitem 1.47 weapons for 1.46 release
- [ ] https://docs.google.com/document/d/1i9mdzxyxN-nRAKtsOHE5i8mRseotVnJ6uDg0S-UnesY/edit?usp=drivesdk



<!--
comment
-->