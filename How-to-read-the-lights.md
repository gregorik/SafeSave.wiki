# User Manual
The Traffic Light System

SafeSave resides in the main Level Editor toolbar (next to Play). It actively monitors your project status.

🟢 Green: Synced

"You are Safe."

    Status: Your file matches the server. You have no local changes.

    Action: Safe to edit.

    Note: Clicking this button forces a network check (Refresh).

🟠 Orange: Push Changes

"You have unsaved work."

    Status: You have modified an asset (Dirty), but it is not on the server yet.

    Action: Click to Save & Submit.

    Behavior: Saves all dirty packages to disk → Opens the "Submit Files" window.

🔵 Blue: Update Available

"Your teammate updated this file."

    Status: The server has a newer version of the active map/asset than you do.

    Action: Click to Get Updates.

    Behavior: Pulls the latest changes from the server and reloads the asset.

        Note: If using Git (Beta), this relies on the plugin correctly reporting IsCurrent: False.

🔴 Red: Safe Update (Conflict)

"STOP. Danger."

    Status: You have unsaved local work AND the server has updates for the same file.

    Risk: Pushing now breaks the build. Pulling now deletes your work.

    Action: Click to Safe Merge.

    The Protocol:

        SafeSave forces a Save to Disk.

        SafeSave triggers a Sync/Merge input.

        Unreal Engine opens the Visual Merge Tool, allowing you to combine changes.

The "Billy" Lock (Lock Notification)

If you use Perforce (P4) or Git LFS Locking, files can be checked out by specific users.

    Behavior: When you open an asset locked by a teammate, SafeSave instantly fires a Toast Notification.

    Message: "LOCKED by Teammate: [Username]"

    This prevents you from working on a file you cannot save.