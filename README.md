# ansible-role-basic-machine
Ansible role for basic common setup of machines.

It just imports the following roles:
- [cesnet.work_env](https://github.com/CESNET/ansible-role-work-env/)
- [cesnet.ntp](https://github.com/CESNET/ansible-role-ntp/)
- [cesnet.metacentrum_monitoring](https://github.com/CESNET/ansible-role-metacentrum-monitoring/)
- [cesnet.unattended-upgrades](https://github.com/CESNET/ansible-role-unattended-upgrades/)
- [cesnet.firewall](https://github.com/CESNET/ansible-role-firewall/)

Role Variables
--------------
The role has no own variables. However, the included roles do have variables. They have sensible defaults,
but the default firewall rules allow only ssh protocol and the default list of users is empty, 
so you likely want to change those. 

Example playbook:
----------------
```yaml
- name: "run role cesnet.basic_machine on a machine"
  hosts: all
  remote_user: root
  roles:
    - role: cesnet.basic_machine
      vars:
        unattended_upgrades_automatic_reboot: true
        unattended_upgrades_enable_mailing: false
        firewall_open_tcp_ports:
          - { port: 80, comment: "accept http from everywhere" }
          - { port: 443, comment: "accept https from everywhere" }
```