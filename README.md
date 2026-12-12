## Timur Mirzoev

IT student based in Baku, Azerbaijan. I'm getting into low-level Linux — kernels, drivers and firmware — and recently landed my first kernel fix.

### Linux kernel

**pinctrl: intel: Mask and clear interrupts before requesting the IRQ**  
Status: applied to the Intel pinctrl tree (maintainer: Andy Shevchenko), tagged for stable kernels.

Fixes a boot-time lockup on Intel Meteor Lake systems after a warm reboot. Firmware could leave a GPIO interrupt pending, and the Intel GPIO driver enabled its handler before its IRQ domain existed. The interrupt was then delivered to an unrelated device (the NVMe controller), producing an interrupt storm of roughly 220,000 interrupts in 38 seconds and a CPU soft lockup. The underlying ordering issue dated back to 2015.

- Root-caused with boot-time kprobes, pstore crash logs and repeated load/reboot testing on real hardware
- Reviewed and iterated with the subsystem maintainers over three revisions
- Developed with AI-assisted tooling (Claude Code); investigation, hardware testing and review handled by me

[Bug report](https://lore.kernel.org/linux-gpio/CANRTNrMwu27kejOB=G3XoTKHuD5wbwvjymyEmThWB_zFkBH6Sg@mail.gmail.com/) · [Patch and review](https://lore.kernel.org/linux-gpio/20261211-pinctrl-intel-mask-before-irq-v3-1-5646c7f70ed7@gmail.com/)

### Areas of interest

- Linux kernel internals: device drivers, IRQ subsystem, ACPI, boot process
- Firmware and platform: UEFI, embedded controllers, power and thermal management
- Linux on consumer laptops: hardware enablement and stability

### Projects

**[n6506mj-ec-clamp](https://github.com/TimurMirzoev/n6506mj-ec-clamp)** — root cause and Linux workaround for an embedded-controller firmware bug on the ASUS Vivobook Pro 15 N6506MJ: after some cold starts on battery the EC sends power limits 8× too low and the CPU is stuck at ~400 MHz / 8 W.

**[Vortex](https://github.com/TimurMirzoev/vortex-asus-linux)** — fan control for the ASUS Vivobook Pro 15 N6506MJ on Linux: kernel module, system daemon and KDE Plasma widgets. Fan speed, quiet and gaming curves and fail-safe return to firmware control, with the EC power-clamp fix built in.

### Languages

Russian (native) · Azerbaijani · English (C1)
