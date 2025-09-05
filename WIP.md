Remaining Work for 1.46

ToDo

Post 1.46
- [ ] Update credit (post 1.46)
- [ ] Update the wiki (post 1.46)
- [ ] Generate MP 2da files - need to add 3 to the tool
- [ ] Generate MP tlk file
- [ ] Generate non-English tlk files
- [ ] Only one of gui_ccs_player_levelup.nss and gui_ccs_player_levelup_SP.nss should be included from Script Master. SP for the single player version. Add HB
- [ ] Generate PW Docs
- [ ] Update cmi_options wiki page with current values, row 46-47, review suggested defaults as well
- [ ] Use Neverworker and update the AI categories of spells/feats

1.46.09
- [ ] Fix double stacking in reserve meta function - https://github.com/Kaedrin/nwn2cc/discussions/2#discussioncomment-14299862
- [ ] Sacred Purification cooldown removed
- [ ] Update Sacred Fist desc
- [ ] Jagged Tooth mentions all creature weapons, not just slash/pierce?
- [ ] Insignia of Healing needs tlk update for change to Conjuration
- [x] Stalwart Protector no longer requires Dwarf (missing 2da file)
- [ ] Divine Might adjusted for > 0 Factotum levels and > 2 Blackguard levels (were higher values)
- [ ] Divine Shield adjusted for > 0 Factotum levels and > 2 Blackguard levels (were higher values)
- [ ] Dispels (AE) half the CL for Pal/Rng at the top of the while not the iterator
- [x] Monk gains Taunt as a class skill (TLK updated)
- [x] Whirling Dervish gains Parry as a class skill 
- [x] Wilderness Stalker gains Parry as a class skill
- [ ] Templar gains Taunt as a class skill (TLK updated)
- [ ] Arbalest gains Taunt as a class skill (TLK updated)
- [ ] Review if Marksman needs Taunt as a class skill (TLK updated)
- [ ] Review if Arbalest needs Taunt as a class skill (TLK updated)
- [ ] Ranger description updated to mention new combat styles
- [ ] Correct the zero row error in Palemaster and Full spell progression (does not affect game, just 2da parsers)
- [ ] Check reserve feats for epic spell support
- [ ] Add new spelltarget.2da entry for Stormbolt (30' Bolt, only current entry for bolt is 100'). Update Neverworker to use my spelltarget 
- [ ] Wilderness Stalker gains Skill Focus (Tumble) at 1 and Skill Focus (Move Silently) at 5 due to missing Highland Stalker abilities (CAdv pg 54)
- [ ] Update Great Club with correct stats/text
- [ ] Change Epic Reserve Mastery from DC to damage per suggestion 
- [ ] Deadly Defense, Elaborate Parry, and Defensive Parry will now work for companions 
- [ ] Eldritch Chain description updated to mention old change where it now scales to caster level 30 (6 targets)
- [ ] Eldritch Cone description updated to mention old change where it now correctly has a 60' affected area (up from 30')
- [ ] Test WM allowing Weapon Focus (Unarmed)
- [ ] Review Divine Champion bonus feats vs Hospitaler/AK/WoD
- [ ] Elemental Swarm description update?
- [ ] Test gloves with material types
- [ ] Bladesong removed on rest?
- [ ] Artist stacking bug with extra music?
- [ ] Add manual songs 21-30 for fixing epic song counts?
- [ ] New cmi_option for UsePatchCode in rest
- [ ] cmi_option for Planetouched defaults to off
- [ ] Clip unfinished baseitem 1.47 weapons for 1.46 release
- [ ] Move Rest repair code to legacy 1.46 cmi_option
- [ ] [[Force Mage]] - With changes
- [ ] New cmi_option for flat scaling has been added but it needs to be changed to deal 1/5 the damage calculated (since it calculated the total and didn't account for the 5 missiles, 60 x 5 is not a good idea LOL).
- [ ] New cmi_options have been added to control the damage of Force Missiles (one for number of dize, one for dice size, one for mod, allowing the value to be controlled where 3d4+3 is the current setting)
- [ ] Force Mage will no longer auto-maximize the Magic Missile spell at level 5 or auto-empower the Orb of Force spell.
- [ ] Level 5 Force Mage will no longer maximize Force Missiles. This will keep the range of damage at 15d4+15 for 30-75 allowing for solid but not amazing damage. This will prevent level 8 chars from doing 75 unresisted damage.
- [ ] Adjust Force Mage description
- [ ] Enable Force Mage
- [ ] A new cmi_option has been added to control the cap on Fist of the Heavens (to enforce the +6 damage cap or a different value) (Default value changed to +2)
- [ ] A new cmi_option has been added to control the cap on Lightning Strikes Twice (to enforce the +4 AB cap or a different value) (Default value changed to +2)
- [ ] https://docs.google.com/document/d/1i9mdzxyxN-nRAKtsOHE5i8mRseotVnJ6uDg0S-UnesY/edit?usp=drivesdk
- [ ] Update Silver Sword with new base classes
* New Weapon in 1.46 or 1.47?
- [ ] Punching Dagger (Simple, Dagger, Piercing Damage, d4, 20, x3, One-Handed)
- [ ] Ripper Spear (Exotic, Spear, Piercing Damage, 2d6, 19-20, x2, Two-Handed)
- [ ] Totem Spear (Exotic, Spear, Piercing or Slashing Damage, d10, 20, x3, Two-Handed)
- [ ] Naginata (Exotic, Spear, Slashing Damage, d4, 19-20, x4, Two-Handed) (Formerly Sharrash, Talenta)
- [ ] Voulge (Martial, Halberd, Slashing Damage, d10, 20, x3, Two-Handed)
- [ ] Poleaxe, Heavy (Exotic, Halberd, Piercing or Slashing, 2d6, 20, x3, Two-Handed)
- [ ] Heavy Mace (Simple, Light Mace, Bludgeoning Damage, d8, 20, x2, One-Handed)
- [ ] Goliath Greathammer (Exotic, Warmace, Bludgeoning Damage, d12, 20, x4, Two-Handed)
- [ ] Tongi (Exotic, Battle Axe, Piercing Damage, d6, 19-20, x3, One-Handed)
- [ ] Estoc (Exotic, Bastard-Sword, Piercing Damage, 2d4, 18-20, x2, One-Handed)
- [ ] Broken-Back Seax (Exotic, Bastard-Sword, Slashing or Piercing Damage, d10, 19-20, x2, One-Handed)
- [ ] Falcata (Exotic, Bastard-Sword, Slashing Damage, d8, 19-20, x3, One-Handed)
- [ ] Great Falchion (Exotic, Falchion, Slashing Damage, d12, 18-20, x2, Two-Handed)
- [ ] Mercurial Greatsword (Exotic, Greatsword, Slashing Damage, 2d6, 20, x4, Two-Handed)
- [ ] Fullblade (Exotic, Fullblade, Slashing Damage, 2d8, 19-20, x2, Two-Handed) Requires Fullblade feat to wield (which requires Exotic)
- [ ] Great Spear (Exotic, Spear, Slashing or Piercing, 2d6, 20, x3, Two-Handed) from Complete Warrior

1.46.10
- [ ] Check Khelgar crash
- [ ] Check companion multiclass mod integration 


<!--
comment
-->