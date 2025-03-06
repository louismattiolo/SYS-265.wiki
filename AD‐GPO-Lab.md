## Creating an OU via PowerShell

`New-ADOrganizationalUnit -Name "[NAME OF OU TO CREATE]" -Path "DC=[FIRST NAME],DC=local"`

## Deleting an OU via PowerShell

`Remove-ADOrganizationalUnit -Identity "OU=[NAME OF OU TO DELETE],DC=[FIRST NAME],DC=local"`

## Moving Items to a new OU via PowerShell

`Get-ADComputer -Identity "[COMPUTER NAME]" | Move-ADObject -TargetPath "OU=[OU TO MOVE TO],DC=[FIRST NAME],DC=local"`

`Get-ADUser -Identity "[USER NAME]" | Move-ADObject -TargetPath "OU=[OU TO MOVE TO],DC=[FIRST NAME],DC=local"`

## Searching the Event Log using PowerShell

`Get-EventLog -LogName [NAME OF LOG LIST] -Source "[SOURCE]" -Message "*[SEARCH TERM]*" | Format-List *`


## Great Resources

[https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps](https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps)