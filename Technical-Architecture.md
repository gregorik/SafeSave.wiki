# Technical Architecture

Audience: Technical Directors & Systems Engineers.

SafeSave is built as a native C++ module (FModuleInterface) adhering to the Unreal Engine Source Control Abstraction Layer (ISourceControlProvider).
1. Performance Profiling

SafeSave does not use Tick() for its logic. It utilizes Slate Active Timers.

    Polling Rate: 1.0Hz (Variable).

    Main Thread Cost: < 0.05ms.

    Idle: Logic suspends when the Editor is not in focus.

2. Deep Scan Iterator

We use TObjectIterator<UPackage> to scan memory for Dirty States, ensuring we catch changes before they are written to disk.

    Filters: We aggressively cull /Engine/, /Script/, and World Partition _InstanceOf_ packages to prevent false positives from engine internals.

3. Threading Model

    UI: Main Thread (Slate).

    Network: Asynchronous (EConcurrency::Asynchronous).

    Blockage: SafeSave will never hang the Editor while waiting for a Git/Perforce response.

4. Direct API Hooks

SafeSave wraps standard Editor commands to ensure compatibility:

    FEditorFileUtils::SaveDirtyPackages()

    ISourceControlOperation::Create<FSync>()

    ISourceControlOperation::Create<FUpdateStatus>()

We do not implement custom merge binaries; we rely on the Engine's native FAssetMergeUtility.