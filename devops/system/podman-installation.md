# Podman 

## Author: Mohamed Jawahar Hussain

## Podman Installation


Login as root user.
Execute the following command:

```cmd
yum install -y podman
```
Run the following command to ensure podman do not stop running when user logs out. This needs to be executed for every user.

```cmd
sudo loginctl enable-linger $USER
```

Check status:

```cmd
loginctl show-user $USER --property=Linger
```
