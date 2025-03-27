Modifying the U boot env.txt File
---------------------------------


The U-boot environment binary file (**u-boot-env.bin**) contained in the _linux4sam-poky-sam5d3_xplained_pda-5.7/_
directory holds the address ranges and the sizes of the various install files from the demo project. 

To adjust the starting addresses in the **u-boot-env.bin** file, you will need to create a shell script (called **create_env.sh** below).

Start by downloading the u-boot source code. A tool called **mkenvimage** will be needed to create a new
**u-boot-env.bin** file with the correct size for the new compiled **zImage**. 

The **mkenvimage** file is located in the _u-boot-at91/tools/_ directory. Use the following commands to get the u-boot source and make the **mkenvimage** tool:

    git clone git://github.com/linux4sam/u-boot-at91.git
    make sama5d3_xplained_nandflash_defconfig
    make

Now create the shell script file (**create-env.sh**) with the following content:

    #!/bin/bash
    MKENV=/home/<user-directory>/u-boot-at91/tools/mkenvimage
    SAMBA=/home/<user-directory>/sam-ba_3.2.1/sam-ba
    UBENV=/home/<user-directory>/linux4sam-poky-sama5d3_xplained_pda4-5.7/u-boot-env.bin
    dtbName=/home/<user-directory>/linux4sam-poky-sama5d3_xplained_pda4-5.7/at91-
    sama5d3_xplained_pda4.dtb
    dtbLoadAddr=0x21000000
    dtbAddr=0x180000
    dtbSize=$(wc -c $dtbName | cut -d ' ' -f 1)
    kernelName=/home/<user-directory>/linux4sam-poky-sama5d3_xplained_pda4-5.7/zImage
    kernelLoadAddr=0x22000000
    kernelAddr=0x200000
    kernelSize=$(wc -c $kernelName | cut -d ' ' -f 1)
    # nand 0x20000, serial flash 0x2000, mmc raw 0x1000 (at91-sama5_common.h)
    envSize=0x20000
    rm -f $UBENV
    $MKENV -p 0 -s $envSize -o $UBENV << EOF
    bootdelay=1
    baudrate=115200
    bootargs=console=ttyS0,115200
    mtdparts=atmel_nand:256k(bootstrap)ro,768k(uboot)ro,256K(env_redundant),256k(env),512k(dtb),
    6M(kernel)ro,-(rootfs) rootfstype=ubifs ubi.mtd=6 root=ubi0:rootfs
    bootcmd=nand read $dtbLoadAddr $dtbAddr $dtbSize; nand read $kernelLoadAddr $kernelAddr
    $kernelSize; bootz $kernelLoadAddr - $dtbLoadAddr
    ethact=gmac0
    stdin=serial
    stdout=serial
    stderr=serial
    EOF

Replace user-directory in the script with your home directory.  Set the permissions for the shell script:

    chmod 777 create_env.sh

Finally run the shell script to create a new **u-boot-env.bin** file for the newly compiled **zImage** in the demo project folder:

    ./create_env.sh