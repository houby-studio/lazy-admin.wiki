# Supported PowerShell version

- Latest PowerShell Core
- Windows PowerShell 5.1

# Supported OS

- Windows 10 64-bit

# Locale

Application uses UTF-8 encoding and expects to get UTF-8 encoding when communicating with other programs, especially PowerShell. This can complicate things a bit on Windows machines with different locale than English.  
If you encounter encoding problem and PowerShell commands return unsupported symbols �, you need to enable **Beta: Use Unicode UTF-8 for worldwide language support**, which can be found under Control Panel and Region settings, or you can set it via PowerShell script (reboot required)

```
function Set-SystemLocaleOverride ([bool]$UTF8)
{
    if ($UTF8)
    {
        $CodePageProperties=@{
            ACP=65001
            MACCP=65001
            OEMCP=65001
        }
    }
    else
    {
        $TextInfo=(Get-WinSystemLocale).TextInfo
        $CodePageProperties=@{
            ACP=$TextInfo.ANSICodePage
            MACCP=$TextInfo.MacCodePage
            OEMCP=$TextInfo.OEMCodePage
        }
    }

    foreach ($Item in $CodePageProperties.Keys)
    {
        [void](New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Nls\CodePage -Name $Item -PropertyType String -Value $CodePageProperties[$Item] -Force)
    }
}
```