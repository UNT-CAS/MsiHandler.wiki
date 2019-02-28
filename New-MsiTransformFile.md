# Example

```powershell
$newMsiTransformFile = @{
    MsiPath = 'dev\TestMSIs\7z1900-x64.msi'
    MstPath = 'dev\test.mst'
    Replacements = @(
        @{
            Property = 'ALLUSERS'
            Value = '0'
        },
        @{
            Property = 'MSIRMSHUTDOWN'
            Value = '0'
        }
    )
    Additions = @(
        @{
            Property = 'SOMETHINGTOADD'
            Value = 'ValueToAdd'
        },
        @{
            Property = 'SOMETHINGELSETOADD'
            Value = 'ValueToAdd'
        }
    )
}

New-MsiTransformFile @newMsiTransformFile
```

# Notes

- Code adapted from [@StuJ](https://github.com/StuJ)'s [Generating an MSI Transform file from PowerShell](https://social.technet.microsoft.com/Forums/windowsserver/en-US/f98802d4-ba8d-4251-9560-dd1a3ea01c97/generating-an-msi-transform-file-from-powershell?forum=winserverpowershell).