Adding a new boot animation
---

1. Get bootanimation.zip and clean it up
  1. At a minimum, these files are required:
    - 01_....mp4
    - 02_....mp4
    - videodesc.txt
  1. Remove any carrier folders (att, vzw)
  2. There should only be one video file per number. If there are multiple videos with the same number, delete one.
    - For example, the stitch animation contains these files: 01_intro.mp4, 02_fade.mp4, 02_loop.mp4  
      Remove 02_fade.mp4 so 02_loop.mp4 plays instead.
2. Create the logo
  1. Download the mlogo tool from here:  
    http://forum.xda-developers.com/moto-x/themes-apps/app-moto-x-g-boot-logo-command-line-tool-t2819494
  2. Get the sol.png file that should be included with the boot animation and rename it to logo_preview.png
  3. Copy the logo file from one of the other animations (the logos are from the latest stock ROM for each device)

            cd motorola-boot-animations/newlogo
            cp -r ../aprilfool/logo .

  4. Update logo.bin with the new logo

            for folder in `ls -1 logo`; do mlogo logo/$folder/logo.bin replace logo_unlocked logo_preview.png; done

  5. Make sure the new logo.bin files are all 4 MiB or less (pack-animations.sh will verify this)