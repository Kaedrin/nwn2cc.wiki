On Module Start Script -

ExecuteScript("cmi_pw_mod_start", GetModule());

***

On Player Equip Item Script -

object oPC = GetPCItemLastEquippedBy();
ExecuteScript("cmi_player_equip", oPC);

***

On Player Level Up Script -

object oPC = GetPCLevellingUp();
ExecuteScript("cmi_player_levelup", oPC );

***

On Player Unequip Item Script -

object oPC = GetPCItemLastUnequippedBy();
ExecuteScript("cmi_player_unequip", oPC);

***

On PC Loaded Script -

object oPC = GetEnteringObject();
ExecuteScript("ccs_pc_loaded",oPC);
***

On PC Rest Script -

object oPC = GetLastPCRested();
ExecuteScript("ccs_player_rest",oPC);

***

On Heartbeat Script -

ExecuteScript("cmi_mod_hb", OBJECT_SELF); //This is the module

***

Special Note:
PW's can comment out the IsModuleSupported line of the cmi_pc_loaded script because the Module Start already takes care of this. This is more for SP users.

***

Recommendations:
Reviewing content currently for suggestions to turn off/tweak

Class Changes: 
1. Disable the Heartwarder, Forest Master, and Dragon Disciple because you can't relevel these correctly due to the stat increases. A proper relevel npc would delete the char and let you recreate with the same xp (suggest storage where they can store their items).
1. Disable Avenger and just allow the Assassin to have any alignment (which is currently is set to)
1. Disable Mystic Knight
1. Disable Forest Master
1. Review Swiftblade for disabling

Feat Changes:
1. Disable Daring Outlaw until you review Swashbuckler with it
1. Disable Practical Metamagic feats
1. Disable Ember Guard feat

General Changes:
1. Add a relevel NPC till things are settled on balance
1. Replace Keen Senses with a spot bonus or Skill Focus (Spot). It's abusively good for pvp as it exists. NWNx4 may have a better replacement/fix for it.
1. Replace Death Attack 1d6 (xd6) with normal sneak attack to avoid the exploits
1. Replace Expose Weakness with a new feat to avoid the autohit exploits with HiPS
1. Disable Wildshape cmi options until reviewed