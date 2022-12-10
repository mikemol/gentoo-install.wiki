Disks:

* fast device (fast SSD, expensive per byte)
* slow device (raid6 array, less expensive per byte)

Let's use the raid array as the boot drive, and the SSD for /home.

The raid array has a dedicated controller with a write cache. It's actually pretty fast. I'm using RAID6 with 8 drives, so I get 6 data drives. Unfortunately, I don't think I'll be able to get a reasonable power of 2 for raid stripe size with 6 data drives, and I don't feel like setting aside 2 hot spares just to be able to get a power of 2, and I don't have room to add 2 more drives to get to 8 data drives.

Without a power-of-2 raid stripe size, we're going to have some misalignments between raid stripes, partition placement, filesystem data structure arrangement. We'll have to live with that.

Wipe old array:

`ctrl slot=2 ld 1 delete`

Set up new array:

(What happens if we use a stripsize of 8KiB? The array will take longer to initialize, but how long, I wonder? That'll be 6*8KiB, or 48KiB per stripe. Let's find out how long it will take; the biggest risk is that the array will take to long to rebuild before it has too many drive failures too quickly.)

`ctrl slot=2 create type=ld raid=6 drives=all stripsize=8 parityinitializationmethod=rapid`

(0.61% complete, wait 60s, then...1.00%, so, 0.39% per minute, so project a total time for _rapid_ initialization at 256s, or...four and a half hours. That's not awful. And I can force prioritized array rebuilding if it comes to it. I think it's fine.)