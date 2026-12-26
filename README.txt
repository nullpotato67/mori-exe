Mori.exe — iPhone X home screen version

Upload everything in this folder to the root of your GitHub Pages repo
(index.html, wallpaper.jpg, boot-logo.png, icons/). Then write the Pages URL to the NFC tag.

Replace any time (keep the file names):
  boot-logo.png              your restart logo, white on a transparent background (placeholder circle for now)
  wallpaper.jpg              home screen photo, 1125 x 2436
  icons/*.png                app icons; folder_*_dark.png and dock_dark.png are used on the black home screen
  icons/calendar_blank.png   empty calendar tile; day and date are drawn on top from the phone's clock
  icons/clock_base.png, clock_hour.png, clock_minute.png   the hands turn with the phone's time

Settings are at the top of the script in index.html:
  CLOCK_24H     true = 13:21, false = 1:21, 'auto' = the phone's region default
  LABELS        'en' or 'auto' (Korean app names on Korean phones)
  STATUS_BAR_PT 44 for iPhone X

Staff reset: press and hold the top-left corner for 2.5 seconds.
