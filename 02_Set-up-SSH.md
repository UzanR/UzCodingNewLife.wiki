# Generating a new SSH key
## Gen SSH key
$ ssh-keygen -t rsa -b 4096 -C "chienbkr89@gmail.com"

## Add SSH key to ssh-agent
### Open Powershell
Set-Service ssh-agent -StartupType Manual

$ sc config ssh-agent start=auto

$ sc start ssh-agent
### Add SSH private key to the ssh-agent
$ ssh-add ~./.ssh/id_rsa

## Add the SSH key to your GitHub account
### Copy the SSH key to clipboard
$ clip < ~/.ssh/id_rsa.pub

### Account -> Settings -> SSH and GPG keys -> Add SSH Key

## Change a remote's URL
$ git remote -v

$ git remote set-url origin https://hostname/USERNAME/REPOSITORY.git

## Change config file
~/.ssh/config  
<pre>
Host github  
  HostName github.com  
  IdentityFile ~/.ssh/id_rsa  
  User git  
</pre>

