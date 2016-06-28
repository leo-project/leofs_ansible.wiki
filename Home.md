## Description
This is a repository containing LeoFS role definitions and baseline playbooks.

1. Users can easily deploy LeoFS cluster with several commands (`ansible-playbook`) 
2. Advanced users can write their own playbooks based on supplied role definitions to simplify deployment/administration tasks.

## Roles
Roles for LeoFS components are provided to ease the difficulties in installation and configuration.
### Builder
This is an optional components of LeoFS, it is useful when user want to test LeoFS from development branch or on platforms without pre-built packages.

User can write their own build script to customize the compilation, for example, check out develop version of particular component.

### LeoManager / LeoStorage / LeoGateway
These roles correspond to the three components in LeoFS [`LeoManager` (Primary/Secondary)](https://github.com/leo-project/leo_manager) [`LeoStorage`](https://github.com/leo-project/leo_storage) [`LeoGateway`](https://github.com/leo-project/leo_gateway)

Some options are applicable to all three components, they are put together under role `common`

#### Directory Structure
*LeoManager (Primary) `leo_manager_0` as an example*
```bash
├── leo_manager_0
│   ├── defaults
│   │   ├── main.yml
│   ├── meta
│   │   └── main.yml
│   ├── tasks
│   │   ├── control.yml
│   │   ├── main.yml
│   └── templates
│       ├── leo_manager_0.conf.j2
```

#### Parameters
Configurable parameters could be found in `{role}/defaults/main.yml`, for explanation of each parameter, tooltips could be found under in `{role}/templates/{component}.conf.j2`

## Included Playbooks
1. `build_leofs.yml` Build LeoFS from Source
2. `install_leofs.yml` Install LeoFS from Source/Package
3. `config_leofs.yml` Configure LeoFS
4. `start_leofs.yml` Start LeoFS Cluster
5. `stop_leofs.yml` Stop LeoFS Cluster
6. `purge_leofs.yml` Purge LeoFS Cluster (Force Stop and Delete)

## Important Setting
LeoFS can start with default settings easily without extra configuration, but there are few must-have/import settings.

### LeoManagers
```yaml
leo_manager_0_nodename: M0@host1
leo_manager_1_nodename: M1@host1
```
These are crucial information for LeoFS, the example [group_vars/all](group_vars/all) would automatically generate based on Ansible inventory `[leo_manager_0]` and `[leo_manager_1]`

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