### Post 1.46 Work
- [ ] Use Neverworker and update the AI categories of spells/feats
- [ ] **Create/Use robocopy scripts to automate some of the build process**
- [ ] Write orphan finder code routine for NWN2TK to find lost tlk entries
- [ ] AI Support Review (TonyK AI support)
- [ ] Move new cmi_options to 2DA file for SP, single NSS file for MP
- [ ] Work on cleaning up the NWN2TLK tool for distro

### 1.46.10 Update
- [ ] Updated Levelup XML for Patch 1

### 1.46.11 Update
- [ ] Updated Levelup XML for Patch 1 (carried from patch 10, pushed to non-Steam)
- [ ] Add note to Warlock description that their DC is based on Cha
- [ ] Update isWeaponFinesseable with new weapons
- [ ] Review/Update all weapon functions
- [ ] Do a pass on core scripts and add function declarations to the top of them
- [ ] Shuriken added the Weapon Mastery (Ranged) (tlk, feats done, need script support)
- [ ] Remove all instances of wildshape cursed object when shifting
- [ ] Warlock point blank shot changed to 15'
- [ ] Dervish Dance adds a 6s cooldown to avoid burning uses
- [ ] PrC review for 1/day system turned into 5 minute cooldown (-1 minute per additional use/day) - maybe
- [ ] Check Armor Training refresh/timing issues (loaded/spell script vs equip?)
- [ ] For sanity, check GetSkillRank and make sure it returns any +skill mods and feats
- [ ] Update fascinate the vary DC per target, update description with d20 + Perform DC not 10 + Perform
- [ ] Haven Song should get the d20 + Perform DC not 10 + 1/2 class + Cha
- [ ] Improved Reaction FEAT_IMPROVED_REACTION description should be updated to indicate it is instant
- [ ] Ghostly_Visage nerf removed (10% back to 20% concealment)
- [x] Mass Camouflage now 10 minutes per level per PnP
- [x] Displacement can no longer have still spell applied since it has no Somatic component
- [ ] Need to remove Entropic Warding (Warlock) nerf
- [ ] Joyful Noise now accepts Still Spell metamagic
- [ ] Dread_Seizure loses the vocal component
- [ ] Tyranny Domain dominate monster missing

### 1.47.0 Content
- [ ] **Create robocopy scripts to automate some of the build process**
- [ ] [[Dark Champion]]
- [x] Flesh out class 2da files
- [ ] Fill in feat #s for cls_feat
- [ ] Implement class entry
- [ ] Implement new feats
- [ ] Implement new spells
- [ ] Update Dark Blessing/Aura of Despair scripts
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
- [ ] Confirm Practical Extend, Silent, and Still work and document as new feats (enabled instead of disabled)
- [ ] Feat Category review of all feats
- [ ] Review Wildshape code -> look at stacking skills/save bonuses if there are multiple of the same type
- [ ] Integrate Faux's Spell Sneak Attack improvements
- [ ] [[Spirit Shaman Prestige Class]] for servers
- [ ] [[Knight of the Fey Wilds]] PrC
- [ ] A number of domains are missing epithet feats. Fix 

Further parts of 1.47 series moved to [[1.47]]

### Build Process
- [ ] Update credits 
- [ ] Update the wiki 
- [ ] Generate MP 2da files 
- [ ] Generate MP tlk file
- [ ] Generate non-English tlk files
- [ ] Only one of gui_ccs_player_levelup.nss and gui_ccs_player_levelup_SP.nss should be included from Script Master. SP for the single player version.
- [ ] Only one of ccs_pc_loaded_mp.nss and ccs_pc_loaded_sp.nss should be included from Script Master. SP for the single player version.
- [ ] Only one of cmi_mod_hb_sp.nss and cmi_mod_hb_mp.nss should be included from Script Master. SP for the single player version.
- [ ] Generate PW Docs
- [ ] Update cmi_options wiki page with current values, row 46-47, review suggested defaults as well

<!--
comment
-->