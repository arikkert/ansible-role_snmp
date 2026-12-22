arikkert.snmp
=============

Install and configure and run net-snmp service on a RHEL/Debian compatible host

Supports firewalld on RedHat family distros

Requirements
------------

None

Role Variables
--------------

- *snmp_config_dir*: base config directory (default defined in the role)
- *snmp_config_dropin_dir*: confd.d directory (default defined in role)
- *snmp_package*: package name on target OS (default defined in role)
- *snmp_rocommunity*: snmp v2 user for readonly access (no default, set it yourself typically hostvar/groupvar)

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
