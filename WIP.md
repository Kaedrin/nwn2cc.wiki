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
- [ ] Update cmi_options wiki page with current values, row 46-47

1.46.09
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
- [ ] Ranger description updated to mention new combat styles
- [ ] Correct the zero row error in Palemaster and Full spell progression (does not affect game, just 2da parsers)
- [ ] Check reserve feats for epic spell support
- [ ] Add new spelltarget.2da entry for Stormbolt (30' Bolt, only current entry for bolt is 100'). Update Neverworker to use my spelltarget 
- [ ] Wilderness Stalker gains Skill Focus (Tumble) at 1 and Skill Focus (Move Silently) at 5 due to missing Highland Stalker abilities (CAdv pg 54)
- [ ] Update Great Club with correct stats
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
- [ ] Fix cmi_option for Planetouched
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
- [ ] Great Spear or Warpike Dwarven (2d6 and/or Piercing/Slashing) from Complete Warrior
* New Races? Wait for EE Patch?
- [ ] https://www.reddit.com/r/Pathfinder_RPG/comments/bencsl/extended_pathfinder_race_ability_bonus/
- [ ] https://kaedrin-nwn2.blogspot.com/2017/07/new-races.html?m=1
- [ ] https://web.archive.org/web/20130316031657/http://community.wizards.com/go/thread/view/75882/19546874/Master_Player_Race_List_Version_2.0
- [ ] Review https://forums.giantitp.com/showthread.php?663058-Lesser-Planetouched-Clarification
- [ ] https://minmaxforum.com/index.php?topic=1281.0

1.46.10
- [ ] Check Khelgar crash
- [ ] Check companion multiclass mod integration 
- [ ] Integrate Complete Craftsman support

Include in changelog:

1.46.08
* Fixed XMLs for the ranger combat styles on the Complete Edition (sorry, testing with EE version).

1.46.07
* Dragon Shape now works correctly (tied to RacialTypes not working for EE, now separated additional download for Complete)
* Insignia of Healing is now a Conjuration spell (from Enchantment). TLK needs update
* Stalker of the Depths added to the sneak counter script
* Ranger with Shadow style added to the sneak counter script
* Ranger with Shadow style added to the sneak stacking script
* New Ranger Combat Style: Shadow
* Racialtypes separated to separate download for Complete edition to fix EE problems
* EE Levelup xml hooked to add ccs levelup script call missing from Complete edition
* Add new blueprints to the Jeannie store if they aren’t in the crafting 
* Delete extra lesser chasuble
* Moon Elf colors restored

1.46.06
* Crossbow Combat Style correctly set in ranger feat 2da
* EE levelup xml adjusted to allow for new combat styles (Rangers now have access to the 3 new styles)

1.46.05
* White Tiger/Leopard is fixed 
* All scripts now included again (damn migraine)
* Duplicate Grim Survival and Unstoppable Ferocity feats removed
* Skullclan Hunter now requires 1 level of Paladin since advancing progression without Paladin levels causes a crash 
* Hospitaler dialog isn't working with EE so they now gain an additional bonus feat at level 1 for picking the spellcasting feat. If they choose NOT to pick a spellcasting progression choice they will get a bonus feat but no spells (cls_bfeat_hosp and cls_feat_hosp). Update TLK to indicate this 

1.46.04
* Arcane Dilettante grammar corrected
* Factotum changed to any alignment and text updated to reflect that
* Crossbow Mastery and Epic Rapid Reload now use Req not OrReq for requirements

1.46.03
* Ranged Heals no longer mention undead, now mention Medium Range instead of touch
* New deities have their text and icons fixed 

1.46.02
* Vengeance Taker now correctly has its requirements enabled

1.46.01
* Fixed the classes that needed to be turned off (Death Blade, Optimist, Beastmaster)


1.46
- [x] Ancom script support for Arbalest
- [x] Anoint Weapon and Darkling Weapon now affect the off-hand
- [x] Arcane Archer description no longer indicates Tumble is a class skill 
- [x] Arcane Dil in class desc needs details 
- [x] Ashbound feat now accepts Telthor Companion and Beastmaster Companion
- [x] Aura of Unluck is now an instant action (text needs updating)
- [x] Bards may now correctly cast Gust of Wind
- [x] Blind-Fighting now provides immunity to blindness (except for the Yuan-ti)
- [x] Bug with full caster level option not respecting the Pathfinder setting fixed. Rangers/Paladins will now correctly get CL - 3 when Option 2 is set in the options.
- [x] Changes to existing scripts that check for weapon types to support the new weapons.
- [x] Check Demoralize DC
- [x] cmi_includes updated with new weapon types, new damage type
- [x] Confirm Mass Drown no longer has a spell resist check
- [x] Confirm Utterdark blast no longer heals undead
- [x] Dark Lantern should mention access to crippling strike
- [x] Diff k_mod scripts one last time for sp vs mp
- [x] Disable Chain Metamagic
- [x] Disable Force Mage
- [x] Doomguide description mentions it gets exotic weapon proficiency
- [x] Elemental Warrior gains 20 to their energy resist at level 5.
- [x] Ensure c_orglash, c_planetar, c_floatpixie, and c_slyph are removed
- [x] FEAT_EPITHET_HIPS_DONTLIE enabled. Verify (verify rogue still has access to hips at 13+)
- [x] Fiery Burst is now a 20' burst and the targeting UI matches
- [x] Finish Wild Arbalest
- [x] Frenzied Berserker's Frenzy description updated to indicate it only deals 2 damage per round when you have barbarian levels and 6 if you do not.
- [x] Genasi, Aasimar, and Tieflings no longer have +1 ECL and no longer gain free martial weapon proficiency (PGtF p190)
- [x] Gift of Healing now shows the affected area
- [x] Gloves no longer require any armor proficiency to wear.
- [x] Hawkeye should be level 1
- [x] https://gamefaqs.gamespot.com/boards/922154-neverwinter-nights-2/77118289 (con fix disabled by default)
- [x] Hurricanes Breath is now S range
- [x] Increased Acidic Splatter/Invisible Needle to M range. Removed 5' per spell level range text
- [x] Make sure hymn and song of requiem match description
- [x] Make sure vamp feast summons greater shadow still
- [x] Melee Mastery feats updated for new weapons
- [x] Merge module files with Source files
- [x] Merge module with override
- [x] Monk and Rogue class descriptions now mention they have high bab at 21-30
- [x] New ranged heals need new names/descriptions. 
- [x] Oversized Two Weapon Fighting updated for new weapons
- [x] Protective Ward needs added back (is disabled in feat, spellid exists)
- [x] Ranged Heals - Verify targeting is self, other, items
- [x] Ranger description now mentions Hide in Plain Sight is available at level 14
- [x] Remove CreatureExamine conflicting with TonyK, move ClearAllActions in equip to a UseConFix block for PWs only to avoid AI break (PWs only tend to care about exploits)
- [x] Remove Masterwork_WallShield in baseitems
- [x] Remove Monk/Druid Dalelands nerf
- [x] Removed k_inc_crafting (for MP only)
- [x] Reserve feats now mention new damage baseline of d3+3 per spell level
- [x] Reserve feats now use the highest mental stat
- [x] Reserve feats only affect enemies
- [x] Restore Hymn/Song
- [x] Review Silver Fang function vs Unstoppable and rename
- [x] Rogue description updated to indicate they have access to HiPS at 13+
- [x] Sacred Fist 10/10 progression, see errata mention text overruled table https://dtdnd.neocities.org/books/player/Complete%2520Divine%2520%5BErrata%5D.pdf
- [x] Sacred Flames are now supernatural
- [x] Selune now allows Paladins per Netheril - Empires of Magic. Guardians of Light 
- [x] Skullclan Hunter now mentions it has Paladin spellcasting progression.
- [x] Snowflake Wardance updated with new weapons
- [x] Spirit Shaman class description updated to mention it uses Wisdom for DC and spells known.
- [x] Storm Bolt is now a 30' bolt, not a 60' bolt
- [x] Stormlord updated to handle Short Spear, Hooked Spear, and Pike
- [x] Templar levels now stack with Paladin for the purposes of LoH.
- [x] The Touch of Fatigue spell, Snowflake Wardance feat, and Inspire Frenzy abilities will no longer apply fatigue if you have the Tireless feat. Currently only Rage, Frenzy, and Dervish Dance ignore fatigue for Tireless.
- [x] Touch of Healing accounts for the new heals
- [x] Unwind finesse change to creature weapons and 
- [x] Update protective ward script with the effects of the current description
- [x] Update reserve feat enhancement with text of current secondary effects
- [x] Verify Dismissal and Banishment do not affect animal comps and familiars
- [x] Verify Hexblade Bug fixed which now allows Epic Dark Companion to be taken
- [x] Verify New Weapon Set
* New Weapon: Bec de Corbin (Martial, Halberd, Blunt or Piercing Damage, d10, 20, x3, Two-Handed)
* New Weapon: Bardiche (Martial, Halberd, Slashing and Piercing, d10, 19-20, x2, Two-Handed)
* New Weapon: Guisarme (Martial, Halberd, Slashing only, 2d4, 20, x3, Two-Handed)
* New Weapon: Fauchard (Exotic, Halberd, Slashing and Piercing, d10, 18-20, x2, Two-Handed)
* New Weapon: Lucerne Hammer (Martial, Warhammer, Blunt or Piercing Damage, d12, 20, x2, Two-Handed)
* New Weapon: Dwarven Longhammer (Exotic, Warhammer, Blunt, 2d6, 20, x3, Two-Handed)
* New Weapon: Shortspear (Martial, Spear, Piercing, d6, 20, x2, One-Handed)
* New Weapon: Pike (Exotic, Spear, Piercing, d10, 20, x3, Two-Handed)
* New Weapon: Hooked Spear (Martial, Spear, Piercing, d8, 20, x4, Two-Handed)
* New Weapon: Ranseur (Martial, Spear, Piercing, 2d4, 20, x3, Two-Handed)
* New Weapon: Elven Curve Blade (Exotic, Greatsword, Slashing and Piercing, d10, 18-20, x2, Two-Handed)
* New Weapon: Maul (Martial, Warmace, Blunt, 2d6, 20, x3, Two-Handed)
* New Weapon: Great Flail (Martial, Flail, Blunt, d10, 19-20, x2, Two-Handed)
* New Weapon: Broadsword (Martial, Longsword, Slashing and Piercing, 2d4, 20, x2, One-Handed)
* New Weapon: Heavy Flail (Martial, Flail, d8, Blunt, 19-20, x2, One-Handed) (Added in 1.41, default Flail now)
* New Weapon: Flail (Martial, Flail, d8, Blunt, 20, x2, One-Handed (some Flails uses this)
- [x] Verify nw_s2_protaura and nw_s2_protauraA are correctly using dodge and the new dimensions
- [x] Verify script for Hexblade Ability Focus (Hexblade's Curse): Your Curses now debuff your target's Will save by 4 points even when you fail to curse them.
- [x] Verify script for Hexblade and Factotum's Greater Magic Weapon now affects both hands to support dual wielders.
- [x] Verify script for Hexblade Arcane Strike: Deals 1 additional point of magic damage for every 5 levels past 5th (3 at 10th, 4 at 15th, 5 at 20th, 6 at 25th, and 7 at 30th) if Hexblade is the only class the character has.
- [x] Verify script for Hexblade Arcane Strikes will provide a +1 DC
- [x] Verify script for Hexblade Boon of the Unlucky will provide a +1 DC with curses
- [x] Verify script for Hexblade Boon of the Unlucky: Now increases the concealment of Aura of Unluck by 10%
- [x] Verify script for Hexblade caster level is now equal to their class level.
- [x] Verify script for Hexblade Epic Misfortune: Now increases your Curse DC by 1.
- [x] Verify script for Hexblade Extra Aura of Unluck: Now increases Aura duration by 2 rounds.
- [x] Verify script for Hexblade Extra Hexblade's Curse: Each feat increases your Curse DC by 1.
- [x] Verify script for Hexblade Lingering Curse is going to provide a +1 DC with curses
- [x] Verify script for Hexblade Minor Shapeshift now provides a +1 DC with curses and Minor Shapeshift now lasts 1 round per caster level
- [x] Verify script for Hexblade Practiced Caster (Hexblade): Your Mettle ability now provides 10 + Hexblade level Spell Resistance at level 13. Spellcasting Prodigy improves this by +2.
- [x] Verify script for Hexblade Siphon the Weave increases your Curse DC by 1.
- [x] Verify script for Hexblade Spellcasting Prodigy now adds +1 additional cast per day of each spell level known for Hexblades (maximum still 8 )
- [x] Verify script for Hexblade Spiderskin now lasts 10 minutes per CL
- [x] Verify script for Hexblade uses per day stacking has the new spell counts
- [x] Verify script for Hexblade Vampiric Touch casts as though maximized and caps at 15d6.
- [x] Warpriest should be one word in the description
- [x] Web spell no longer mentions a spell resistance check
- [x] White tiger to snow leopard appearance for 1.46 (new model for 1.47)
- [x] Wild Hunter (rename Wild Marksman to support Marksman and Arbalest)
- [x] Wildfire Blade implemented
- [x] Winter's Blast is now a 30' cone


<!--
comment
-->