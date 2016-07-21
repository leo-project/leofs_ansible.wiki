## Introduction
With the roles, one can easily write playbook to control LeoFS components, below would be some selected situations and respective solution

## Add Storage Node
To add a storage node, one just need to write a playbook to install, configure, launch `LeoStorage` on a node, and then notify the `LeoManager`

1. First configure the inventory (New node in `leo_storage` group)
   ```yaml
   [leo_storage]
   {new_host}
   ```

2. Use playbook to install, configure, launch
   ```yaml
   - hosts: leo_storage
     roles:
       - { role: common, do_install: true }
   - hosts: leo_storage
     roles:
       - { role: leo_storage, do_config: true }
   - hosts: leo_storage
     roles:
       - { role: leo_storage, control_leofs: "start" }
   ```

3. Notify LeoManager
   ```bash
   $ ./leofs-adm start
   ```


## Remove Storage Node
One can write a playbook to stop and purge (clean up AVS and other directories)
1. First configure the inventory (Node in `leo_storage` group)
   ```yaml
   [leo_storage]
   {host_to_remove}
   ```

2. Use playbook to stop and purge
   ```yaml
   - hosts: leo_storage
     1. First configure the inventory (New node in `leo_storage` group)
   ```yaml
   [leo_storage]
   {new_host}
   ```

2. Use playbook to install, configure, launch
   ```yaml
   - hosts: leo_storage
     roles:
       - { role: leo_storage, control_leofs: "stop" }
   ```
   - hosts: leo_storage
     roles:
       - { role: leo_storage, do_purge: true }
   ```