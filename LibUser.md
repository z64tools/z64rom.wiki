# What is LibUser?

LibUser is custom code file assembled from the source files inside `src/lib_user/`. This file is injected into `80700000` address in the memory. This code will be available for all custom actors and most of the code. Boot won't necessary be able to access this code as loading this will not happen immediately on boot. It will be available for boot title and after that.

Main usage for this would be to do your system changes while having good amount of room to change game behaviour.

Another usage would be having your own `"PlayState"` here, where you have values or states going on. This will be accesible for all files that has `#include <uLib.h>` included for them. 

## Limits

LibUser has only `724.00kB` reserved for it. Having a ton of data here might not be optimal but can definitely be done.

## Asm Vanilla Hook

This will behave somewhat same as LibCode but the difference is in that it will only write a hook into this function. This way you do not need to care about the original code size limitations.

In order to hook a function into here you'll have to have the function name matching exactly to what the z64hdr has that function named. Basically having **overlapping** name. Also on top of that you'll have to use `Asm_VanillaHook` macro in order for the hooking to be possible.

Example:
```c
Asm_VanillaHook(Player_IsChildWithHylianShield);
s32 Player_IsChildWithHylianShield(Player* this) {
#if Patch_WieldHylianShieldLikeKokiriShield == true
    
    return 0;
#endif
    
    return gSaveContext.linkAge && (this->currentShield == PLAYER_SHIELD_HYLIAN);
}
```

## Useful New Functions

****Debug_Text(r, g, b, x, y, fmt, ...)****
- Draw text on screen

****osLibPrintf(fmt, ...)**** 
- Print text on console, by default the vanilla prints are muted

## DMA Requests in z64rom

Due to the way that z64rom handles the DMA table and movement of data within the rom, rather than use the RomStart for DMA requests, these entries should be replaced with the correct indices.

The DMA entries can be found here: https://wiki.cloudmodding.com/oot/File_List/Debug

```c
// Vanilla
void Font_LoadMessageBoxIcon(Font* font, u16 icon) {
    DmaMgr_SendRequest1(
        font->iconBuf,
        (u32)&_message_staticSegmentRomStart[4 * MESSAGE_STATIC_TEX_SIZE + icon * FONT_CHAR_TEX_SIZE],
        FONT_CHAR_TEX_SIZE, 
        "../z_kanfont.c", 
        100
    );
}
```
```c
// z64rom Replacement
#include <uLib.h>  // MUST BE INCLUDED
/*
   z64ram = 0x8006EEBC
   z64rom = 0xAE605C
*/
void Font_LoadMessageBoxIcon(Font* font, u16 icon) {
    DmaMgr_SendRequest1(
        font->iconBuf,
        gDmaDataTable[18].vromStart + 4 * 0x1000 + icon * FONT_CHAR_TEX_SIZE,
        FONT_CHAR_TEX_SIZE,
        "",
        0
    );
}
```

