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

The script looks at which driver packages are installed for the other kernel
and installs the same ones for this kernel (or rebuilds a DKMS driver for
it), loads the driver and runs `nvidia-smi`. It does not change which kernel
the machine starts on and does not restart it.

If the package sources do not offer the driver for the running kernel, it
says so and lists what they do offer. The other route is to start the machine
on the kernel that has the driver, which should only be done by someone who
can reach the machine's console if it does not come back.
