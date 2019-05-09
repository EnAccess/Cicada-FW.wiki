# Porting to a new platform

While the core library is platform agnostic and written in pure C++, there is also platform dependent code which needs to be written for each supported micro-controller. This article is a high level step-by-step instruction on how write this code.

### Overview
The main steps to support a new platform are:
1. Create directories
2. Create meson.build file and adapt build system
3. Implement timer tick function
4. Implement enable/disable IRQ function
5. Create serial driver
6. Create examples

### Create the directory structure
Create a directory for your new platform in `cicada/platform/` and in `examples/`. Both should have the same name
and be descriptive of the supported MCU, like `stm32f1`.

### Adapt build system
Create a `meson.build` file in your new platform directory, use an existing one as template. The minimum requirement for the build file are the list of source files assigned to `platform_src_files` and the binary suffix assigned to `bin_suffix`. Depending on your platform, there may be many more settings required, like compiler flags and include paths.

Finally, create a cross build file. Use the existing `stm32.cross.build` as template. The `cicada_build_target` must correspond to the names of the directories created before.

