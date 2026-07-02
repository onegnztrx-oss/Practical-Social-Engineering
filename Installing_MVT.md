## Setting up MVT (Mobile Verification Toolkit)
[MVT](https://github.com/mvt-project/mvt) is a forensic toolkit built by Amnesty International's Security Lab to help identify signs of infection on Android and iOS devices from targeted spyware such as Pegasus, Predator, or Reign. It compares data extracted from a phone (a backup, filesystem dump, or bug report) against a set of published indicators of compromise (IOCs) and known malicious traces. It does not require rooting or jailbreaking the phone.

### Requirements
 - Python 3.9+ and `pip`
 - `libusb` and `sqlite3` development headers (needed by some MVT dependencies)
 - For Android: `adb` (Android Debug Bridge) and, ideally, [AndroidQF](https://github.com/mvt-project/androidqf) to collect data from the device
 - For iOS: an unencrypted (or password-known) iTunes/Finder backup of the device, or a full filesystem dump from a jailbroken device

### Installing MVT
It's recommended to install MVT inside a Python virtual environment to keep its dependencies isolated:

```bash
python3 -m venv mvt-venv
source mvt-venv/bin/activate
pip install --upgrade pip
pip install mvt
```

Verify the install:

```bash
mvt-android version
mvt-ios version
```

This installs two separate command-line tools, `mvt-android` and `mvt-ios`.

### Downloading indicators of compromise
Before running a check, download the latest public STIX2 indicators (Pegasus, Predator, Cellebrite, and others tracked by the MVT project):

```bash
mvt-ios download-iocs
mvt-android download-iocs
```

### Checking an Android phone
1. Enable **USB debugging** on the device (Settings > About phone > tap Build number 7 times to unlock Developer options, then enable USB debugging).
2. Connect the phone via USB and collect data with AndroidQF (recommended, since MVT's live ADB check has been removed upstream):
   ```bash
   androidqf
   ```
3. Analyze the collected data:
   ```bash
   mvt-android check-androidqf --output ./results /path/to/androidqf-output
   ```
   Alternatively, analyze an Android backup or bug report:
   ```bash
   mvt-android check-backup --output ./results /path/to/backup.ab
   mvt-android check-bugreport --output ./results /path/to/bugreport.zip
   ```

### Checking an iOS phone
1. Create an **unencrypted** local backup with Finder (macOS) or iTunes (Windows), or set a known backup password and decrypt it with MVT first (`mvt-ios decrypt-backup`).
2. Analyze the backup:
   ```bash
   mvt-ios check-backup --output ./results /path/to/backup
   ```
   For a full filesystem dump (jailbroken device):
   ```bash
   mvt-ios check-fs --output ./results /path/to/dump
   ```

### Reviewing results
MVT writes JSON results and a `detected` folder (if any indicator matches) to the `--output` directory. Any file inside `detected/` warrants further manual investigation — a match against a known IOC does not automatically confirm infection, and a clean result does not guarantee the device is not compromised.

### References
 - [MVT documentation](https://docs.mvt.re/)
 - [MVT GitHub repository](https://github.com/mvt-project/mvt)
 - [Amnesty International Security Lab](https://www.amnesty.org/en/tech/)
