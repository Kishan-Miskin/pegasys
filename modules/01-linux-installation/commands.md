# Module 1
## Hostname
$hostnamectl (Prints block of info: static hostname, icon name, chassis type, OS, Kenel version, architecture)

$sudo hostnamectl set-hostnamectl pegasys 
(
sudo: superuser privileges
hostnamectl : the systemd tool for querying/setting hostanem-related settings
set-hostname : teh subcommand that actually write teh new value
pegasys : The name itself it can be chnaged according to your intrest
)

## Timezone
$timedatectl

## Admin User / sudo 
$whoami
$groups (Should be in wheel group)

##SSh
$sudo systemctl status sshd
$sudo systemctl start sshd
$sudo systemctl enable sshd
$sudo systemctl status sshd

