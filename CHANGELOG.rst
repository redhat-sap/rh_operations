=======================================
SAP Operations Collection Release Notes
=======================================

.. contents:: Topics

v2.2.1
======

Release Summary
---------------

Documentation update, no new content is included in the aap collection

Minor Changes
-------------

- Update README with current RHEL for SAP support policy information

Bugfixes
--------

- Exclude the new ``pcs_alerts_from_cib`` and ``pcs_constraints_from_cib`` filter plugins and the ``plugins/lookup`` directory from the aap collection build, so that the aap collection content stays unchanged from 2.2.0

v2.2.0
======

Release Summary
---------------

Lifecycle release

Major Changes
-------------

- Add support for RHEL 10 as controller and managed node

v2.1.0
======

Release Summary
---------------

Lifecycle release

Minor Changes
-------------

- clarify copyright information in license notice for some files

v2.0.1
======

Release Summary
---------------

Documentation update

Minor Changes
-------------

- Documentation update for module host_info

v2.0.0
======

Release Summary
---------------

Lifecycle release

Major Changes
-------------

- clarify what RHEL for SAP versions are supported
- remove support for RHEL 7

v1.31.0
=======

Release Summary
---------------

Feature release

Major Changes
-------------

- add 'commands' show_c and show_w as mandated by GPL-3.0 license

v1.17.2
=======

Release Summary
---------------

Lifecycle release

Minor Changes
-------------

- update collection readme file as per recommendations from Ansible Partners organization

v1.17.1
=======

Release Summary
---------------

Bugfix release

Minor Changes
-------------

- add additional checks to roles sapjvm and cloudconnector to detect if download failed
- add eula parameters to roles sapjvm and cloudconnector
- replace ansible.builtin.yum with ansible.builtin.dnf

v1.17.0
=======

Release Summary
---------------

Lifecycle release

Major Changes
-------------

- Minimum ansible-core version supported is 2.15

v1.16.1
=======

Release Summary
---------------

Documentation update release

Minor Changes
-------------

- Add link to collection documentation

v1.16.0
=======

v1.14.2
=======

Release Summary
---------------

Bug fix release

Minor Changes
-------------

- Fix modules documentation

v1.14.1
=======

Release Summary
---------------

Bug fix release

Minor Changes
-------------

- Fix ansible-lint errors
- Fix bug with hana_update role

v1.14.0
=======

v1.9.1
======

Release Summary
---------------

Bug fix release

Minor Changes
-------------

- Fix bug with hana_update role
- Remove version checks for hana_update role

v1.9.0
======

Release Summary
---------------

Lifecycle release

Major Changes
-------------

- Clarify ansible-core versions supported by the collection

v1.3.2
======

Release Summary
---------------

Bugfix release

Minor Changes
-------------

- Resolve sanity errors for python 2.7 and lower versions of python 3

v1.3.1
======

Release Summary
---------------

Bugfix release

Minor Changes
-------------

- Resolve syntax issues with hana_update role

v1.3.0
======

Release Summary
---------------

Feature release

Minor Changes
-------------

- Clarify collection license
- Collection license applied is GPL-3.0-only

v1.2.3
======

Release Summary
---------------

Feature release

Minor Changes
-------------

- Add functionality to release different content to AAP and Ansible galaxy

v1.2.2
======

Release Summary
---------------

Feature release

Minor Changes
-------------

- Small changes to role argument_specs - fixes documentation linting errors

v1.2.1
======

Release Summary
---------------

Feature release

Minor Changes
-------------

- Collection automatically uploaded to Ansible Galaxy and AAP

v1.2.0
======

Release Summary
---------------

Feature release

Major Changes
-------------

- Introduction of NW RFC modules to connect to manage SAP ABAP system with Ansible

v1.1.2
======

Release Summary
---------------

Bug Fix Release

Minor Changes
-------------

- Fix issue with role prepare

v1.1.1
======

Release Summary
---------------

Bug Fix Release

Minor Changes
-------------

- Fix issue with module host_info - module failed if SAP HANA databases installed (incorrect indexing)
- Licensing clarification in the README.md file
- add bindep.txt to collection
- role prepare will not fail for non RedHat distributions (role will do nothing)

v1.1.0
======

Release Summary
---------------

Feature Release

v1.0.5
======

Release Summary
---------------

Bug fix release

Minor Changes
-------------

- Documentation added for roles `hana_update` and `prepare`

v1.0.4
======

Release Summary
---------------

Two roles are added `hana_update` and `prepare`

Major Changes
-------------

- Role hana_update - update SAP HANA system
- Role prepare - prepare RHEL hosts to run collection content

Minor Changes
-------------

- GitHub action to publish collection

v1.0.3
======

Release Summary
---------------

Using changelog fragments to build collection changelog.

Minor Changes
-------------

- Improvements in the collection build and publish process.
- Now using automatic generation of collection changelogs with fragments.

v1.0.2
======

Release Summary
---------------

First release of SAP Operations collection.

Major Changes
-------------

- parameter_info - module to fetch parameter information.
- sap_kernel_update - SAP kernel update role.
- service - module to manage SAP HANA services.
- system  - module to manage SAP system.
- system_info - module to fetch SAP system information.

v1.0.0
======

Release Summary
---------------

First release of SAP Operations collection.

Major Changes
-------------

- parameter_info - module to fetch parameter information.
- sap_kernel_update - SAP kernel update role.
- service - module to manage SAP HANA services.
- system  - module to manage SAP system.
- system_info - module to fetch SAP system information.
