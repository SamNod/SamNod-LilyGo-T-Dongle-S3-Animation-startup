  LilyGO T-Dongle S3 Boot Animations – Custom USB Army Knife Startup Sequences
  A collection of custom autorun.ds scripts for the LilyGO T-Dongle S3 running USB Army Knife firmware. 
  This creates a "Hollywood-style" boot animations on the screen when the dongle is plugged into a power source.

  Included Animations & Effects:

  - Apple Logo Splash
  - Displays a custom PNG image (/1.png) for 2.5 seconds as a clean startup splash screen. (Can customisable to needs)
  - Rapid Boot Log Scroll
  - Simulates a fast-scrolling terminal log output with ~100 lines of fake debug/info/warn messages (e.g. "[BOOT] Initializing ESP32-S3...", "[OK] SD card detected", "[INFO] Web server @ 4.3.2.1:8080").
  - Text appears line-by-line with 15 ms delays for a high-speed "system booting" effect. Lines are cleared and repainted to create the illusion of scrolling upward without overlap.

  Features:

  - Clean transitions with DISPLAY_CLEAR
  - Fully standalone – runs automatically on power-up via autorun.ds
  - No extra files required beyond your existing /1.png logo, (or if you want to customise the apple logo).

  Additional notes:

  - If you would like to change the image(s): 1.png, 2.png, 3.png, 4.png and 5.png - if you would like, you can do so by creating a 160x80px canvas on any type of software,
  - (e.g: photopea.com, microsoft paint, canva, photoshop, etc..) and pasting your image and saving it as a png file, then moving the image to your SD card.
  - Follow @Samuelstuff, (@flipperzeros for now) on Tiktok: https://tiktok.com/@flipperzeros (more socials coming soon).
  - Delete the 5.png file if you would like.
