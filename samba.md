# Samba configuration

`sudo apt install samba-common-bin`

`Called "net usershare info" but it failed: 'net usershare' returned error 255: mkdir failed on directory /var/run/samba/msg.lock: Permission denied`

`sudo mkdir -p /var/lib/samba/usershares/`