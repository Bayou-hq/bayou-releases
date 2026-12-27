# Check a download

Every release comes with a `SHA256SUMS` file that lists the fingerprint of each installer. If the fingerprint of your file matches, the file is exactly the one we published.

**macOS or Linux**

```sh
shasum -a 256 Bayou-mac-arm64.dmg
```

**Windows (PowerShell)**

```powershell
Get-FileHash .\Bayou-windows-x64.exe -Algorithm SHA256
```

Compare the result with the line for the same file in [SHA256SUMS](https://github.com/Bayou-hq/bayou-releases/releases/latest/download/SHA256SUMS).
