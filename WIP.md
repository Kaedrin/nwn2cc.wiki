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

1.46.09
- [x] [[Barbarian]] Updated with Rage Powers pass from Pathfinder
- [x] [[Force Mage]] - With changes
- [x] Add new spelltarget.2da entry for Stormbolt (30' Bolt)
- [x] Add races back - verify
- [x] Add Swift Ambusher cap cmi_option like Daring outlaw
- [x] Add Swift Hunter cap cmi_option like Daring outlaw
- [x] Adjust Force Mage description
- [x] Arbalest gains Taunt as a class skill (TLK updated)
- [x] ClearAllActions moved to the Con fix loop and only called when the cmi_option is used - https://forum.neverwintervault.org/t/i-m-back-and-working-on-the-next-version-of-the-companion-and-monster-ai/3542/146
- [x] cmi_option documentation updated to indicate the cmi_option for 1/2 and 1/3 Duelist level as AC options that were already available
- [x] cmi_option for Planetouched defaults to off
- [x] Correct the zero row error in Palemaster and Full spell progression (does not affect game, just 2da parsers)
- [x] Daring Outlaw description updated to indicate Ninja levels count as Rogue
- [x] Deadly Defense, Elaborate Parry, and Defensive Parry will now work for companions 
- [x] Divine Might adjusted for > 0 Factotum levels and > 2 Blackguard levels (were higher values)
- [x] Divine Shield adjusted for > 0 Factotum levels and > 2 Blackguard levels (were higher values)
- [x] Duelist description updated to indicate Flourish and Elaborate Parry cleanup
- [x] Duelist Flourish description updated to mention it is 12s, not 30s
- [x] Elaborate Parry description updated to indicate cmi_option
- [x] Eldritch Chain description updated to mention old change where it now scales to caster level 30 (6 targets)
- [x] Eldritch Cone description updated to mention old change where it now correctly has a 60' affected area (up from 30')
- [x] Elemental Swarm description updated to reflect the 20 HD summons, not 24 HD
- [x] Empower Reserve Feats added
- [x] Enable Force Mage
- [x] Ensure Crossbow Ranger gets the full Crossbow Sniper benefit
- [x] Fix double stacking in reserve meta function - https://github.com/Kaedrin/nwn2cc/discussions/2#discussioncomment-14299862
- [x] Force Missile changes due to new Force Mage changes
- [x] Insignia of Healing needs tlk update for change to Conjuration
- [x] Integrate script - https://forum.neverwintervault.org/t/nwn2fixes/595/609 
- [x] Jagged Tooth description updated to simply mention it buffs all creature weapons, not just slash/pierce
- [x] Magic Missile changes due to new Force Mage changes
- [x] Marksman gains Taunt as a class skill (TLK updated)
- [x] Maximize Reserve Feats added
- [x] Monk gains Taunt as a class skill (TLK updated)
- [x] Mystic Reservist gains Empower Reserve Feats at 1st
- [x] Orb of Force changes due to new Force Mage changes
- [x] Ranger description updated to mention new combat styles
- [x] Review default cmi options vs 1.42.1 values
- [x] Sacred Purification cooldown removed
- [x] Stalwart Protector no longer requires Dwarf (missing 2da file)
- [x] Stormbolt now uses row 26 for Spelltarget (30' bolt not 100') matching script
- [x] Swift Ambusher descriptions updated to indicate they boost Scout dodge as well as sneak attack dice.
- [x] Swift Hunter descriptions updated to indicate they boost Scout dodge as well as sneak attack dice.
- [x] Templar gains Taunt as a class skill (TLK updated)
- [x] Update description to mention it breaks stealth, mention it doesn't break other inspirations
- [x] Update Great Club with correct text (BaseItemStatRef)
- [x] Update Sacred Fist desc
- [x] Update Silver Sword with new base classes
- [x] Whirling Dervish gains Parry as a class skill 
- [x] Wilderness Stalker gains Parry as a class skill
- [x] Wilderness Stalker gains Skill Focus (Tumble) at 1 and Skill Focus (Move Silently) at 5 due to missing Highland Stalker abilities (CAdv pg 54)
* New Weapons
- [x] Punching Dagger (Simple, Dagger, Piercing Damage, d4, 20, x3, One-Handed)
- [x] Ripper Spear (Exotic, Spear, Piercing Damage, 2d6, 19-20, x2, Two-Handed)
- [x] Totem Spear (Exotic, Spear, Piercing or Slashing Damage, d10, 20, x3, Two-Handed)
- [x] Naginata (Exotic, Spear, Slashing Damage, d4, 19-20, x4, Two-Handed) (Formerly Sharrash, Talenta)
- [x] Voulge (Martial, Halberd, Slashing Damage, d10, 20, x3, Two-Handed)
- [x] Poleaxe, Heavy (Exotic, Halberd, Piercing or Slashing, 2d6, 20, x3, Two-Handed)
- [x] Heavy Mace (Simple, Light Mace, Bludgeoning Damage, d8, 20, x2, One-Handed)
- [x] Goliath Greathammer (Exotic, Warmace, Bludgeoning Damage, d12, 20, x4, Two-Handed)
- [x] Tongi (Exotic, Battle Axe, Piercing Damage, d6, 19-20, x3, One-Handed)
- [x] Estoc (Exotic, Bastard-Sword, Piercing Damage, 2d4, 18-20, x2, One-Handed)
- [x] Broken-Back Seax (Exotic, Bastard-Sword, Slashing or Piercing Damage, d10, 19-20, x2, One-Handed)
- [x] Falcata (Exotic, Bastard-Sword, Slashing Damage, d8, 19-20, x3, One-Handed)
- [x] Great Falchion (Exotic, Falchion, Slashing Damage, d12, 18-20, x2, Two-Handed)
- [x] Mercurial Greatsword (Exotic, Greatsword, Slashing Damage, 2d6, 20, x4, Two-Handed)
- [x] Great Spear (Exotic, Spear, Slashing or Piercing, 2d6, 20, x3, Two-Handed) from Complete Warrior


1.46.10
- [ ] Check Khelgar crash
- [ ] Check companion multiclass mod integration 
- [ ] Review Divine Champion bonus feats vs Hospitaler/AK/WoD
- [ ] Check reserve feats for epic spell support
- [ ] New cmi_option for UsePatchCode in rest
- [ ] GMW/MW can now affect ranged weapons/ammo stacks
- [ ] keep compat for Faerun races when possible
- [ ] Review - Change Epic Reserve Mastery from DC to damage per suggestion (+1 dice per 3 epic levels?)
- [ ] Fold next two dispel fixes into a new customcasterlevel function (hex, assassin, bg, darkchamp, pal, ranger) - Bones for a core CL function for all scripts, allow CL bumps in new classes, etc
- [ ] Dispels (AE) half the CL for Pal/Rng at the top of the while not the iterator
- [ ] Dispel AoE creator needs to check for Pal/Rng
- [ ] Test Shuriken getting Str to damage
- [ ] Clip unfinished baseitem 1.47 weapons for 1.46 release
- [ ] Move Rest repair code to legacy 1.46 cmi_option
- [ ] Fullblade (Exotic, Fullblade, Slashing Damage, 2d8, 19-20, x2, Two-Handed) Requires Fullblade feat to wield (which requires Exotic)
- [ ] Creature finesse weapons
- [ ] https://docs.google.com/document/d/1i9mdzxyxN-nRAKtsOHE5i8mRseotVnJ6uDg0S-UnesY/edit?usp=drivesdk
- [ ] Review mighty on thrown, turn off property
- [ ] cmi_option for empower reserves is removed?
- [ ] [[Dark Champion]]
- [x] Flesh out class 2da files
- [ ] Fill in feat #s for cls_feat
- [ ] Implement class entry
- [ ] Implement new feats
- [ ] Implement new spells
- [ ] Update Dark Blessing/Aura of Despair scripts
- [ ] A new cmi_option has been added to control the cap on Fist of the Heavens (to enforce the +6 damage cap or a different value) (Default value changed to +2)
- [ ] A new cmi_option has been added to control the cap on Lightning Strikes Twice (to enforce the +4 AB cap or a different value) (Default value changed to +2)
- [ ] Update HandleReserveMeta to pass in PC object
- [ ] Update Rune reserve feats to use HandleReserveMeta


<!--
comment
-->