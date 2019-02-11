Welcome to the rx-driver-package wiki!

This is early prototype (corresponding to GCC/IAR compilers) of RX Driver Package. Please download stable from https://www.renesas.com/rdp if you would be in a production phase. And you can find how to buildup rx65n/e2 studio/gcc environment at this wiki. 

You will use SmartConfigurator after July 2019. We will support GCC/IAR at RX Driver Package and SmartConfigurator.
But now, we need to configure in manually. Following steps helps you to buildup rx65n/e2 studio/gcc environment.

# Recommended environment

* IDE: e2 studio v730: [link](https://www.renesas.com/us/en/products/software-tools/tools/ide/e2studio.html)
* Compiler: GCC for Renesas 4.8.4.201803-GNURX: [link](https://gcc-renesas.com/)

# Create New Project at e2 studio

1. execute e2 studio
1. File -> New -> C/C++ Project
	1. "Templates for New C/C++ Project" window
		1. Renesas RX -> GCC for Renesas RX C/C++ Executable Project -> Next
	1. "GCC for Renesas RX: New GCC for Renesas RX Executable Project" window
		1. Input Project name (any) -> Next
	1. "GCC for Renesas RX: Select toolchain, device & debug settings" window
		1. Select your "Target Device", you can find "Target Device" printed name on chip on your board.
		1. Select your Configuration, basically you select "Create Hardware Debug Configuration", and choose E2 Lite (or E1). -> Next
	1. "GCC for Renesas RX: Select Coding Assistant Settings" window	
		1. Check "Use Smart Confiscator" -> Next
	1. "GCC for Renesas RX: Select Additional CPU Options" window	
		1. default -> Next
	1. "GCC for Renesas RX: Select library generator settings" window	
		1. default -> Next
	1. "GCC for Renesas RX: Summary of project "xxxxx"" window	
		1. confirm -> Finish
