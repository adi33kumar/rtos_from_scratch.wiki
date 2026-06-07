Secure boot flow is a step-by-step cryptographic process that establishes a "chain of trust" from the moment a device powers on.

It ensures only authorized, untampered code (firmware, bootloaders, and operating systems) executes by continuously verifying digital signatures before handing off control to the next stage.

verify-then-execute model.

ROM Instructions starts.
ROM will have public keys burnt on e-fuse.
From firmware start address and size, compute the hash.
Read signature from the meta data of FW.
Using crypto HW, compare the computed hash, public key and signature stored.
if matched, then clean up all security related residues in registers and then give control to the FW. This FW can be boot loader as well. Turn of the crypto engine or UART or spi anything which has been turned ON to verify the signature.
Then bootloader verifies the kernel. and loads the kernel same way.

# OTA Secure Firmware updates
It requires transforming a static "verify-then-execute" model into a dynamic, lifecycle-managed architecture. The primary objective is to guarantee that a remote firmware payload cannot brick the device, expose secrets, or allow malicious code execution.


Flash memory must be partitioned into two distinct physical domains managed by the primary bootloader.





