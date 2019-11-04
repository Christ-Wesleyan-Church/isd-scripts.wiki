Instructions for setting up ISD Scripts on Azure Cloud-Shell instances.

### Clone repository and setup profile
(you can copy and paste the following)

```bash
cd $env:HOME/clouddrive
git clone https://github.com/Christ-Wesleyan-Church/isd-scripts.git
mkdir -p $env:HOME/.config/PowerShell/
ln -s $env:HOME/clouddrive/isd-scripts/PowerShell/CloudShell/profile.ps1 $env:HOME/.config/PowerShell/profile.ps1
touch $env:HOME/clouddrive/isd-scripts/PowerShell/CloudShell/.env
```

### Setup your .env file
The .env file contains environment-specific configuration. It needs to be dropped into `$env:HOME/clouddrive/isd_scripts/PowerShell/CloudShell`. The information contained therein is not public, so you'll probably want to get a copy from someone who already has it. 😉