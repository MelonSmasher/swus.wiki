# Repository Storage

First we will provision our repositories storage. Since there are many updates for OS X you should choose to use a disk with at least 300 Gb of storage. Also it would be wise to store the update files on a file system other than the root file system. We will be mounting this storage at `/mnt/swus` and using `xfs` for our file system.

### Step 1: Install prerequisites

```shell
apt-get install gdisk xfsprogs
```

### Step 2: Create mount location

```shell
mkdir -p /mnt/swus
```

### Step 3: Partition the disk

In my case the disk that I'm using is `/dev/sdb`, your disk might have a different identifier.

Open gdisk:

```shell
gidsk /dev/sdb
```

* Type `o` and press enter, to create a new gpt partition table.
* Type `n` and press enter, to create a new partition.
* Follow the prompts to create the partition, you can press enter to use the default parameters.
* Type `w` and press enter, to write the partition table and exit.

### Step 4: Format the partition

```shell
mkfs.xfs /dev/sdb1
```

### Step 5: Mount the disk

Create the fstab entry:

```shell
echo '/dev/sdb1       /mnt/swus               xfs        defaults     0       2' >> /etc/fstab;
```

Mount the partition:

```shell
mount -a
```

### Step 6: Create `Data` location

```shell
mkdir /mnt/swus/Data
```

[Moving On: Downloads](2-Downloads)