# The Easy Way
The most substantive part of this project by far is actually the QuickPatcher application, which makes installing & uninstalling the patch as easy as clicking one button. I recommend this option for most users.

### Step 1
Go to the [**Releases**](https://github.com/TiberiumFusion/FixedSteamFriendsUI/releases) page. Select a release (such as the [latest](https://github.com/TiberiumFusion/FixedSteamFriendsUI/releases/latest)) and download the `QuickPatcher_Patch_vX.X.X.zip` for that release.

The QuickPatcher application includes the patch files. You do not need to download them separately.

### Step 2
Extract the zip archive somewhere, then launch the QuickPatcher.

![QuickPatcher Demo 1 Narrower Edit](https://github.com/TiberiumFusion/FixedSteamFriendsUI/assets/6332277/ecfe0c57-c808-4044-8c58-b39526a0f88f)

### Step 3
Set the path to Steam if needed (it will be autofilled), then click the **Install FriendsUI Patch** button.

![QuickPatcher Demo 2 Narrower Edit](https://github.com/TiberiumFusion/FixedSteamFriendsUI/assets/6332277/f9133daa-b514-49a6-9f7c-dae2239b1b03)


And you're done. Close the QuickPatcher, launch Steam, and get back to chatting with your friends.

# The Manual Way
This is the same procedure that the QuickPatcher application performs. If you are unable to use the QuickPatcher (e.g. you have Steam installed on Linux), you will have to follow these steps.

### Step 1 - Obtain the patch files
Go to the [**Releases**](https://github.com/TiberiumFusion/FixedSteamFriendsUI/releases) page. Select a release (such as the [latest](https://github.com/TiberiumFusion/FixedSteamFriendsUI/releases/latest)) and download the zipped `PatchPayload_vX.X.X-guid` archive for that release. This archive contains all of the patch files that you will be adding to your Steam client.

### Step 2 - Browse the Steam client's program files
Open explorer and browse to directory where Steam is installed. This is typically `C:\Program Files (x86)\Steam\`.

If Steam is running, close it. Otherwise, you will need to use a utility to forcibly release the locks it may be holding on its program files.

### Step 3 - Back up the existing `friends.js` (optional)
Open the `clientui` directory. It contains a few files and folders, including `friends.js`. Rename `friends.js` to something different - the recommended name is `friends.js.first-backup`, which is what the QuickPatcher application uses.

You can create this backup somewhere else, if you prefer, or you can skip this step entirely. The patch does not depend on the original `friends.js` file.

### Step 4 - Install the patch files
Navigate up one folder level in explorer so you are back at the root Steam directory.
<br/>Now extract the contents of the `PatchPayload*.zip` archive into the root Steam directory. The zip contains a single root element: a folder named `clientui`, which will be merged with Steam's `clientui` folder. If you skipped Step 3, choose yes when prompted to overwrite `friends.js`.

The contents of `Steam\clientui` will now look like this:

![Manual install step 4](https://github.com/TiberiumFusion/FixedSteamFriendsUI/assets/6332277/5157e143-578f-452a-a392-1b1a405f3fa1)

The install is complete. Launch Steam and you are good to go.


***


## Uninstalling the patch

Refer to the [**How to Uninstall**](https://github.com/TiberiumFusion/FixedSteamFriendsUI/wiki/How-to-Uninstall) article.