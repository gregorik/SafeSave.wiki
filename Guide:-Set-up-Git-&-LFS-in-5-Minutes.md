# Guide: Setup Git & LFS
Set up Git for Unreal Engine 5 (In 5 Minutes)

Stop emailing zip files.
This guide sets up a robust Git workflow with LFS (Large File Storage) support, which is required for binary assets like .uasset and .umap.
Step 1: Install GitHub Desktop

Download and install [GitHub Desktop](https://www.google.com/url?sa=E&q=https%3A%2F%2Fdesktop.github.com%2F). It provides a visual interface for Git management.
Step 2: Create the Repo

    In GitHub Desktop: File > New Repository.

    Name: MyGame

    Local Path: Choose a folder (e.g., D:/Projects/).

    Git Ignore: Select UnrealEngine. (Crucial step!)

    Click Create Repository.

Step 3: Enable LFS (Large File Storage)

    Repository > Show in Explorer.

    Create a file named .gitattributes.

    Paste this configuration into it:
    code Text

        
    *.uasset filter=lfs diff=lfs merge=lfs -text
    *.umap filter=lfs diff=lfs merge=lfs -text
    *.upk filter=lfs diff=lfs merge=lfs -text
    *.fbx filter=lfs diff=lfs merge=lfs -text
    *.png filter=lfs diff=lfs merge=lfs -text

      

    Commit this file in GitHub Desktop: "Setup LFS".

    Publish Repository.

Step 4: Move Project & Connect

    Move your .uproject and Content folder into this new repository folder.

    Open Unreal Engine.

    Source Control (Bottom Right) -> Connect.

    Select Git (Beta).

You are now ready to use SafeSave.