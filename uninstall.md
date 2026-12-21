# Clear data or uninstall

You can clear saved notes or remove an API key without uninstalling Marker Toolbox. The standalone app and Workflow Extension share data, so changes affect both.

## Clear comments and staged exports

1. Close other Marker Toolbox windows and the Workflow Extension to prevent an older copy of the notes being saved again.
2. Empty the notes editor and close the workspace. Reopen it to check that your client text is gone.
3. After Final Cut Pro has finished importing, open **Staged Exports** and remove the items you no longer need. Check that any referenced media or drawings are safely copied before using **Remove All**.

Files you exported to other folders and markers in your editing projects are separate copies.

## Remove keys and stop remote access

Open **Settings → AI Providers**. For each provider with a saved key, select **Remove Key**. For a custom server, select its Base URL first. Repeat for each address you used. Revoke keys in the provider account to invalidate them everywhere. A server that accepts requests without a key can still receive requests if you choose it again.

Version 2 keeps the original version 1 OpenAI key during migration. If you no longer need it, use **Keychain Access** to find the legacy account `com.latenitefilms.MarkerToolbox.OpenAIAPIKey` or, for versions before 1.3.0, `com.latenitefilms.MarkerToolbox.WorkflowExtension.APIKey`. Check the account before deleting it, especially if you still use version 1.

## Reset shared preferences

**This resets all shared settings, including saved comments, custom prompts and remembered cloud permissions.** Removing a key alone does not reset permission. Save anything you need first.

1. Quit Marker Toolbox and Final Cut Pro.
2. In Finder, choose **Go → Go to Folder** and paste `~/Library/Group Containers/A5HDJTY9X5.com.latenitefilms.MarkerToolbox/Library/Preferences/`.
3. Look for the preferences file named for the Marker Toolbox App Group (`A5HDJTY9X5.com.latenitefilms.MarkerToolbox.plist`). If present, move only that file to the Bin and restart your Mac before reopening the app. If you cannot identify it, [contact support](/support/) before changing anything.
4. Check your settings before using a cloud provider again. Resetting preferences does not remove Keychain items or delete data already sent to a service.

## Uninstall the app

After completing any cleanup you want, quit Marker Toolbox and Final Cut Pro. Move Marker Toolbox from Applications to the Bin.

If you also want to remove all local app data, check the following folders in Finder. Back up any files you need before removing the Marker Toolbox folders. The shared folder also contains staged exports and may contain older logs.

- Shared app data — `~/Library/Group Containers/A5HDJTY9X5.com.latenitefilms.MarkerToolbox/`
- Standalone app — `~/Library/Containers/com.latenitefilms.MarkerToolbox/`
- Workflow Extension — `~/Library/Containers/com.latenitefilms.MarkerToolbox.WorkflowExtension/`

[Privacy Policy](/privacy/) · [Support](/support/)
