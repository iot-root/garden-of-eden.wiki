Good find from community member:
https://pixelfriedhof.com/en/remote-backup-your-raspberry-pi-with-ssh-via-terminal/

`ssh username@<hostname> "sudo dd if=/dev/mmcblk0 bs=1M | gzip -" | dd of=~/Desktop/backup_2017-11-14.gz`

> Note: this will take a long time...

