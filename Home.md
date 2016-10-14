# KD-Cloudlet (KVM-based Discoverable Cloudlets)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- [cloudlet-client] (https://github.com/SEI-AMS/cloudlet-client) (Cloudlet Client)
- [client-lib-android](https://github.com/SEI-AMS/client-lib-android) (Library for Cloudlet-Ready Apps)
- [client-lib](https://github.com/SEI-AMS/client-lib) (Java REST Client Library)
- [android-logger](https://github.com/SEI-AMS/android-logger) ([SLF4J](http://slf4j.org/) Logger for Android)
- [speech-server](https://github.com/SEI-AMS/speech-server) (Test server: Speech Recognition Server based on [Sphinx](http://cmusphinx.sourceforge.net/))
- [speech-android](https://github.com/SEI-AMS/speech-android) (Test client: Speech Recognition Client)

[Release Information](https://github.com/SEI-AMS/pycloud/wiki/Release-Information)

# speech-server

speech-server is a test example of a server for speech recognition. After building speech-server it has to be added to the [Cloudlet Server](https://github.com/SEI-AMS/pycloud) as a Service VM. Instructions for creating, adding and testing a Service VM are available at [https://github.com/SEI-AMS/pycloud/wiki/Service-VMs](https://github.com/SEI-AMS/pycloud/wiki/Service-VMs).

speech-server is a basically a wrapper to the [Sphinx](http://cmusphinx.sourceforge.net/) speech recognition software developed at Carnegie Mellon University. The Sphinx libraries are required in order to build the test speech server.

The ./src/dist folder has all configuration and model files that need to be on the same folder as the speech-server executable for it to run properly.

To create a packaged Service for Speech with an OSv-based VM that can be imported in Pycloud Cloudlet Manager (only in Pycloud version 3.x+), follow these steps:

1. Install dependencies needed to build the project and setup the VM. The easiest way is to execute the following script:
 * **sudo bash capstan_setup.sh**
 * Log out and back in to your users for permissions to be properly applied
1. Execute the following script to create a packaged Service for Speech:
 * **bash create_svm_disk_image.sh**
 * A file named **edu.cmu.sei.ams.speech_rec_service.csvm** will be created on the main folder of the project
1. In Pycloud Cloudlet Manager:
 1. Copy the .csvm file to the Cloudlet Manager computer
 1. Click the Import a Service, button, and write in the local path for this file



