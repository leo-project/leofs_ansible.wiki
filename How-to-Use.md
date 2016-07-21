## Important Setting
LeoFS can start with default settings easily without extra configuration, but there are few must-have/important settings.

### LeoManagers
```yaml
leo_manager_0_nodename: M0@host1
leo_manager_1_nodename: M1@host1
```
LeoFS Components (LeoStorage, LeoGateway) contact LeoManager to register themselves and discover other peers.

Included example [group_vars/all](group_vars/all) would automatically discover the setting based on Ansible inventory in group `[leo_manager_0]` and `[leo_manager_1]`

If you do not include LeoManagers in inventory, you need to explicitly set the variables

## Usage
1. Setup Inventory (Reference to [hosts.sample](hosts.sample)
    ```yaml
    [leo_manager_0]
    host_for_manager_0
    [leo_manager_1]
    host_for_manager_1
    [leo_storage]
    host(s)_for_storages
    [leo_gateway]
    host(s)_for_gateway
    ```

2. Choose Install Method (Package / Source)
    ```yaml
    [all:vars]
    leofs_version=1.2.22
    build_temp_path="/tmp/leofs_builder"
    build_install_path="/tmp/"
    source="package" | "build"
    ```

3. Run Ansible-Playbook
    ```bash
    $ ansible-playbook -i hosts {playbook}.yml
    ```

4. (Example) Deploy a LeoFS Cluster
    ```bash
    ## Build LeoFS
    $ ansible-playbook -i hosts build_leofs.yml

    ## Install LeoFS
    $ ansible-playbook -i hosts install_leofs.yml

    ## Config LeoFS
    $ ansible-playbook -i hosts config_leofs.yml

    ## Start LeoFS
    $ ansible-playbook -i hosts start_leofs.yml
    ```

You may need to use the `-b` option to escalate your permission

## Custom Build Script
By default, builder would checkout the primary branch (`master`) of LeoFS to build the package.

User can customize the build process with custom build script by setting the `build_script` variable
```
## Build LeoFS
- hosts: builder
  gather_facts: False
  vars:
      build_script: "build_custom.sh"
  roles:
    - role: builder
```
The script would be run with two arguments `build_path` and `tag`, it should put the built LeoFS package under `build_path`

## Configuring LeoFS Components
All parameters for LeoFS Components can be configured with Ansible Template Module.

To override the default settings (`{role}/defaults/main.yml`), one can set variables in the inventory file

```
[leo_gateway]
## Set the Nodename of ONE LeoGateway
192.168.100.35 leofs_module_nodename=G0@192.168.100.35

[leo_gateway:vars]
## Disable Disk Cache for ALL LeoGateway
leo_gateway_dcache_size=0
```