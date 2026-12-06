PAVILION – ANDROID APP
======================

Your scorer page is in app/src/main/assets/index.html. To update the app later,
replace that file and build again.

OPTION A – Build on GitHub (no software to install)
1. Create a free account at github.com and make a new repository.
2. Upload everything in this folder (keep the folder structure, including
   the hidden ".github" folder). Using GitHub Desktop is the easiest way.
3. Open the repository's "Actions" tab. The "Build APK" job starts by itself.
   If it doesn't, choose it and click "Run workflow".
4. When it shows a green tick (about 3–5 minutes), open the run and download
   "Pavilion-apk" at the bottom. Unzip it to get app-debug.apk.

OPTION B – Build with Android Studio
1. Install Android Studio (developer.android.com/studio).
2. File > Open and pick this Pavilion folder. Let it finish syncing.
3. Build > Build App Bundle(s) / APK(s) > Build APK(s).
4. Click "locate" in the popup to find app-debug.apk.

INSTALLING ON YOUR PHONE
- Copy app-debug.apk to the phone (USB, Google Drive, email…) and tap it.
- Android will ask you to allow installs from that source. Allow it once.
- Play Protect may warn that the app is from an unknown developer. Choose
  "Install anyway". That warning is normal for apps you build yourself.

NOTES
- Matches are saved on the phone and survive closing the app. Uninstalling
  the app deletes them, so use Matches > Backup first.
- Matches saved in your PC browser don't move over by themselves. Use
  "Show backup" on the PC, then paste that text into "Restore from text"
  in the app.
- The app works offline. With no internet it uses the phone's standard font
  instead of Barlow.
