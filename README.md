# The Enabler

A Windows desktop interface for inspecting and changing features on the running Windows installation. Run the application as administrator to query Windows optional features and make changes. Search and filters can narrow the grid; refresh rereads the system.

At every launch, you must acknowledge the experimental-feature warning before continuing. The acknowledgement is not saved; choose **Exit** or close the warning to quit.

Use the **Dark mode** toggle at the top right of the main window to switch between Fluent light and dark themes. The selection is saved per user in `%LOCALAPPDATA%\TheEnabler\Theme.txt` and restored at startup, including for the warning window. Light mode is used when no selection has been saved.

## Optional features

The optional-feature list comes from the online Windows Foundation package through the Windows DISM PowerShell module. Descriptions are supplied by Windows when available; missing descriptions and individual detail-query failures are identified in the grid. Pending and other indeterminate states cannot be toggled. Enabling or disabling a feature can affect dependencies, require installation files, or require a restart. The app does not automatically restart the computer. Windows capabilities and features in other servicing packages are not included.

## Experimental configurations

To list experimental feature configurations, select a locally installed `ViVeTool.exe` using **Choose ViVeTool**, or place it alongside the application. The selected executable path is saved per user in `%LOCALAPPDATA%\TheEnabler\ViVeToolPath.txt` and restored at startup. If the saved executable is unavailable, the app warns you and uses the executable alongside the app if present; select ViVeTool again to update the saved path. Feature configurations are queried again rather than saved. The app does not download the tool. A compatible version supporting `/query`, `/enable`, `/disable` and `/reset` is required. The optional ViVeTool feature dictionary can provide names when installed with the tool.

At startup and when you select a tool, the app checks GitHub's API for the latest stable ViVeTool release and compares it with the selected executable's file version. You can also use **Check for updates** to retry. An older or unidentifiable version is reported alongside a link to the official releases page; choose the appropriate download for your system and select it in the app. No update is downloaded or installed automatically. This check requires internet access and contacts GitHub; if it fails, feature operations remain available.

ViVeTool exposes configurations from the runtime feature store, not a complete catalog of all Windows features. A configuration is not proof that a feature is hidden, available, or active, and Windows does not publish descriptions for most experimental IDs. An unknown/default state is shown in amber rather than assumed to be enabled or disabled. Use its switch to force it on, or **Force off** to force it off. Multiple configurations for one ID are represented by the highest runtime priority returned by ViVeTool.

Changes use a user-priority override in both runtime and boot stores. Higher-priority configurations can take precedence, changes may require a restart, and forcing experimental features can destabilize Windows. **Reset** removes only the user-priority override for the selected ID from both stores; it does not restore other priorities or necessarily make the feature disabled. Back up your system and understand the feature before changing it.
