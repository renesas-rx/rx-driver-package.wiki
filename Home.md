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
		1. Input Project name (hereafter we call this as "<your_project>") -> Next
	1. "GCC for Renesas RX: Select toolchain, device & debug settings" window
		1. Select your "Target Device", you can find "Target Device" printed name on chip on your board.
		1. Select your Configuration, basically you select "Create Hardware Debug Configuration", and choose E2 Lite (or E1). -> Next
	1. "GCC for Renesas RX: Select Coding Assistant Settings" window	
		1. Check "Use Smart Confiscator" -> Next
	1. "GCC for Renesas RX: Select Additional CPU Options" window	
		1. default -> Next
	1. "GCC for Renesas RX: Select library generator settings" window	
		1. default -> Next
	1. "GCC for Renesas RX: Summary of project "<your_project>"" window	
		1. confirm -> Finish

# Update your r_bsp on e2 studio
1. delete your r_bsp from e2 studio project
	1. Project Explorer -> "<your_project>" -> src -> smc_gen -> right click -> System Explorer
	1. delete r_bsp folder
1. download latest r_bsp_vx.xx.zip from [this repository](https://github.com/renesas-rx/rx-driver-package/tree/master/FITModules)
1. extract latest r_bsp_vx.xx.zip
1. copy latest r_bsp to your e2 studio project

# Add include path on e2 studio
1. Project Explorer -> "<your_project>" -> right click -> Properties 
1. "Properties for "<your_project>"" window
	1. C/C++ Build -> Settings -> Tool Settings -> Compiler -> Includes -> Add (file+ icon)
		1. "Add directory path" window
			1. Workspace -> "<your_project>" -> src -> r_bsp -> OK
			1. OK

# Configure your r_bsp
1. Project Explorer -> "<your_project>" -> src -> smc_gen -> r_bsp -> platform.h (double click to open)
1. remove comment out for your environment like (if you would use RX65N):
```
/* GENERIC_RX65N */
#include "./board/generic_rx65n/r_bsp.h"
```
1. Project Explorer -> "<your_project>" -> src -> smc_gen -> r_bsp -> board -> right click -> Properties -> Resource -> Resource Filters
1. Add Filters
	1. Add Resouce Filter for project "<your_project>"
		1. Filter type -> Include only
		1. Applies to -> Folder
		1. Filter Details -> Name, mathes, generic_rx65n
		1. OK
	1. Apply and close
1. Project Explorer -> "<your_project>" -> src -> smc_gen -> r_bsp -> mcu-> right click -> Properties -> Resource -> Resource Filters
1. Add Filters
	1. Add Resouce Filter for project "<your_project>"
		1. Filter type -> Include only
		1. Applies to -> Folder
		1. Filter Details -> Name, mathes, all|rx65n, with checking Regular expression
		1. OK
	1. Apply and close

# Generate r_bsp_config.h and r_bsp_interrupt_config.h to r_config folder
1. Project Explorer -> "<your_project>" -> src -> smc_gen -> r_bsp -> board -> generic_xxx (you selected) -> right click -> System Explorer
1. Copy r_bsp_config_reference.h and r_bsp_interrupt_config_reference.h
1. Paste r_bsp_config_reference.h and r_bsp_interrupt_config_reference.h to r_config ("<your_project>" -> src -> smc_gen)
1. Remove current r_bsp_config.h and r_bsp_interrupt_config_reference.h from r_config
1. Rename from r_bsp_config_reference.h to r_bsp_config.h
1. Rename from r_bsp_interrupt_config_reference.h to r_bsp_interrupt_config.h

# Update your linker script
1. Project Explorer -> "<your_project>" -> src -> linker_script.ld (drag & drop on your text editor to open)
1. Edit linker_script.ld like following figure, and save it.

<a href="https://github.com/renesas-rx/rx-driver-package/wiki/data/linker_script.png" target="_blank"><img src="https://github.com/renesas-rx/rx-driver-package/wiki/data/linker_script.png" width="480px" target="_blank"></a>

* change from .ustack and .istack to :
```
.r_bsp_NULL 0 : AT(0)
{
	. += 0x100;
	_r_bsp_NULL_end = .;
} >RAM
.r_bsp_ustack BLOCK(4) :
{
	KEEP(*(.r_bsp_ustack))
} > RAM
.ustack :
{
	_ustack = .;
} > RAM
.r_bsp_istack BLOCK(4) :
{
	KEEP(*(.r_bsp_istack))
} >RAM
.istack :
{
	_istack = .;
} >RAM
```

* change from .exvectors to :
```
_exvectors_start = .;
KEEP(*(.exvectors))
_exvectors_end = .;
```

* change from .rvectors to :
```
INCLUDE ../src/smc_gen/r_bsp/mcu/all/linker_script_rvectors.inc
```

# Add any FIT Modules
* Add any FIT Modules into your e2 studio project with similar steps as r_bsp

