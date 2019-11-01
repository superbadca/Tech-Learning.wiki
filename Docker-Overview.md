Docker provides application isolation by means of containers.  Container have been part of Unix for many years, but Docker provides an ecosystem for the sharing of images.  Docker is a great way of addressing portability problems.  Each container is isolated with its own network stack, IP address and file system, and a modified version of an OS for the non-kernel functions?   The Docker Daemon sits below and interfaces with the host Linux kernel. The host kernel is on top of the host hardware.

Note that "Docker for Windows" is misleading.  You are getting Docker in a custom VM that is running linux.  You need a type 1 hypervisor such like HyperV to run Docker for Windows.  That is why you need to have the required Windows Professional and HyperV enabled to run Docker for Windows.

This contrasts with virtualization. VM's emulate some or all of a foreign OS and hardware so that you can create a heterogeneous environment on one physical device. Virualization requires a hypervisor such as HyperV on Windows or KVM on linux.

 