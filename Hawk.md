Hawk is a module used to dump a ton of information out of O365 for forensics analysis.  Below is a simple example on how to use it.

# Sets PSGallery as a trusted repo, only need to run once
Set-PSRepository -Name PSGallery

# Installs HAW module, only needs to run once
Install-Module Hawk

# Import the modules we use
Import-Module Hawk
Import-Module MSOnline

# Create a connection to MS
$UserCredential = Get-Credential
$Session = New-PSSession -ConfigurationName Microsoft.Exchange -ConnectionUri https://outlook.office365.com/powershell-liveid/ -Credential $UserCredential -Authentication Basic -AllowRedirection
Import-PSSession $Session -DisableNameChecking

# Test if we have any valid mailboxes
Get-Mailbox


# Run Hawk tool.  (No idea what to do after this point)
Start-HawkTenantInvestigation


# Clean up our session
Remove-PSSession $Session