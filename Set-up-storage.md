## How to read this page

As I went back over it, it was kind of a mess. It will continue to be a mess, but at least a stylized mess:

`commands and script bodies will look like this`

> My internal monologue will look like this. What's in here may or may not be important; it's probably me being distracted.

That ought to be enough to get on with.

## storage background

Disks:

* fast device (fast SSD, expensive per byte)
* slow device (raid6 array, less expensive per byte)

Let's use the raid array as the boot drive, and the SSD for /home.

> The raid array has a dedicated controller with a write cache. It's actually pretty fast. I'm using RAID6 with 8 drives, so I get 6 data drives. Unfortunately, I don't think I'll be able to get a reasonable power of 2 for raid stripe size with 6 data drives, and I don't feel like setting aside 2 hot spares just to be able to get a power of 2, and I don't have room to add 2 more drives to get to 8 data drives.

> Without a power-of-2 raid stripe size, we're going to have some misalignments between raid stripes, partition placement, filesystem data structure arrangement. We'll probably have to live with that. (Edit: well, we didn't. Because parted forced us to work through it in detail.)

Wipe old array:

`ctrl slot=2 ld 1 delete`

Set up new array:

> What happens if we use a stripsize of 8KiB? The array will take longer to initialize, but how long, I wonder? That'll be 6*8KiB, or 48KiB per stripe. Let's find out how long it will take; the biggest risk is that the array will take to long to rebuild before it has too many drive failures too quickly.

`ctrl slot=2 create type=ld raid=6 drives=all stripsize=8 parityinitializationmethod=rapid`

> (0.61% complete, wait 60s, then...1.00%, so, 0.39% per minute, so project a total time for _rapid_ initialization at 256s, or...four and a half hours. That's not awful. And I can force prioritized array rebuilding if it comes to it. I think it's fine.)

So, that completed. Now let's look at the partitioning table. Because the raid is fully managed inside the controller, we ought to be able to use it as a boot drive.

> Hm. I hope. I'm not sure whether or not it will expose itself as an EFI device. Let's assume it will, for the moment; we're documenting each command needed to reproduce the system, so if we get it wrong, it'll be easy to redo.

## Partitioning

So...partitioning. We'll be doing EFI boot, so GPT. We'll need an ESP partition, swap and root.

> Gentoo handbook suggests 256MB for ESP partition, so that's fine. Let's keep swap small, around 32GiB; the point is to have a buffer in case something runs away with RAM. And the rest for the root partition.

> We'll use the NVMe drive for /home, and use bind mounts from special directories on the RAID array if I don't want to fill up the NVMe with it; both raid and NVMe will be good for low-latency writes, but NVMe will be better for low-latency reads. So stuff like the "Downloads", "Documents", "Pictures", that kind of thing, can go to raid. My steam library? High-touch stuff like ~/.local, ~/.cache, ~/.config and other dotfiles? NVMe.

### RAID (ESP, root, swap)

> Why can't I get parted to be happy with my partition alignments? Aha! It's reading /sys/block/sda/queue/optimal_io_size, which contains 49152, which works out to 48KiB...our RAID stripe size. No wonder! It's an odd size, and we knew it would be. But OK. We'll pad space between partitions so each partition starts at a multiple of 48KiB. That will help.

> Calculating this by hand is a PITA. Let's write a script. Tomorrow.

> Ok. It's tomorrow. To be clear, I want to understand why, if parted is clever enough to know about my raid stripe size, it still uses a 512B logical sector size instead of the drive's 4096B physical sector size.

> It looks like parted uses the [uses the optimal_io_size alright](https://git.savannah.gnu.org/gitweb/?p=parted.git;a=blob;f=libparted/arch/linux.c;hb=8f37b28825933af9bbbac7f00cc7e23f916c7018#l3302), and it [uses BLKSSZGET to get the sector size](https://git.savannah.gnu.org/gitweb/?p=parted.git;a=blob;f=libparted/arch/linux.c;hb=8f37b28825933af9bbbac7f00cc7e23f916c7018#l770). But why does that come back as 512B instead of 4096B? It's an ioctl, so let's dip over to the kernel source. And there you have it; BLKSSZGET explicitly returns the [logical block size](https://github.com/torvalds/linux/blob/8374cfe647a1f360be3228b949dd6d753c55c19c/block/ioctl.c#L501). BLKPBSZGET is _right there next to it_, ready to return the physical block size, but parted isn't using using that. It looks like a patch to fix this was offered in 2012, but [nobody responded to it publicly](https://lists.gnu.org/archive/html/bug-parted/2012-10/msg00034.html). I tried writing an email asking for a followup, but the list software wants the reply to go to the original author, so I have no idea if there was a non-public conversation around why the patch was not taken up. :shrug: 

> Well, at least now I know why it's using 512 bytes as a sector size. And because this looks like a bug in software, it seems possible to me that the definition of "sector size" might change. (Though, at this point, it looks unlikely. There's all kinds of compatibility messes involved.) So let's do our calculations in bytes, then.

First, we'll come up with a padding number; if partition start points aren't a multiple of this, we'll have to pad out to a multiple.
```
PAD=$(($(cat /sys/block/sda/queue/optimal_io_size)))
pad_partition_start() {
  local unaligned_start=$1
  local padding=$((PAD - unaligned_start % PAD))
  echo $((unaligned_start+(padding<PAD ? padding : 0)))
}
```

Here's a more finished script, tested and working.

> Note, this script is six kinds of awful, and is not meant for untrusted input. If you like, you can use it for understanding, but it's got all kind of injection vulnerabilities in it, so use at your own risk! I'm _expecting_ to destroy data here, anyway, and no data accessible to this machine is important, which is the only reason I'm even writing it in such a sloppy way...

```
generate_parted_commands() {
  local blkdev=$1 ; shift;
  PAD=$(cat /sys/block/$(basename -- "${blkdev}")/queue/optimal_io_size)
  part_start=${PAD}
  pad_partition_start() {
    local unaligned_start=$1
    local padding=$((PAD - unaligned_start % PAD))
    echo $((unaligned_start+(padding<PAD ? padding : 0)))
  }
  for part_size do
    shift
    [ "$part_size" = "-inf" ] && continue
    set -- "$0" "$part_size"
    echo "parted ${blkdev} mkpart primary ${part_start}B" "$((part_start+part_size))B"
    next_start_unaligned=$((1+part_start+part_size))
    part_start=$(pad_partition_start ${next_start_unaligned})
  done
  echo "# next partition starts at ${part_start}B"
}
```


We'll have to add partition types, rather than just copy/paste the parted commands. I'm not going to clean this up further right now.

Results:
```
# generate_parted_commands /dev/sda $((256*1024*1024)) $((32*1024*1024*1024))
parted /dev/sda mkpart primary 49152B 268484608B
parted /dev/sda mkpart primary 268517376B 34628255744B
# next partition starts at 34628272128B
gentoo ~ # parted /dev/sda mkpart primary fat32 49152B 268484608B
Information: You may need to update /etc/fstab.

gentoo ~ # parted /dev/sda set 1 esp on                                   
Information: You may need to update /etc/fstab.

gentoo ~ # parted /dev/sda mkpart primary linux-swap 268517376B 34628255744B         
Information: You may need to update /etc/fstab.
```

> I had to set part_start to PAD, as otherwise I got errors like "Warning: You requested a partition from 0.00B to 268MB (sectors 0..524288)". I'm guessing that's the GPT label at the start of the disk.

Finally, the root partition, filling the disk:

```
parted /dev/sda -- mkpart primary ext4 34628272128B -34s
```

The GPT scheme requires the last 34 sectors for the second copy of the partition table, hence `-34s` as the partition end.

### NVMe (home)

Mostly, we're going to dedicate the NVMe drive to /home. So its partition layout should be easier.

The script I wrote above should generate reasonable values, since optimal_io_size will be read from the relevant sysfs entry.

Except it fails, since the NVMe drive doesn't provide optimal_io_size:

```
# for f in $(find /sys/block/nvme0n1/queue/ -type f | sort) ; do echo "${f}" "$(cat $f)" ; done |  column -t --table-columns "file,contents"
file                                             contents                           
/sys/block/nvme0n1/queue/add_random              0                                  
/sys/block/nvme0n1/queue/chunk_sectors           0                                  
/sys/block/nvme0n1/queue/dax                     0                                  
/sys/block/nvme0n1/queue/discard_granularity     512                                
/sys/block/nvme0n1/queue/discard_max_bytes       2199023255040                      
/sys/block/nvme0n1/queue/discard_max_hw_bytes    2199023255040                      
/sys/block/nvme0n1/queue/discard_zeroes_data     0                                  
/sys/block/nvme0n1/queue/fua                     1                                  
/sys/block/nvme0n1/queue/hw_sector_size          512                                
/sys/block/nvme0n1/queue/io_poll                 0                                  
/sys/block/nvme0n1/queue/io_poll_delay           -1                                 
/sys/block/nvme0n1/queue/io_timeout              30000                              
/sys/block/nvme0n1/queue/iostats                 1                                  
/sys/block/nvme0n1/queue/logical_block_size      512                                
/sys/block/nvme0n1/queue/max_discard_segments    256                                
/sys/block/nvme0n1/queue/max_hw_sectors_kb       512                                
/sys/block/nvme0n1/queue/max_integrity_segments  0                                  
/sys/block/nvme0n1/queue/max_sectors_kb          512                                
/sys/block/nvme0n1/queue/max_segment_size        4294967295                         
/sys/block/nvme0n1/queue/max_segments            127                                
/sys/block/nvme0n1/queue/minimum_io_size         512                                
/sys/block/nvme0n1/queue/nomerges                0                                  
/sys/block/nvme0n1/queue/nr_requests             1023                               
/sys/block/nvme0n1/queue/nr_zones                0                                  
/sys/block/nvme0n1/queue/optimal_io_size         0                                  
/sys/block/nvme0n1/queue/physical_block_size     512                                
/sys/block/nvme0n1/queue/read_ahead_kb           128                                
/sys/block/nvme0n1/queue/rotational              0                                  
/sys/block/nvme0n1/queue/rq_affinity             1                                  
/sys/block/nvme0n1/queue/scheduler               [none]         mq-deadline  kyber  bfq
/sys/block/nvme0n1/queue/stable_writes           0                                  
/sys/block/nvme0n1/queue/virt_boundary_mask      4095                               
/sys/block/nvme0n1/queue/wbt_lat_usec            2000                               
/sys/block/nvme0n1/queue/write_cache             write          back                
/sys/block/nvme0n1/queue/write_same_max_bytes    0                                  
/sys/block/nvme0n1/queue/write_zeroes_max_bytes  0                                  
/sys/block/nvme0n1/queue/zone_append_max_bytes   0                                  
/sys/block/nvme0n1/queue/zone_write_granularity  0                                  
/sys/block/nvme0n1/queue/zoned                   none
```

That's annoying. Ah well. Maybe the drive's internal details don't actually conform to assumptions about that kind of thing.

So we'll let parted use defaults, more or less.

```
# parted /dev/nvme0n1 -- mkpart parimary ext4 34s -34s
Warning: The resulting partition is not properly aligned for best performance: 34s % 2048s != 0s
Ignore/Cancel? n                                                          
parted: invalid token: n
Ignore/Cancel? cancel
```

OK, what now? Why does it want the partitions aligned on 2048-sector (1MiB) boundaries? Where is it even calculating that? Ah, it [falls through](https://git.savannah.gnu.org/gitweb/?p=parted.git;a=blob;f=libparted/arch/linux.c;hb=8f37b28825933af9bbbac7f00cc7e23f916c7018#l3298) to [a default](https://git.savannah.gnu.org/gitweb/?p=parted.git;a=blob;f=include/parted/parted.in.h;hb=8f37b28825933af9bbbac7f00cc7e23f916c7018).

So we have to start at 1MiB for the SSD, even though we were able to start at about 48KiB on the RAID array.

```
# parted /dev/nvme0n1 -- mkpart parimary ext4 1MiB -34s
Information: You may need to update /etc/fstab.
```



## Filesystems

> This feels like it's going to be hard; the Gentoo handbook isn't very streamlined or clear WRT using systemd with EFI boot on initial setup, and I feel like I'm going to have to take multiple stabs at this. When I realized that, I decided to start taking notes on how to set this all up again.

### swap

Swap's easy. Get that out of the way.

`mkswap /dev/sda2`

### root fs

Now for the root filesystem. What are our arguments?

`-b 4096` block-size.

We need to know the block size for later arguments, so we'll be explicit and set it to the physical block size of our underlying disk.

`-E stride=2,stripe-width=12`

`stride` is our raid stripe width. Earlier, when setting up the array, this was called "strip width", and we selected 8KiB. Divide that by 4096 bytes per filesystem block, we get 2, so `stride=2`. We have 6 data disks in the array, so 2*6 is 12, so `strip-width=12`. Put another way, our we know our raid stripe size is 48KiB (see the optimal_io_size and the discussion of padding for the partition layout above.), and 48KiB/4KiB=12, so, again, `stripe-width=12`.

We know the RAID controller doesn't support `discard`, so we leave that out.

`-L root_fs`

Give the filesystem a label we can use later for mounting.

`-O sparse_super`

`sparse_super` will save us a lot of space.

`-t ext4`

### ESP

As long as the partition is set up correctly, it looks like this is pretty easy.

To see that the partition is correct, check that it has the right file system and flags:

```
# parted /dev/sda print
Model: HP LOGICAL VOLUME (scsi)
Disk /dev/sda: 24.0TB
Sector size (logical/physical): 512B/4096B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system     Name     Flags
 1      49.2kB  268MB   268MB   fat32           primary  boot, esp
 2      269MB   34.6GB  34.4GB  linux-swap(v1)  primary  swap
 3      34.6GB  24.0TB  24.0TB  ext4            primary
```

Then we just wan to set a volume name, and ensure it comes in as FAT32.

```
# mkfs.vfat -F 32 -l EFI_FS /dev/sda1
```

### home

This one's straightforward; no fancy raid alignment concerns, and we don't know anything meaningful about the SSD to be able to optimize for it.

```
# mkfs.ext4 -L home_fs -O sparse_super -t ext4 /dev/nvme0n1p1 
```

## Mounting

```
gentoo ~ # mkdir --parents /mnt/gentoo
gentoo ~ # mount /dev/sda3 /mnt/gentoo/
```