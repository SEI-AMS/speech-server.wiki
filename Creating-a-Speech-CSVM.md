The repo contains files to help create a compressed Service VM file (.csvm) very easily by using the Capstan tool. This page explains the steps needed for this to work properly.

The following instructions assume you are using Linux. In particular, some of the scripts are built for Ubuntu, but they could be adapted for other systems.

Note, however, that Capstan only runs on 64-bit operating systems. It also needs to run on a machine that can execute qemu/kvm VMs (for the purposes of this setup).

# 1. Capstan Setup

General instructions to set up Capstan can be found here: https://github.com/cloudius-systems/capstan, but they should not be needed if the script works properly.

1. Execute the setup script: `bash capstan_setup.sh`. You will be asked for your sudo password. Alternatively, each dependency may be installed separately. The script currently does the following:
   * Installs the following Capstan dependencies: qemu.
   * Installs the following depencies which are needed to build Speech Server from Capstan: JDK and Gradle.
   * Installs Capstan.
   * Ensures that the current user has access to qemu/kvm and to run VMs by adding it to the kvm group (this may require logging out and logging in again).

If the scripts executes properly, you should be able to call the command "capstan" from the command line, which will display its help text. It will be installed in $HOME/bin (do ensure that this is in your PATH variable).

# 2. Creating a Speech Compressed Service VM Package

Capstan works by finding a file called "Capstanfile" in the current directory, and following the instructions set up within it to create an OSv-based VM disk image. OSv (http://osv.io/) is a lightweight OS that can be used to create small VMs that perform simple tasks.

1. Execute the setup script: `bash create_csvm.sh`. This should be enough to create the .csvm file. The script internally does the following:
   * Calls capstan to create a OSv VM disk image containing Speech Server. More in detail, Capstan does this by:
     * Downloading a base OSv disk image in the qcow2 format that contains a JRE to run Java programs.
     * Buidling Speech Server using Gradle.
     * Copying the Speech Server .jar, plus any configuration and model files needed by Speech Server, to the disk image.
     * Setting up Speech Server to auto-start when a VM using this disk image is created.
   * Copies the created disk image and the local service.json file (with Speech service metadata) to a temp directory, which is then put into a tar.gz archive.
   * The resulting archive is renamed to the the full Speech service id, with the .csvm extension.

A file named edu.cmu.sei.ams.speech_rec_service.csvm will be created on the main folder of the project. This .csvm file can later be used in Cloudlet Manager to import the service into a cloudlet.

# 3. Importing the Speech Service .csvm File

This assumes Pycloud has been installed and it is running properly. See [pycloud](https://github.com/SEI-AMS/pycloud) for more details.

1. Copy the .csvm file to the computer where Cloudlet Manager is running in.
1. Access Pycloud Cloudlet Manager on the browser.
1. Click the "Import a Service" button, and write in the local path for this file.
1. Click on "Import".

The Service should now show up in the list of Available Services.


