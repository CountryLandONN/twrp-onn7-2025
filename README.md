# twrp-onn7-2025
TWRP for the onn 7" 2024 (2025 variant) (100135924).

ONLY for firmware val20250717 with an unlocked bootloader. Tested on one tablet. Flash at your own risk.

Questions or feedback? Here's the [XDA thread](https://xdaforums.com/t/recovery-unofficial-beta-twrp-3-7-1-for-onn-7-2024-2025-variant-100135924.4815189/).

Working: display, touch, ADB, microSD, zip installs, system partitions (read-only), Magisk

Not working: /data (still encrypted)

Not tested: fastbootd, slot switching, restoring backups

Back up your own boot image first. Recovery is inside boot on this tablet, so that backup is your way back.

Only flash your active slot. Never flash both slots. A bad image on both can leave you with no way to recover.

Make sure you can get into the bootloader with the buttons before you flash.

Install (use boot_b if that's your active slot):

fastboot flash boot_a twrp_onn7_2025_v2.img

fastboot reboot recovery

If you are rooted, this removes root. To get it back, patch this image in the Magisk app and flash that, or flash your previous boot image to remove TWRP.

## License
The device tree is Apache 2.0. TWRP is GPLv3, built from the twrp-12.1 source: https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp. The kernel is the unmodified stock onn kernel (GPLv2).

## Credits
- Travisholt92 for the original device tree: https://github.com/Travisholt92/twrp_device_onn_mid7021_mq
- TeamWin for TWRP
- Made with help from AI (Claude)

SHA256: 05bf3874571a99affeb3dcf47278fab9059700ecdbaa2393eef1dd707e2c7e37

![TWRP main menu](Screenshot_2026-12-27-03-22-24.png)
TWRP saves screenshots sideways with red and blue swapped on this tablet. The actual screen looks normal.
