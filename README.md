# TierLM-Proxmox-Installer
TierLM on Debian Proxmox script

These are harmless when you see them during installation.

WARNING: You specified the '--no-kernel-modules' command line option, nvidia-installer will not install any kernel modules as part of this driver installation, and it will not
         remove existing NVIDIA kernel modules not part of an earlier NVIDIA driver installation.  Please ensure that NVIDIA kernel modules matching this driver version are
         installed separately.


WARNING: nvidia-installer was forced to guess the X library path '/usr/lib' and X module path '/usr/lib/xorg/modules'; these paths were not queryable from the system.  If X
         fails to find the NVIDIA X driver module, please install the `pkg-config` utility and the X.Org SDK/development package for your distribution and reinstall the
         driver.


WARNING: This NVIDIA driver package includes Vulkan components, but no Vulkan ICD loader was detected on this system. The NVIDIA Vulkan ICD will not function without the
         loader. Most distributions package the Vulkan loader; try installing the "vulkan-loader", "vulkan-icd-loader", or "libvulkan1" package.



Explaining why the build warnings are harmless.

Those three messages are only warnings. None of them is a failure, and the install should continue past them.

--no-kernel-modules: this is deliberate. In an LXC the container shares the host's kernel, so the NVIDIA kernel module has to be the one already loaded on the Proxmox host. The script installs only the userspace libraries, matched to the host's driver version. The warning just reminds you that the module has to come from elsewhere, which it does.
X library path guess: this only affects Xorg desktop use. A headless container running CUDA doesn't use any X components, so you can ignore it.
No Vulkan ICD loader: this affects only NVIDIA's Vulkan support, and you're building the CUDA backend. If you want it silenced, or want to try the Vulkan backend on the same card later, run apt-get install -y libvulkan1 in the container.

To confirm the userspace driver is working before the build, run this inside the container:

nvidia-smi
