This section was made in order to help to fix the most common issues that you could experiment with ACE.

## Issue #1: ACE weapons don't deal damage at all.

There are 3 reasons not to have damage. As:

1.-ACE doesn't detect a CPPI and the Damage Permission is ON. ACE needs it so damage can be dealt correctly.

2.-You have enabled sbox_godmode command on your server, which means all ace damage has been disabled too.

3.-You have disabled the damage by using the "safe mode", located at utilities > ACF > set permission mode

**Solutions:** 

Here's the a solution for each issue described above:

1.- Install any CPPI compliant addon, **like [NADMOD](https://steamcommunity.com/sharedfiles/filedetails/?id=159298542)**. Then, restart your game.

2.-Open your console and type "sbox_godmode 0", excluding ""

3.-go to utilities > ACF > set permission mode > change mode to "none"

## Issue #2: ACE is experimenting tons of LUA errors. Everything is broken!

Errors could be due to multiple reasons, the main issue is one of the main ace files were overwritten, like having non-compatible addons, using other acf versions, etc.

**Solutions:** In order to fix, make sure you have one instance of acf at once (ace only) and restart your game. If that doesnt work, then disable all your addons (excepting wiremod & nadmod) and restart your game. After that, start a new game and check if errors are gone. If errors persist, and you are using the workshop version, unistall ace and check that .gma was deleted as well, after that reinstall it and do the same as 2nd method. If issues continue you should contact me.

## Issue #3: I'm trying to get ACE using SVN and i got this error: "malformed xml no element found at line xxx"

SVN tortoise tends to fail for no reason. This could be your own PC, OS version, bad svn credentials, whatever to be honest.

**Solutions:** Use other method, like using GIT. This one is proven not to fail very often like svn, or **try the [workshop edition](https://steamcommunity.com/sharedfiles/filedetails/?id=2512558788)!**

## Issue #4: My engines are ERRORs

Something terrible has happened with your files that were not fully downloaded. Probably a error during internet connection, damaged disk, etc. 

**Solutions:** Depending on the issue that is causing the errors, **it's mandatory to fix it before to redownload it again**. Download it once you've fixed.

## Issue #5: Some textures, like the engines and gearboxes, are RED and not as the usual ACF texture.

Some addons, like ACF customs, overwrite some textures from main ACE, **if you are using the workshop version**, it will be very common that you have this issue.

**Solutions:** In order to fix, we must go to ACF custom and delete the folder "engines" located at GarrysMod/garrysmod/addons/acf-custom/materials/models/engines . If you don't have ACF custom at the moment that you are experimenting this issue, you'll need to find the addon and then, remove the indicated folder.

## Issue #6: I've downloaded ACE, but i don't see anything and did as you've said.

Gmod addons (specially those that are not on workshop) doesn't load into the game inmediately. You need to restart it, so you can see the new content.

**Solutions:** Restart your game.

## Issue #7: When im trying to spawn X ACE ent, it says: "Couldnt create the entity".

ACE is **not** an independant addon. It still requires **[Wiremod](https://steamcommunity.com/sharedfiles/filedetails/?l=spanish&id=160250458)** and **[Nadmod](https://steamcommunity.com/sharedfiles/filedetails/?id=159298542)**, so make sure to download them alongside ACE to avoid issues.

**Solutions:** Install the indicated addons and restart your game.