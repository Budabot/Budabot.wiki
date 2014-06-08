# How to create a release version of Budabot

  1. Open "/core/BotRunner.php" and update $version (ex: $version = "3.2_RC1")
  1. Update "/docs/releasenotes.txt"
  1. Commit these changes
  1. Tag this release (1.0_RC9)
  1. Create the archive
      1. Make sure you have pulled down the lastest version of master and then make a copy
      1. Remove the .git folder and .gitignore file
      1. Remove DEV_MODULE and GIT_MODULE from /modules
      1. Remove from lib-folder composer-files, patch-file(s) and !PhingTasks subfolder
      1. Remove from docs-folder everything else except txt-files
      1. Remove ci.xml and build.xml
      1. Remove tests folder
      1. Rename budabot folder to `"Budabot<version>"` if it's not already (eg: "Budabot1.0_RC9", "Budabot2.0_GA", etc)
      1. Zip the folder into a zip file called `"Budabot<version>"` (eg: "Budabot1.0_RC9.zip", "Budabot2.0_GA", etc)
  1. Go into Github releases and edit the tag you created. Upload the zip file and paste in the release notes
  1. Make a post on budabot.com notifying people of the releasing, listing the fixes and changes, and listing any known issues that still need to be addressed and cross link to Release

All done!