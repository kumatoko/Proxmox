## Quicker uploads of .iso files

If you have a bunch of .iso files you want to upload to your Proxmox server, this is a much faster way to do it than uploading them one by one in the web interface. 


To start off, put all .iso images on a USB drive

Plug in the USB to your Proxmox box. I had to connect it though USB A as it wasn't recognizing it through USB C. 
Head back over to your machine running the web interface. Go to your pxmx shell. (You can also do this on the proxmox box itself if you have a keyboard and monitor setup.)
<br />Run the command:
<br />
```
fdisk -l
```
You should see the drive on the bottom, usually under something like /dev/sdb. Mine was under /dev/sdc 
<img width="1196" height="710" alt="Screenshot 2026-03-01 at 9 19 36 AM" src="https://github.com/user-attachments/assets/bc7fa2fa-ea01-4c10-a48b-def97f62adae" /> 
<br />



Create a mount point with:

```
mkdir /mnt/T5
```
Use whatever you want in place of T5. I used T5 since I was connecting a Smasung T5 SSD.
  
<br />
Now, mount the drive to your mount point with:

```
mount /dev/sdb /mnt/T5
```
If you noticed the screenshot uses /dev/sdc3, it's because my SSD is partitioned. You may or may not need to use that.
<br />
Navigate to the mount point:
```
cd /mnt/T5
```

Let’s do an ls to make sure were in the right spot, and to have a list of our iso files:
```
ls
```
<img width="609" height="115" alt="Screenshot 2026-03-01 at 9 23 42 AM" src="https://github.com/user-attachments/assets/b096399e-649c-44ff-a1c0-de9082540107" />

<br />
You should see a list of your .iso files. In my case, I only have 1. 

Now you can copy the iso files from the USB drive straight to the folder containing the iso files on your Proxmox server with:
```
cp Windows11Enterprise.iso /var/lib/vz/template/iso
```

Replace the .iso filename with whatever you’re copying over. It will look like nothing is happening, this is great. Just wait.
<br />
After your command prompt reappears, copy the rest of your files. When you’re done, check to make sure everything has copied.
```
ls /var/lib/vz/template/iso
```
<br />
<img width="799" height="124" alt="Screenshot 2026-03-01 at 9 26 05 AM" src="https://github.com/user-attachments/assets/140d971e-2c04-4745-a806-f4a1766a0a98" />
<br />
You should see all your files here. You can also go to the GUI interface and check there under your local(pxmx) under Datacenter > pxmx.
<br />
<img width="1493" height="407" alt="Screenshot 2026-03-01 at 9 04 10 AM" src="https://github.com/user-attachments/assets/4ffbe385-2a26-48b6-af9d-ed349fa310a2" />
<br />

To unmount, use:
```
umount /dev/sdb
```

Use the location your USB is mounted to.

From here you can Create your VM machines as normal.
