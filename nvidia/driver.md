# The NVIDIA driver is installed, but not for the running kernel

**Symptoms.** `nvidia-smi` cannot reach the driver, `sudo modprobe nvidia`
says `Module nvidia not found`, and a container that asks for the GPU fails
with `nvml error: driver not loaded`. `ls /lib/modules` shows more than one
kernel, and `find /lib/modules -name 'nvidia.ko*'` finds the driver under a
kernel other than the one `uname -r` prints.

**Cause.** An update installed a newer kernel and moved the driver to it, and
the machine still starts on the older one.

**Fix.** Install the same driver for the kernel that is running:

```bash
bash model-serving/nvidia/driver --check   # what it found and would do; changes nothing
bash model-serving/nvidia/driver           # the same, then asks before installing
```

The script reads which driver the machine has (for example
`nvidia-driver-580-open`), installs the ready-made modules of that driver for
the running kernel (`linux-modules-nvidia-580-open-<kernel>`), loads the
driver and runs `nvidia-smi`. When it cannot go on it prints one `SUMMARY:`
line with everything needed to see why. It does not change which kernel
the machine starts on and does not restart it.

**When the versions do not match.** The driver has a part inside the kernel
and a part outside it, and both must be the same build. If the modules offered
for the running kernel were built for another build than the one installed
(apt says "unmet dependencies"), the script looks for a pair that does match
and rehearses each with apt. First it tries every offered build of the
ready-made modules, with the rest of the driver brought to the build those
modules need. If the package sources no longer offer that build, it downloads
it from Ubuntu's archive of superseded builds (launchpad.net, over HTTPS, into
`~/.cache/model-serving/nvidia`; `--check` downloads too, and installs
nothing). Only if that fails does it try the driver's DKMS package, which
builds the kernel part on the machine, and never with Secure Boot on: a module
built on the machine is signed by a key that someone must approve at the
machine's own screen, so over a remote session it would never load. It makes the change
in one transaction and holds the packages so a later update does not undo it. It lists what it would change first, and stops without changing
anything if apt would remove any other package. Release the hold later with
`sudo apt-mark unhold <packages>` when the machine is updated properly.

**A newer kernel on the machine.** Matching the driver to the running kernel
leaves any newer kernel without one, and a newer kernel is what the machine
would start on next. Its packages are taken off in the same transaction, so
the machine keeps starting the kernel it runs. Packages an interrupted update
unpacked and never set up are treated like installed ones.

If the package sources do not offer the driver for the running kernel, it
says so and lists what they do offer. The other route is to start the machine
on the kernel that has the driver, which should only be done by someone who
can reach the machine's console if it does not come back.
