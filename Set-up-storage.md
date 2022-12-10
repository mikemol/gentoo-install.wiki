Disks:

* fast device (fast SSD, expensive per byte)
* slow device (raid6 array, less expensive per byte)

Let's use the raid array as the boot drive, and the SSD for /home.

The raid array has a dedicated controller with a write cache. It's actually pretty fast. I'm using RAID6 with 8 drives, so I get 6 data drives. Unfortunately, I don't think I'll be able to get a reasonable power of 2 for raid stripe size with 6 data drives, and I don't feel like setting aside 2 hot spares just to be able to get a power of 2, and I don't have room to add 2 more drives to get to 8 data drives.

Without a power-of-2 raid stripe size, we're going to have some misalignments between raid stripes, partition placement, filesystem data structure arrangement. We'll have to live with that.