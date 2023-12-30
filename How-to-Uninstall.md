# Using QuickPatcher
If the `friends.js.first-backup` file exists, the QuickPatcher application will offer an option to restore the backup file and uninstall the patch. This file is automatically created when you use the QuickPatcher application to install the patch.

### Step 1
Launch the QuickPatcher.

![Uninstall Step 1](https://github.com/TiberiumFusion/FixedSteamFriendsUI/assets/6332277/42cf873b-8cad-4ad4-9b66-537b537f5f0f)

### Step 2
Set the path to your Steam install if needed (it will be autofilled), then click the **Restore Backup & Uninstall FriendsUI Patch** button.

![Uninstall Step 2](https://github.com/TiberiumFusion/FixedSteamFriendsUI/assets/6332277/9f7cbc0e-eb7e-49e1-8962-978ea393841a)

And you're done. You can now close the QuickPatcher and launch Steam.

# The Manual Way
## Method 1: If you created the `friends.js.first-backup` file
If you used the QuickPatcher to install the patch, or you followed Step 3 in the manual install instructions and manually created `friends.js.first-backup`, you can perform the same uninstall procedure that the QuickPatcher does.

### Step 1 - Browse the Steam client's program files
Open explorer and browse to directory where Steam is installed. This is typically `C:\Program Files (x86)\Steam\`.

If Steam is running, close it. Otherwise, you will need to use a utility to forcibly release the locks Steam may be holding on its program files.

### Step 2 - Delete the patch files
Open the `clientui` directory. Delete the following items:
* The `friends.js` file
* The `steam-chat.com-snapshot-mod-{guid}` folder

### Step 3 - Restore original `friends.js`
Rename the `friends.js.first-backup` file to `friends.js`.

The contents of `Steam\clientui` will now look like this:

![Step 3](https://github.com/TiberiumFusion/FixedSteamFriendsUI/assets/6332277/014b1fa1-eb08-4386-8ec6-e7c43c0df6d8)

The uninstall is complete. Steam will now try to run the friends/chat PWA at `steam-chat.com` instead.

## Method 2: If you did not back up `friends.js`
In this scenario, you will need to obtain the stock, unmodified copy of `friends.js` for the installed version of your Steam client.

The most straightforward way is to perform a forced in-place Steam update. For instructions on how to do this, refer to the [**Appendix**](https://github.com/TiberiumFusion/FixedSteamFriendsUI/wiki/Appendix#how-to-perform-a-forced-in-place-steam-update) article.