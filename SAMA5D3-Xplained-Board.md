Development Platform
====================

The platform used for testing and integration is the SAMA5D3 Xplained board. The SOC used on the board is a Cortex A5 ARM MPU. A pre-built demonstration Yocto project provides a basis for touch driver testing and integration.

In this Github repository, the demo project linux4sam-poky-sam5d3_xplained_pda-5.7 is used. 

This demo project with associated binary files can be found at the following link:

ftp://www.at91.com/pub/demo/linux4sam_5.7/linux4sam-poky-sama5d3_xplained_pda4-5.7.zip

This project should be extracted to a local directory on the user’s PC. The content will be updated and used on the
SAMA5D3 Xplained board to develop and test the touch driver. Note that only the compressed kernel image (zImage)
and device tree blob (binary) or .dtb will be updated for testing.  The u-boot, at91bootstrap and the Yocto project layer files will not be modified.

The following link contains additional information regarding the demo projects for the SAMA5D3 Xplained board and
other supporting tools for the board:

https://www.at91.com/linux4sam/bin/view/Linux4SAM/Sama5d3XplainedMainPage
