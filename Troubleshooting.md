Here, we will attempt to summarize common issues faced by DeGAUSS users and their solutions.

#### Insufficient Memory

*Problem*: DeGAUSS seems to run without reporting any errors, but does not produce an output file. Intermediate directories (`Rtmp...`, `cache`, `degauss_cache`) directories are created, but the program seems to terminate prematurely.

*Solution*: Some of the DeGAUSS images require a large amount of system memory, or RAM, to complete the operation.  If insufficient memory is available to Docker, then the DeGAUSS image will fail without notifying the user.  This can be fixed by increasing the amount of RAM allocated to the virtual machine hosting Docker.  This can be done  using the installation wizard, the Docker control panel, or settings in VirtualBox, all depending on the version of Docker and version of OS running Docker.
