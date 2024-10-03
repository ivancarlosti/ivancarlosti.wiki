How to use Windows Server 2025 as Microsoft Desktop:

Install Microsoft Store and some related components on PowerShell terminal:

```
winget install 9WZDNCRFJBMP --accept-source-agreements --accept-package-agreements
winget install 9P5Z076K079H --accept-source-agreements --accept-package-agreements
winget install 9PMMSR1CGPWG --accept-source-agreements --accept-package-agreements
winget install 9NRX63209R7B --accept-source-agreements --accept-package-agreements
winget install 9N95Q1ZZPMH4 --accept-source-agreements --accept-package-agreements
winget install 9MZ95KL8MR0L --accept-source-agreements --accept-package-agreements
winget install 9N4D0MSMP0PT --accept-source-agreements --accept-package-agreements
winget install 9NZKPSTSNW4P --accept-source-agreements --accept-package-agreements
winget install 9WZDNCRD1HKW --accept-source-agreements --accept-package-agreements
winget install 9NKNC0LD5NN6 --accept-source-agreements --accept-package-agreements
winget install 9MWPM2CQNLHN --accept-source-agreements --accept-package-agreements
winget install 9NBLGGH4NNS1 --accept-source-agreements --accept-package-agreements
winget install 9MSMLRH6LZF3 --accept-source-agreements --accept-package-agreements
winget install 9NCTDW2W1BH8 --accept-source-agreements --accept-package-agreements
winget install 9WZDNCRFJ3PT --accept-source-agreements --accept-package-agreements
winget install 9WZDNCRFJBH4 --accept-source-agreements --accept-package-agreements
winget install 9P7BP5VNWKX5 --accept-source-agreements --accept-package-agreements
```

Issues:

* Intel® Driver & Support Assistant (Intel® DSA) do not run properly
* You can get some trouble finding drivers

Processes:

* If the trial key does not work you can try to run [KSM38](https://github.com/massgravel/Microsoft-Activation-Scripts)
* BitLocker can only be installed adding the proper server feature "BitLocker Drive Encryptation" on Server Manager 