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

## Usage

## Other Administrative Tasks
1. Add Storage