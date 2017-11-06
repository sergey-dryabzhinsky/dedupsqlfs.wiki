# Welcome to the dedupsqlfs wiki!

Here is examples of how to use Dedup Sql FS.

## Prepare
1. Add your user to ```fuse``` group: ```sudo usermod -aG fuse YourUserName```.
2. Choose folders to store FS data and where it will be mounted. For example, ```sudo mkdir -p /var/lib/dedupsqlfuse/mybackup-for-ws1```, ```sudo mkdir -p /mnt/dedupsqlfs/mybackup-for-ws1```.
3. Set write permissions to your user to there folders: ```sudo chown YourUserName: /var/lib/dedupsqlfuse/mybackup-for-ws1``` and for mount point too.

## Mount FS

Run this:
```
mount.dedupsqlfs \
    --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
    -o noatime \
    --no-transaction \
    --nosync \
    --nogc-on-umount \
    --compress=zlib \
    --compression-level=fast \
    /mnt/dedupsqlfs/mybackup-for-ws1
```

## Copy data

Now you can copy you data into ```/mnt/dedupsqlfs/mybackup-for-ws1```.
RSync backups for example.

## Unmount FS

Because FS is not listed in ```/etc/fstab``` file you need to be root to unmount it: ```sudo umount /mnt/dedupsqlfs/mybackup-for-ws1```.
It can take awhile if FS contains a lot of data.
You can speedup umount process by mounting FS with `--nogc-on-umount` option.

## Snapshot

There is some trick need to do before make snapshot.
FS can calculate statistics about self. And it will be used in snapshot listings.
If it not performed - it will be calculated on each list action call.

So, calculate stats for main subvolume ```@root```:
```
do.dedupsqlfs \
 --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
 --nosync \
 --nogc-on-umount \
 --cpu-limit=1 \
 --snapshot-stats '@root'
```

And then create new snapshot from it:
```
SNAP=`date +%Y_%m_%d-%H_%M_%S` \
do.dedupsqlfs \
 --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
 --nosync \
 --nogc-on-umount \
 --select-subvol '@root' \
 --create-snapshot "$SNAP"
```

## Defragment

Defragmentation for Dedup Sql FS meaning that all unused file names, inodes, indexes, hashes and data blocks are marked as deleted. It allows Sqlite reuse its internal data pages.
```
do.dedupsqlfs \
     --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
     --nosync \
     --nogc-on-umount \
     --defragment
```

## Vacuum 

Completly wipe out deleted data and compact database files:
```
do.dedupsqlfs \
     --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
     --nosync \
     --nogc-on-umount \
     --vacuum
```

## FS Statistics

Along with subvolume stats there is two more.

### List all snapshots
```
do.dedupsqlfs \
 --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
 --nosync \
 --nogc-on-umount \
 --list-snapshots-with-stats \
 --list-snapshots
```

### FS Usage
```
do.dedupsqlfs \
 --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
 --nosync \
 --nogc-on-umount \
 --print-stats
```

### Compress and Decompress sqlite table files

At FS version 1.2.912 was added support to compress and decompress
sqlite table files for tree, inode, index and other subvolume related tables.

At FS version 1.2.925 was added new trick commandline params.
Now you can decompress sqlite table files before mian backup process.
And compress them back after all done.

Before version 1.2.925 (de)compression was performed every affected action,
if you defined `--sqlite-compression-prog` commandline param with not `none` value.

It can reduce sqlfs files by half, except `hash` and `block` table files.

```
do.dedupsqlfs \
 --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
 --nosync \
 --nogc-on-umount \
 --decompress-subvol-tables
```

Do backup actions here...

```
do.dedupsqlfs \
 --data=/var/lib/dedupsqlfuse/mybackup-for-ws1 \
 --nosync \
 --nogc-on-umount \
 --sqlite-compression-prog=pigz \
 --compress-subvol-tables
```
