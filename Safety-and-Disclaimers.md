# Safety and Disclaimers

⚠️ READ BEFORE USING ON PRODUCTION ASSETS

SafeSave is a User Interface (UI) Wrapper. It acts as a bridge between you and Unreal Engine’s native Source Control system. It does not modify, write, or corrupt binary files directly.
1. The "Messenger" Principle

SafeSave displays the status reported by your Source Control Provider (Git, Perforce). If your Git plugin reports a file is "Synced" when it is actually outdated (due to network lag), SafeSave will show Green. SafeSave is not responsible for data loss caused by incorrect status reporting from the underlying engine plugin.
2. Network Latency

The Blue Light (Update Available) polls every 3-5 seconds. It is possible for a teammate to push code in the split-second between polls. Always communicate with your team during high-traffic periods.
3. The Kill Switch

If you suspect SafeSave is interfering with your workflow:

    Go to Edit -> Plugins.

    Uncheck SafeSave.

    Restart.

    This cleanly removes all SafeSave code from memory. Your project data remains untouched.