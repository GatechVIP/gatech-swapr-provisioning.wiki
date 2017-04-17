# Provisioning a development environment

## Before provisioning

If you have not already, please read the [Repository usage notice] in the homepage of the wiki, as it contains pertinent information to making sure the provisioning playbooks will function for your computer.

[Repository usage notice]: <https://github.com/GatechVIP/gatech-swapr-provisioning/wiki#user-content-repository-usage-notice>

## Installing prerequisites

1. Follow the steps for setting up Ansible on your platform with the current Ansible docs for [Installing the Control Machine].

2. Now, want to set up VirtualBox for your host. You should be able to find the binaries for your platform at the [VirtualBox downloads page].

3. Next, install Vagrant on your host machine. You can find the binaries for your platform at the [Vagrant downloads page].

[Installing the Control Machine]: <http://docs.ansible.com/ansible/intro_installation.html#installing-the-control-machine>

[VirtualBox downloads page]: <https://www.virtualbox.org/wiki/Downloads>

[Vagrant downloads page]: <https://www.vagrantup.com/downloads.html>

## Modifying your hosts file
<a name="modifying-your-hosts-file"></a>

You'll get sick of typing in the IP address for your virtual machine pretty quickly, so it's a useful step to modify your hosts file to give the development VM an alias hostname.

Rackspace has a really great guide for [modifying your hosts file] to point to the dev VM for ease of use so that you don't have to type in the IP address every time. Check the guide out and be sure to include a similar host entry to the one below, with a hostname of your choice (`swapr.dev` is used here) for accessing the development VM.

**Note:** The current IP address for the VM, if it conflicts with anything for some reason, can be specified in the `Vagrantfile` for your local repository. Be sure not to push changes to this file, as they can break the environment for others.

	192.168.211.100 swapr.dev

[modifying your hosts file]: <https://support.rackspace.com/how-to/modify-your-hosts-file/>

## Setting up the development virutal machine

1. Now that you've installed the prerequisites for your host machine, you're ready to spin up a development environment! Start off by opening a terminal and navigating your working directory to the `swapr` subdirectory of this repository's local clone.

2. Next, it's time to get your Vagrant box up and running. To do so, run the command `vagrant up`. The first invocation of this command with no VM already provisioned will take a while, so grab a cup of coffee while it downloads the OS and provisions the SWAPR development environment.

	- **Note:** If you experience any issues provisioning the development virtual machine, notify the repository maintainer

3. Now that you've gotten your development virtual machine up and running, you're ready to give using it a shot! Check out some of the FAQs below to learn about some basic things that you can do with your fresh new virtual machine. You'll want to read through them to get a general sense of the operations you'll be using your shiny new virtual machine for.

## Troubleshooting

[TODO]

1. no permissions to SSH in: outdated git repo? didn't get notified that onboarding process was completed?

## FAQs

### How can I have multiple tabs/sessions per SSH connection?
<a name="quick-primer-on-screen"></a>

We strongly recommend the usage of GNU `screen` for managing multiple terminal sessions at once unless you have experience with other terminal multiplexers. However, you can use multiple SSH sessions in separate tabs as well if that's easier and your terminal emulator supports it.

#### A quick primer on `screen`
Before using screen, if you're sudoed as a user, you may need to run `script /dev/null` to allocate a TTY for your session.

- **On the command line**
	- **Start a new screen session:** `screen`
		- Opens a private terminal session that can be detached from, as well as handling support for multiple windows at once.
	- **List active screen sessions:** `screen -ls`
		- Lists active screen sessions that can be attached to.
	- **Reattach to a session:** `screen -r <socket_id>`.
		- `<socket_id>` is replaced with the socket ID retrieved from `screen -ls`. For example, a session with a socket ID like `28257.ttys002.lawn-143-215-58-205` can be reattached to via `screen -r 28257`.
		- Note that if a screen session was detached from via an SSH closing, keeping it in use, it may be necessary to provide the `-d` flag as well, such as `screen -dr <socket_id`. This will force the session to detach from a TTY and reattach on your terminal session.

- **While in a screen**
	- screen uses the notion of a "control key" for using certain control sequences in a screen session to do things like window management. The default control key, unless changed in screen's configuration, is `Ctrl-A`. So, if a command says `<CONTROL> d`, that means to press the sequence `Ctrl-A`, release it, then press `d`.
	- **Detach from the session:** `<CONTROL> d`
		- Detaches from the screen session, keeping anything running in the session running in the background
	- **Create a new window:** `<CONTROL> c`
		- Creates a new window in the screen session, allowing another terminal session to run alongside any other active windows.
	- **Navigating between two windows:** `<CONTROL> <CONTROL>`
		- Switches between the current window and the last accessed one.
	- **Navigating between specific windows:** `<CONTROL> <index>`
		- <index> specifies the window number, indexed from 0, of the window you desire to navigate to.

##### Notes on `screen`

Screen is super powerful for running long-running commands in the background, as well as keeping open multiple tabs with running commands for your development environment, such as one tab for the frontend watcher, and one for the backend server. The possibilities are endless!

### How do I log into the virtual machine?

1. `cd` into the `swapr` directory of this repository. Ensure that the VM is already up by either running `vagrant up` or `vagrant status`.

2. Once you've made sure that the development VM is up and provisioned, SSH into it by running `vagrant ssh`.

3. If anything needs to happen as a superuser, use `sudo` as the `vagrant` user that you are automatically logged into, as the application user does not have sudo privileges.

4. In order to log into the unprivileged application user, run `sudo su -l cbweb`.

### What's the directory structure on the virtual machine like?

- **Home directory:** `/home/swapr`
- **Backend source directory:** `/home/swapr/server`
- **Frontend source directory:** `/home/swapr/client`

### How do I run the development server?

If you're running multiple processes, it may be useful to check out the [quick primer on screen] to learn how to run multiple "windows" in the same SSH session, useful for running different commands at the same time.

[quick primer on screen]: <#quick-primer-on-screen>

#### Backend

You can manually run the backend in development with the `bin/www` command in the `/home/swapr/server` directory.

#### Client

Run `grunt dev` to build the latest version of the client. nginx should serve the client build in the `/home/swapr/client/dist` directory at all time.

**Contributing:** If you're a frontend developer and know of a way to run a grunt watcher process, fork this page and add well-described instructions of how to do so. Then, submit a pull request!

### How do I access files on the development VM?

The development environment comes with Samba installed in order to share local copies on the development environment with the host.

This is important since code for the frontend and backend should be run on the VM to replicate an environment similar to production, and most developers would likely want to use editors and IDEs on the host machine in order to develop for SWAPR.

Thus, it's important that you run all code/servers on your VM and use the Samba share to edit the backend and client-side codebases.

**Note:** It's recommended that you follow the steps above for [modifying your hosts file] above. Make note of the hostname you defined for your virtual machine when following these steps.

If you have any issues, refer to the [Troubleshooting guide] for information on troubleshooting and submitting bug reports and issues.

[modifying your hosts file]: <#modifying-your-hosts-file>

#### Authentication credentials

The latest credentials for connecting to the development virtual machine are in the [smbcredentials file] in the provisioning repository.

[smbcredentials file]: <https://github.com/GatechVIP/gatech-swapr-provisioning/blob/master/swapr/files/smbcredentials>

#### Platform-specific guides

##### macOS

In a Finder window, go to either the menubar option `Go → Connect to Server...` or type `⌘K` to bring up the Connect to Server window.

We'll assume that the hostname of the development VM is `swapr.dev`. Attempt to connect to the development VM using the connection string `cifs://swapr.dev`. Log on with the credentials specified above. Note that if you are connecting via IP or another hostname, you'll want to use the appropirate connection string.

**Note:** For macOS, it's important that you make sure to specify `cifs://` in the connection string, as later versions of macOS and the version of Samba installed on the development environment do not work together properly and can result in file corruption. This reverts to an earlier version of the Samba stack on macOS that plays nicely.

##### Windows, Linux, and other

The initial author of these docs wrote them from a Mac, so it was tough to get platform-specific instructions for platforms other than macOS.

Simply look up a guide for connecting to a Samba share on your platform and version. There should be one out there. Make sure that when connecting to the VM you use the correct IP address or hostname from your `hosts` file to connect to the Samba share.

**Contributing:** If you feel like you can provide a comprehensive tutorial for your platform and version, please fork this page and submit a pull request.

### How do I halt the virtual machine's operation?

You have two options for turning off your virtual machine:

1. `vagrant halt` — using this command asks the VM to shut down, as if you pressed the power button on the front of a physical computer.

2. `vagrant suspend` — using this command saves the state of the VM, almost like hibernating it. If there's no reason to turn off the VM entirely, this is often faster than turning off the VM and having to turn it on again.

Both of these states can be resumed from with a `vagrant up`.

### How do I reprovision/upgrade the virtual machine?

If the virtual machine hasn't been provisioned in a while, it may be necessary to reprovision your local VM in order to make sure it has the latest dependencies and versions of various packages.

To do so, `cd` to the `swapr` directory and start your VM if it is not already running. Then, a simple `vagrant provision` will run the Ansible provisioning playbooks for your development enviornment.

### Somehow my virtual machine got messed up. How do I fix it?

Pretty much any issues you may encounter using your virtual machine can be fixed by running a `vagrant destroy` in the `swapr` directory, and a `vagrant up` to reprovision.

**Note:** This completely erases your virtual machine and sets it up from scratch. Be sure to commit and push any code that hasn't been before running these commands, or save your work in another manner if that is not an option.

[Troubleshooting guide]: <https://github.com/GatechVIP/gatech-swapr-provisioning/wiki/Troubleshooting>
