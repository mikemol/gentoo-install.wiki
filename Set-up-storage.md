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

So, that completed. Now let's look at the partitioning table. Because the raid is fully managed inside the controller, we ought to be able to use it as a boot drive.

Hm. I hope. I'm not sure whether or not it will expose itself as an EFI device. Let's assume it will, for the moment; we're documenting each command needed to reproduce the system, so if we get it wrong, it'll be easy to redo.

So...partitioning. We'll be doing EFI boot, so GPT. We'll need an ESP partition, swap and root.

Gentoo handbook suggests 256MB for ESP partition, so that's fine. Let's keep swap small, around 32GiB; the point is to have a buffer in case something runs away with RAM. And the rest for the root partition.

We'll use the NVMe drive for /home, and use bind mounts from special directories on the RAID array if I don't want to fill up the NVMe with it; both raid and NVMe will be good for low-latency writes, but NVMe will be better for low-latency reads. So stuff like the "Downloads", "Documents", "Pictures", that kind of thing, can go to raid. My steam library? High-touch stuff like ~/.local, ~/.cache, ~/.config and other dotfiles? NVMe.

Why can't I get parted to be happy with my partition alignments? Aha! It's reading /sys/block/sda/queue/optimal_io_size, which contains 49152, which works out to 48KiB...our RAID stripe size. No wonder! It's an odd size, and we knew it would be. But OK. We'll pad space between partitions so each partition starts at a multiple of 48KiB. That will help.

Calculating this is a PITA to calculate them. Let's write a script. Tomorrow.

