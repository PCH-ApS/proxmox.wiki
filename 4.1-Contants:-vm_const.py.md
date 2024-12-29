# Proxmox VM Creation Script!
Managing infrastructure can be a lot of work, especially when you start out with the best intentions — keeping your documentation updated and everything neatly organized. But before you know it, after juggling templates, configurations, and network settings, you find yourself wondering, "How did I end up in this mess?" This has happened to me more than once.

That’s why I created this script—to make my life easier! It automates the creation and setup of virtual machines (VMs) on my Proxmox host, handling all the configuration details in a config file, so I can recreate the VM if (when) need be. And hey, I hope it makes your life easier too!

Let’s walk through how it works, what you need to get started, and how it fits into your broader automation workflow.

## What Does This Script Do?

In a nutshell, this script handles the creating and configuring of Proxmox VMs. Here's what it does:

1. Clones a Template VM
2. Customizes Hardware Settings: CPU, memory, disk...
3. Sets Up Networking: Whether it's DHCP or static
4. Configures the OS: From SSH keys to initial user setup
5. Boots Your VM: It waits for the VM to fully boot and grabs the IP address for you

Let’s dive into how to use it.

## What You’ll Need
Before you get started, make sure you have these in place:

### Proxmox Setup
* Proxmox Installed: You’ll need a running Proxmox environment.
* VM Template: A VM template ready to clone.
* SSH Access: Ensure SSH keys are set up on your Proxmox host.

### Software Requirements
* Python 3.x: The script is written in Python, so you’ll need it installed.
* Python Libraries:
  * paramiko (for SSH operations)
  * json (for handling configuration files)

### A Configuration File
The script uses a JSON file to know what to do. It’s your way of telling the script things like:
* What to name the VM.
* How many CPU cores to give it.
* Whether the network should be DHCP or static.

Here’s a quick example:

```json
{
 "clone_id"      : 9001,
 "name"          : "dhcp",
 "vlan"          : 16,
 "id"            : 1603
}
```
These are the keys that are mandatory in the json-file. These four keys that have to be assigned a value for the script to work.
The rest of the many option in Proxmox also have keys that can be assigned values, and these keys are optional. Optional means, that if they are not provided in the json-file, then a the key default value (on the [vm_const.py](https://github.com/PCH-ApS/proxmox/blob/main/const/vm_const.py) file) will be used by the script.

```python
MANDATORY_KEYS = {
    "clone_id",
    "name",
    "id",
    "vlan"
    }

OPTIONAL_KEYS = {
    "username",
    "host_ip",
    "cores",
    "memory",
    "disk",
    "driver",
    "bridge",
    "balloon",
    "boot_start",
    "ci_upgrade",
    "ci_username",
    "ci_password",
    "ci_publickey",
    "ci_domain",
    "ci_dns_server",
    "ci_ipaddress",
    "ci_gwadvalue",
    "ci_netmask",
    "ci_network",
    "change_pwd"
    }
```

## How to Use the Script
### Prepare Your Environment
  * Clone this repo to your local machine.
  * Install the required Python libraries.

### Set Up Your Configuration
  * Create a JSON file with all the settings for your VM.
  * Double-check that all mandatory keys are included. That any optional keys you want to use are included.

### Run the Script
```bash
  ./create_vm_linux.py /path/to/the/configuration.json
```

