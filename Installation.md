# Installation

## Requirements

- Windows 10 or Windows 11, 64-bit
- [Microsoft .NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

The .NET SDK is not required.

## Install the portable release

1. Download the portable ZIP and `.sha256` file from the [latest official release](https://github.com/Tewl-hs/Kyros/releases/latest).
2. Run `Get-FileHash .\Kyros-v1.2.0-portable-win-x64.zip -Algorithm SHA256` in PowerShell and compare the result with the downloaded checksum for 1.2.0.
3. Extract the complete ZIP to a writable folder.
4. Run `Kyros.exe` from the extracted folder. Do not run it from inside the ZIP.

## Windows SmartScreen

Kyros is not currently code-signed, so Windows Defender SmartScreen may warn about or block it. Only bypass the warning for a package downloaded from the official Kyros release page.

If Windows marks the executable as blocked:

1. Right-click `Kyros.exe` and choose **Properties**.
2. Open the **General** tab.
3. Under **Security**, select **Unblock**.
4. Choose **Apply**, then **OK**.

If **Unblock** is not present, Windows has not marked that file as blocked.

Next: [[Getting Started]]
