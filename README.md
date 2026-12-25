arikkert.snmp
=============

Install and configure and run net-snmp service on a RHEL/Debian OS family hosts

Supports firewalld on RedHat family distros

Requirements
------------

None

Role Variables
--------------

- *snmp_config_dir*: base config directory (as defined in the role)
- *snmp_config_dropin_dir*: confd.d directory (as defined in role)
- *snmp_package*: package name on target OS (as defined in role)
- *snmp_rocommunity*: snmp v2 user for readonly access (no defined in this role, set it yourself typically as hostvar/groupvar)
- *snmp_port*: port as defined in /etc/services
- *snmp_protocol*: protocol as defined in /etc/services

Dependencies
------------

None

Example Playbook
----------------

    - hosts: servers
      roles:
         - arikkert.snmp

License
-------

BSD

Author Information
------------------

    ARK-ICT
    Andre Rikkert de Koe - ICT
