# Start a machine on the kernel that has the NVIDIA driver

Use this when the driver is installed for a newer kernel than the one the
machine starts on, and `nvidia/driver` cannot install it for the running one
because the versions do not match ("unmet dependencies").

```bash
bash model-serving/nvidia/kernel          # look only
bash model-serving/nvidia/kernel try      # set a one-time start on the kernel with the driver
sudo reboot
uname -r && nvidia-smi                    # after it is back
bash model-serving/nvidia/kernel keep     # only if both are right: make it permanent
```

## Read this first

Prefer `nvidia/driver`, which keeps the machine on the kernel it runs. On the
DGX Spark family an update in September 2026 left kernel `7.0.0-1019-nvidia`
half installed on many machines (the kernel file without its initrd), and a
machine started on it stops during start-up. `try` refuses a kernel that has
no initrd, but it cannot tell whether a kernel is otherwise sound.

## What `try` does

- Tells the boot loader to use the kernel that has the driver for the next
  start only (`grub-reboot`). Every start after that goes back to what the
  machine starts today, with no further action.
- Installs a way back: a small service that, when the machine is on the new
  kernel and still has no network ten minutes after starting, restarts it.
  That restart lands on the usual kernel.

`keep` pins the new kernel as the default (a file in `/etc/default/grub.d/`,
then `update-grub`) and removes the way back. It refuses unless the machine is
running that kernel and `nvidia-smi` works. `undo` cancels a trial that has
not been restarted into.

## What it does not protect against

A kernel that hangs before the system is up never reaches the way back. That
needs someone at the machine's console, or a power cycle followed by choosing
the old kernel from the boot menu. Try one machine first.

## Not verified

Written for Ubuntu with GRUB and checked against a sample boot menu, not yet
run on a real machine. The look-only mode changes nothing; run it first and
read what it reports.
