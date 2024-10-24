Powershell:

```
# Close Outlook, Teams, and OneDrive
$appsToClose = @("OUTLOOK", "Teams", "OneDrive")

foreach ($app in $appsToClose) {
    Get-Process -Name $app -ErrorAction SilentlyContinue | Stop-Process -Force
}

# Remove Azure Active Directory (AAD) Broker Plugin
Get-ItemProperty -Path "C:\Users\*\AppData\Local\Packages" | ForEach-Object { 
    Remove-Item -Path "$_\Microsoft.AAD.BrokerPlugin*" -Recurse -Force | Out-Null 
}

# Clean up Microsoft OneAuth accounts and blobs folders
$oneAuthAccountsPath = "$env:LocalAppData\Microsoft\OneAuth\accounts"
$oneAuthBlobsPath = "$env:LocalAppData\Microsoft\OneAuth\blobs"

if (Test-Path -Path $oneAuthAccountsPath) {
    Remove-Item -Path "$oneAuthAccountsPath\*" -Recurse -Force | Out-Null
}

if (Test-Path -Path $oneAuthBlobsPath) {
    Remove-Item -Path "$oneAuthBlobsPath\*" -Recurse -Force | Out-Null
}

# Clean up Teams cache
$teamsCachePath = "$env:APPDATA\Microsoft\Teams"
if (Test-Path -Path $teamsCachePath) {
    Remove-Item -Path "$teamsCachePath\*" -Recurse -Force | Out-Null
}

# Clean up Office credentials
$officeCreds = Get-WmiObject -Class Win32_ComputerSystem | Select-Object -ExpandProperty UserName
Remove-Item -Path "HKCU:\Software\Microsoft\Office\16.0\Common\Identity\Identities\$officeCreds" -Recurse -Force | Out-Null

# Clean up OneDrive cached credentials
$oneDriveSettingsPath = "$env:LocalAppData\Microsoft\OneDrive\settings"
if (Test-Path -Path $oneDriveSettingsPath) {
    Remove-Item -Path "$oneDriveSettingsPath\PreSignInSettingsConfig.json" -Recurse -Force | Out-Null
}

# Clean up Olk folder
$olkPath = "$env:LocalAppData\Microsoft\Olk"
if (Test-Path -Path $olkPath) {
    Remove-Item -Path "$olkPath\*" -Recurse -Force | Out-Null
}

# Notify user
Write-Output "Work accounts, OneAuth, Office, OneDrive, Teams cache, and Olk folder have been cleaned. Please restart your computer."
```