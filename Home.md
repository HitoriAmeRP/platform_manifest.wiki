# Tree adaptations

if you come from TWRP: close to none, there arent much to explore, you can even use your TWRP tree as is

there are some small build variables added though

## Build variables

### TW_SKIP_GET_FOLDER_SIZE

(introduced in [this commit](https://github.com/HitoriAmeRP/platform_bootable_recovery/commit/3e013198e7304773217bad659c23f7b174043e68))

use this if your recovery gets stuck for a long time during the "Updating partition details..." message

### TW_USE_SIMPLIFIED_KEY_DIR_CHECK and TW_BIND_UMOUNT_BEFORE_FORMAT

(introduced in [this commit](https://github.com/HitoriAmeRP/platform_bootable_recovery/commit/6a39c1a904668d935be502ee3109d0af79b5b614))

use these if decryption gets wonky
this commit was originally used for "begonia" (Redmi Note 8 Pro), so you might want to enable both if you are in the same trope (realme/redmi launched with Q)
