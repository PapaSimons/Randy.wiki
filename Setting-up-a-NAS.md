**Notes:**

The account used is an authenticated account with RO privileges on the target NAS share.

Reference variables, adjust to suit your environment:
Local mount path is /mnt/Music
Library //ajaxnas02/Musid_Dev

## Instructions

Make the mount directory:

`sudo mkdir /mnt/Music`

Software:

`sudo apt-get install samba-common smbclient samba-common-bin smbclient cifs-utils`

Test:

`sudo mount -t cifs //ajaxnas02/Music_Dev /mnt/Music -o user=username,pass=SomeSecretPassword`

Check:
username@randy:~ $ `df -h |grep Music`
//ajaxnas02/Music_Dev 14T 9.8T 3.6T 74% /mnt/Music

If all good:

`sudo umount /mnt/Music`

Automate to mount on boot:

Create a credentials file to input for fstab and add two lines:
```
vi ~/.smbcredentials
//add lines
username=readOnlyUsernaneOnNAS
password=SomeSecretPassword
```

Protect:

`chmod 600 ~/.smbcredentials`

Edit fstab and add the mount info to the end of the file:
```
sudo cp /etc/fstab ~/fstab.orig
sudo vi /etc/fstab
```

# SMB mount for Music library:
//ajaxnas02/Music_Dev /mnt/Music cifs credentials=/home/username/.smbcredentials 0 0


Test:

`sudo mount -a`

username@randy:~ $ `df -h |grep Music`
//ajaxnas02/Music_Dev 14T 9.8T 3.6T 74% /mnt/Music

If your all good... test that the mount comes back after a reboot:

`sudo shutdown -r now`

username@randy:~ $ `df -h |grep Music`
//ajaxnas02/Music_Dev 14T 9.8T 3.6T 74% /mnt/Music


Once your done and if your paranoid about security, clear history:

username@randy:~ $ `history |grep pass`
`12 mount -t cifs user=username,pass=SomeSecretPassword //ajaxnas02/Music_Dev /mnt/Music`
`15 sudo mount -t cifs //ajaxnas02/Music_Dev /mnt/Music -o user=username,pass=SomeSecretPassword`
`195 history |grep pass`

username@randy:~ $`history -d 12 && history -d 15`

P.S. You may want to check that versions of SMB supported on the NAS share.
Diagnostics > Services > SMB/CIFS for protocol errors and also Under SMB/CIFS > Settings > Advanced Settings check the SMB3 and clear text stuff.[/I][/I]