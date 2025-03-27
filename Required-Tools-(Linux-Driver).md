This is a running list of instructions for compiling the Linux drivers.
For SAMA5D3 board and new development for SAMA7D65 Board

SAMA5D3 Board
1. Compile U-boot requires the device tree compiler.  
   sudo apt-get install device-tree-compiler

2. mkenvimage.c needs to be compiled to use with create-env.sh script
3. 
SAMA7D65 Board
Install u-boot-tools for dtoverlay tools
  sudo apt install u-boot-tools

* needed for the mkimage tool to compile the new .fit files for the integrated overlay into the kernel image.

