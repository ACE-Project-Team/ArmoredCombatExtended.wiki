This page will be focused on bringing to you the list with all the console commands which ACE provides you. Note you normally dont require know this, as you can access to these commands by using the serverside/clientside panel built in menu, but nothing to have it here if still wants see them.

_Disclaimer: This section may contain commands which were never tested before. To let you know, they will be tagged with a [X] next to the command._ 

_Additional Note: Some commands could have a name change in future updates. This will be marked by [/] as well._

***

## Limits

### sbox_max_acf_gun
Defines the amount of guns to be spawned per player
### sbox_max_acf_rapidgun
Defines the amount automatic guns to be spawned per player
### sbox_max_acf_largegun
Defines the amount of guns above 100mm to be spawned per player
### sbox_max_acf_rack
Defines the amount of racks/pods to be spawned per player
### sbox_max_acf_smokelauncher
Defines the amount of smoke launchers to be spawned per player
### sbox_max_acf_ammo
Defines the amount of ammo crates to be spawned per player
### [X]sbox_max_acf_misc
Defines the amount of any uncategorized ace ent from being spawned per player

### [X]acf_meshvalue
### [X]sbox_acf_restrictinfo
### ACFM_FlaresIgnite
Enable if players should be ignited by flares if they touch it. This function is broken and no longer needed. Flares must do
### ACFM_GhostPeriod
Defines the amount of time (in secs) of ghosting for missiles once they were fired. This is used to prevent of missiles from detonating with the launcher. Removed since git 473, now each missile has its own ghost time.

***

## Legality check commands
### acf_legalcheck (0-1)
Enables or disable the legality check on the server. This have inmediate effect so no restart is required
### acf_legal_ignore_model (0-1)
Enabling this, legality check will skip model check, allowing ace ents to have any model if possible.
### acf_legal_ignore_solid (0-1)
Enabling this, legality check will skip the solid state of the prop, allowing non-solid ace ents on the field.
### acf_legal_ignore_mass (0-1)
Enabling this, legality check will skip the mass check, allowing ace ents to have lower masses than they should have.
### acf_legal_ignore_material (0-1)
Enabling this, legality check will skip the material composition of the ace ent, allowing to use other materials in it.
### acf_legal_ignore_inertia (0-1)
Enabling this, legality check will skip inertia component of an ace ent. This will allow to have different ace ents with different scale sizes.
### acf_legal_ignore_makesphere (0-1)
Enabling this, legality check will skip makespherical check over the ace ents, leading to ace ents to have it.
### acf_legal_ignore_visclip (0-1)
Enabling this, legality check will skip the visual clip check. This one is really irrevelant as visclips bypass never worked for ace ents.
### acf_legal_ignore_parent (0-1)
Enabling this, legality check will ignore the gate requirement, so you can parent your ace ents directly to propbase. Removed since git 462

***

## Forces

### acf_hepush (0-1)
Allows/disallows that HE can push contraptions. Disabling it will avoid contraptions being moved by explosions.
### acf_recoilpush (0-1)
Allows/disallows if recoil should move the contraption if firing.

***

## Debris

### acf_debris_lifetime (0-infinite)
Defines the amount of time (in secs) that debris will stand before of being deleted. Leaving this 0 means forever
### acf_debris_children (0.0-1.0)
Defines the probability of debris being created from the contraption once its gate was destroyed. For better performance, leave this 0
### acf_debris_clear
Clears all the debris from the server. Available since git 462 (future version)

***

## Spalling

### acf_spalling (0-1)
Enables additional spalling of being created by penetrations. HESH doesnt count here.
### acf_spalling_multipler (1-5)
Adjust the amount of spalling being created by penetrations. HESH doesnt count here.

***

## Misc

### acf_healthmod
Adjusts the health factor of the props. Greater number => more health per prop
### acf_armormod
Adjust the amount of armor per prop. I suggest to leave this 1 unless you know what you are doing!
### [X]acf_ammomod
Adjust the ammo capacity size. Ammo crates dont rely on liquid shell concept so this could not work really
### [X]acf_gunfire
Allows/disallows that ace guns can fire. If you dont want a combat centered environment on your server, leave this 0. Never used

***

## Prop Protection

### acf_enable_dp (0-1)
Enables/disables the ACE Damage Protection on the server.

***

## ClientSide

### [/]ACFM_MissileLights (0-1)
Enable/disables clientside lightning to ACE environment (like gunfire, explosions), but may impact performance!

### acf_cl_particlemul (1-5)
Adjusts the amount of particles to be created by ACE. Leave this to 1 for better performance