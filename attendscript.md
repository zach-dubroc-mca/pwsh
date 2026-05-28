
plaintext names
```powershell
$names = [regex]::Matches((Get-Clipboard), 'role="listitem"\s+aria-label="([^"]+)"') | ForEach-Object { $_.Groups[1].Value } | Select-Object -Unique; echo $names; $names | set-clipboard
```

names + timestamp
```powershell
$names = [regex]::Matches((Get-Clipboard), 'role="listitem"\s+aria-label="([^"]+)"') |
    ForEach-Object { $_.Groups[1].Value } |
    Select-Object -Unique; echo $(get-date -format "yyyy-MM-dd HH:mm:ss"; $names); $(get-date -format "yyyy-MM-dd HH:mm:ss"; $names) | Set-Clipboard
```

markdown table names
```powershell
$names = [regex]::Matches((Get-Clipboard), 'role="listitem"\s+aria-label="([^"]+)"') | ForEach-Object { $_.Groups[1].Value } | Select-Object -Unique; $table = @("| Name |", "| :--- |") + ($names | ForEach-Object { "| $_ |" }); $table | Set-Clipboard; $table
```




