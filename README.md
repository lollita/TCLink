**TC-Link WCX - Total Commander Plugin**

TC-Link WCX is a lightweight WCX plugin for Total Commander that turns `.tnk` files into folder shortcuts. It supports standard paths, environment variables, and WFX plugin paths.

Instead of launching another Total Commander instance or relying on an external helper executable, it sends a directory-change request directly to the running Total Commander window.

**Features:**
- Extremely small footprint - I've never seen a Total Commander plugin this small! (64-bit binary, 8.5 KB).
- Native WCX plugin.
- `.tnk` configuration files.
- Configurable target path.
- Left or right panel selection.
- Optional opening in a new tab.
- No external helper process.

**Optional temporary-file handling**

Total Commander's directory caching can prevent the panel from refreshing when the same `.tnk` file is opened repeatedly. Two workarounds are available:

- `UseTemp=1`: Copies the `.tnk` file to `%TEMP%` and redirects processing, providing a different file reference.
- `UseTemp=0`: Sets the `MS` file attribute to help trigger file change detection.

**Technical notes:**
- Uses the `WM_COPYDATA` directory-change protocol.
- Navigation only; archive creation and modification are not implemented.

**Examples:**

**VirtualPanel.tnk**
```
[TCLink]
Path=\\\Virtual Panel\
```
**OpenTemp.tnk**
```ini
[TCLink]
Path=%Temp%
Panel=L
NewTab=0
```
