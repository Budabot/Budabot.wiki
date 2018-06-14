  1. Open "/core/BotRunner.php" and update $version (ex: $version = "3.2_RC1")
  1. Update "/docs/releasenotes.txt"
  1. Check "upgrade.php" and update as necessary.  If the last release was a GA release, remove the upgrade scripts relating to that release.
    1. Updated 'minRequiredVersion' if necessary (typically required for the first RC release).
  1. Update API docs and update version in docs
  1. Commit these changes
  1. Tag this release (1.0_RC9)
  1. Create the archive
      1. Make sure you have pulled down the lastest version of master and then make a copy
      1. Remove the .git folder and .gitignore file
      1. Remove composer.json, composer.lock, composer.phar, and composer_install.bat
      1. Remove DEV_MODULE and GIT_MODULE from /modules
      1. Rename budabot folder to `"Budabot<version>"` if it's not already (eg: "Budabot1.0_RC9", "Budabot2.0_GA", etc)
      1. Zip the folder into a zip file called `"Budabot<version>"` (eg: "Budabot1.0_RC9.zip", "Budabot2.0_GA.zip", etc)
  1. Go into Github releases and edit the tag you created. Upload the zip file.
  1. Make a post on budabot.com notifying people of the releasing, listing the fixes and changes, and listing any known issues that still need to be addressed and cross link to Release.

All done!