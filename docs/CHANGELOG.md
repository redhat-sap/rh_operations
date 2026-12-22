# SAP Operations Collection Release Notes

**Topics**

- <a href="#v2-18-0">v2\.18\.0</a>
    - <a href="#release-summary">Release Summary</a>
    - <a href="#minor-changes">Minor Changes</a>
    - <a href="#bugfixes">Bugfixes</a>
    - <a href="#new-plugins">New Plugins</a>
        - <a href="#filter">Filter</a>
- <a href="#v2-17-0">v2\.17\.0</a>
    - <a href="#release-summary-1">Release Summary</a>
- <a href="#v2-16-0">v2\.16\.0</a>
    - <a href="#release-summary-2">Release Summary</a>
    - <a href="#minor-changes-1">Minor Changes</a>
- <a href="#v2-15-0">v2\.15\.0</a>
    - <a href="#release-summary-3">Release Summary</a>
    - <a href="#minor-changes-2">Minor Changes</a>
- <a href="#v2-14-0">v2\.14\.0</a>
    - <a href="#release-summary-4">Release Summary</a>
    - <a href="#minor-changes-3">Minor Changes</a>
- <a href="#v2-13-0">v2\.13\.0</a>
    - <a href="#release-summary-5">Release Summary</a>
    - <a href="#major-changes">Major Changes</a>
- <a href="#v2-12-2">v2\.12\.2</a>
    - <a href="#release-summary-6">Release Summary</a>
    - <a href="#minor-changes-4">Minor Changes</a>
- <a href="#v2-12-1">v2\.12\.1</a>
    - <a href="#release-summary-7">Release Summary</a>
    - <a href="#minor-changes-5">Minor Changes</a>
- <a href="#v2-12-0">v2\.12\.0</a>
    - <a href="#release-summary-8">Release Summary</a>
    - <a href="#minor-changes-6">Minor Changes</a>
- <a href="#v2-11-0">v2\.11\.0</a>
    - <a href="#release-summary-9">Release Summary</a>
    - <a href="#minor-changes-7">Minor Changes</a>
- <a href="#v2-10-1">v2\.10\.1</a>
    - <a href="#release-summary-10">Release Summary</a>
    - <a href="#minor-changes-8">Minor Changes</a>
- <a href="#v2-10-0">v2\.10\.0</a>
    - <a href="#release-summary-11">Release Summary</a>
    - <a href="#major-changes-1">Major Changes</a>
    - <a href="#minor-changes-9">Minor Changes</a>
- <a href="#v2-9-0">v2\.9\.0</a>
    - <a href="#release-summary-12">Release Summary</a>
    - <a href="#major-changes-2">Major Changes</a>
- <a href="#v2-8-0">v2\.8\.0</a>
    - <a href="#release-summary-13">Release Summary</a>
    - <a href="#major-changes-3">Major Changes</a>
- <a href="#v2-7-0">v2\.7\.0</a>
    - <a href="#release-summary-14">Release Summary</a>
    - <a href="#major-changes-4">Major Changes</a>
    - <a href="#minor-changes-10">Minor Changes</a>
- <a href="#v2-6-1">v2\.6\.1</a>
    - <a href="#release-summary-15">Release Summary</a>
    - <a href="#minor-changes-11">Minor Changes</a>
- <a href="#v2-6-0">v2\.6\.0</a>
    - <a href="#release-summary-16">Release Summary</a>
    - <a href="#major-changes-5">Major Changes</a>
- <a href="#v2-5-0">v2\.5\.0</a>
    - <a href="#release-summary-17">Release Summary</a>
    - <a href="#major-changes-6">Major Changes</a>
- <a href="#v2-4-1">v2\.4\.1</a>
    - <a href="#release-summary-18">Release Summary</a>
    - <a href="#minor-changes-12">Minor Changes</a>
- <a href="#v2-4-0">v2\.4\.0</a>
    - <a href="#release-summary-19">Release Summary</a>
    - <a href="#major-changes-7">Major Changes</a>
- <a href="#v2-3-0">v2\.3\.0</a>
    - <a href="#release-summary-20">Release Summary</a>
- <a href="#v2-2-0">v2\.2\.0</a>
    - <a href="#release-summary-21">Release Summary</a>
    - <a href="#major-changes-8">Major Changes</a>
- <a href="#v2-1-0">v2\.1\.0</a>
    - <a href="#release-summary-22">Release Summary</a>
    - <a href="#major-changes-9">Major Changes</a>
    - <a href="#minor-changes-13">Minor Changes</a>
- <a href="#v2-0-1">v2\.0\.1</a>
    - <a href="#release-summary-23">Release Summary</a>
    - <a href="#minor-changes-14">Minor Changes</a>
- <a href="#v2-0-0">v2\.0\.0</a>
    - <a href="#release-summary-24">Release Summary</a>
    - <a href="#major-changes-10">Major Changes</a>
- <a href="#v1-36-1">v1\.36\.1</a>
    - <a href="#release-summary-25">Release Summary</a>
    - <a href="#minor-changes-15">Minor Changes</a>
- <a href="#v1-36-0">v1\.36\.0</a>
    - <a href="#release-summary-26">Release Summary</a>
    - <a href="#major-changes-11">Major Changes</a>
- <a href="#v1-35-0">v1\.35\.0</a>
    - <a href="#release-summary-27">Release Summary</a>
- <a href="#v1-34-0">v1\.34\.0</a>
    - <a href="#release-summary-28">Release Summary</a>
    - <a href="#major-changes-12">Major Changes</a>
- <a href="#v1-33-1">v1\.33\.1</a>
    - <a href="#release-summary-29">Release Summary</a>
    - <a href="#minor-changes-16">Minor Changes</a>
- <a href="#v1-33-0">v1\.33\.0</a>
    - <a href="#release-summary-30">Release Summary</a>
    - <a href="#major-changes-13">Major Changes</a>
- <a href="#v1-32-0">v1\.32\.0</a>
    - <a href="#release-summary-31">Release Summary</a>
    - <a href="#major-changes-14">Major Changes</a>
- <a href="#v1-31-1">v1\.31\.1</a>
    - <a href="#release-summary-32">Release Summary</a>
    - <a href="#minor-changes-17">Minor Changes</a>
- <a href="#v1-31-0">v1\.31\.0</a>
    - <a href="#release-summary-33">Release Summary</a>
    - <a href="#major-changes-15">Major Changes</a>
- <a href="#v1-30-3">v1\.30\.3</a>
    - <a href="#release-summary-34">Release Summary</a>
    - <a href="#minor-changes-18">Minor Changes</a>
- <a href="#v1-30-2">v1\.30\.2</a>
    - <a href="#release-summary-35">Release Summary</a>
    - <a href="#minor-changes-19">Minor Changes</a>
- <a href="#v1-30-1">v1\.30\.1</a>
    - <a href="#release-summary-36">Release Summary</a>
    - <a href="#minor-changes-20">Minor Changes</a>
- <a href="#v1-30-0">v1\.30\.0</a>
    - <a href="#release-summary-37">Release Summary</a>
    - <a href="#major-changes-16">Major Changes</a>
    - <a href="#minor-changes-21">Minor Changes</a>
- <a href="#v1-29-0">v1\.29\.0</a>
    - <a href="#release-summary-38">Release Summary</a>
- <a href="#v1-28-0">v1\.28\.0</a>
    - <a href="#release-summary-39">Release Summary</a>
    - <a href="#major-changes-17">Major Changes</a>
    - <a href="#minor-changes-22">Minor Changes</a>
- <a href="#v1-27-0">v1\.27\.0</a>
    - <a href="#release-summary-40">Release Summary</a>
    - <a href="#minor-changes-23">Minor Changes</a>
- <a href="#v1-26-0">v1\.26\.0</a>
    - <a href="#release-summary-41">Release Summary</a>
- <a href="#v1-25-0">v1\.25\.0</a>
    - <a href="#release-summary-42">Release Summary</a>
- <a href="#v1-24-0">v1\.24\.0</a>
    - <a href="#release-summary-43">Release Summary</a>
- <a href="#v1-23-1">v1\.23\.1</a>
    - <a href="#release-summary-44">Release Summary</a>
    - <a href="#major-changes-18">Major Changes</a>
- <a href="#v1-23-0">v1\.23\.0</a>
    - <a href="#release-summary-45">Release Summary</a>
    - <a href="#major-changes-19">Major Changes</a>
- <a href="#v1-22-1">v1\.22\.1</a>
    - <a href="#release-summary-46">Release Summary</a>
    - <a href="#minor-changes-24">Minor Changes</a>
- <a href="#v1-22-0">v1\.22\.0</a>
    - <a href="#release-summary-47">Release Summary</a>
- <a href="#v1-21-0">v1\.21\.0</a>
- <a href="#v1-20-0">v1\.20\.0</a>
    - <a href="#release-summary-48">Release Summary</a>
    - <a href="#major-changes-20">Major Changes</a>
- <a href="#v1-19-0">v1\.19\.0</a>
    - <a href="#release-summary-49">Release Summary</a>
    - <a href="#major-changes-21">Major Changes</a>
- <a href="#v1-18-0">v1\.18\.0</a>
- <a href="#v1-17-0">v1\.17\.0</a>
    - <a href="#release-summary-50">Release Summary</a>
    - <a href="#major-changes-22">Major Changes</a>
- <a href="#v1-16-0">v1\.16\.0</a>
- <a href="#v1-15-1">v1\.15\.1</a>
    - <a href="#release-summary-51">Release Summary</a>
    - <a href="#minor-changes-25">Minor Changes</a>
- <a href="#v1-15-0">v1\.15\.0</a>
    - <a href="#release-summary-52">Release Summary</a>
    - <a href="#major-changes-23">Major Changes</a>
- <a href="#v1-14-1">v1\.14\.1</a>
    - <a href="#release-summary-53">Release Summary</a>
    - <a href="#minor-changes-26">Minor Changes</a>
- <a href="#v1-14-0">v1\.14\.0</a>
- <a href="#v1-13-0">v1\.13\.0</a>
    - <a href="#release-summary-54">Release Summary</a>
    - <a href="#major-changes-24">Major Changes</a>
- <a href="#v1-12-0">v1\.12\.0</a>
    - <a href="#release-summary-55">Release Summary</a>
- <a href="#v1-11-0">v1\.11\.0</a>
    - <a href="#release-summary-56">Release Summary</a>
    - <a href="#minor-changes-27">Minor Changes</a>
- <a href="#v1-10-0">v1\.10\.0</a>
    - <a href="#release-summary-57">Release Summary</a>
- <a href="#v1-9-1">v1\.9\.1</a>
    - <a href="#release-summary-58">Release Summary</a>
    - <a href="#minor-changes-28">Minor Changes</a>
- <a href="#v1-9-0">v1\.9\.0</a>
    - <a href="#release-summary-59">Release Summary</a>
    - <a href="#major-changes-25">Major Changes</a>
- <a href="#v1-3-2">v1\.3\.2</a>
    - <a href="#release-summary-60">Release Summary</a>
    - <a href="#minor-changes-29">Minor Changes</a>
- <a href="#v1-3-1">v1\.3\.1</a>
    - <a href="#release-summary-61">Release Summary</a>
    - <a href="#minor-changes-30">Minor Changes</a>
- <a href="#v1-3-0">v1\.3\.0</a>
    - <a href="#release-summary-62">Release Summary</a>
    - <a href="#minor-changes-31">Minor Changes</a>
- <a href="#v1-2-2">v1\.2\.2</a>
    - <a href="#release-summary-63">Release Summary</a>
    - <a href="#minor-changes-32">Minor Changes</a>
- <a href="#v1-2-1">v1\.2\.1</a>
    - <a href="#release-summary-64">Release Summary</a>
    - <a href="#minor-changes-33">Minor Changes</a>
- <a href="#v1-2-0">v1\.2\.0</a>
    - <a href="#release-summary-65">Release Summary</a>
    - <a href="#major-changes-26">Major Changes</a>
- <a href="#v1-1-2">v1\.1\.2</a>
    - <a href="#release-summary-66">Release Summary</a>
    - <a href="#minor-changes-34">Minor Changes</a>
- <a href="#v1-1-1">v1\.1\.1</a>
    - <a href="#release-summary-67">Release Summary</a>
    - <a href="#minor-changes-35">Minor Changes</a>
- <a href="#v1-1-0">v1\.1\.0</a>
    - <a href="#release-summary-68">Release Summary</a>
- <a href="#v1-0-5">v1\.0\.5</a>
    - <a href="#release-summary-69">Release Summary</a>
    - <a href="#minor-changes-36">Minor Changes</a>
- <a href="#v1-0-4">v1\.0\.4</a>
    - <a href="#release-summary-70">Release Summary</a>
    - <a href="#major-changes-27">Major Changes</a>
    - <a href="#minor-changes-37">Minor Changes</a>
- <a href="#v1-0-3">v1\.0\.3</a>
    - <a href="#release-summary-71">Release Summary</a>
    - <a href="#minor-changes-38">Minor Changes</a>
- <a href="#v1-0-2">v1\.0\.2</a>
    - <a href="#release-summary-72">Release Summary</a>
    - <a href="#major-changes-28">Major Changes</a>
- <a href="#v1-0-0">v1\.0\.0</a>
    - <a href="#release-summary-73">Release Summary</a>
    - <a href="#major-changes-29">Major Changes</a>

<a id="v2-18-0"></a>
## v2\.18\.0

<a id="release-summary"></a>
### Release Summary

Feature release

<a id="minor-changes"></a>
### Minor Changes

* Add pcs\_alerts\_from\_cib filter to extract \<alerts\> entries from a pcs CIB
* Add pcs\_constraints\_from\_cib filter to extract constraint list from a pcs CIB
* Add pcs\_status\_from\_xml filter to parse a pcs status XML string into a dict
* Add preconfigured SAP HA HANA check set \(sap\_ha\_hana\_checks\) for role pcs\_config\_checks covering STONITH\, maintenance mode\, clone config\, quorum / DC / node status\, failed actions\, SAPHanaSR alerts\, HANA Autostart\, corosync two\_node\, HA/DR hooks and replication mode
* Expose additional checks execution context variables to role pcs\_config\_checks \(cluster\_constraints\, cluster\_alerts\, pacemaker\_status\, pacemaker\_status\_xml\, host\_info\_instances\, corosync\_conf\_text\, hana\_global\_ini\_text\)
* Extend role pcs\_config\_checks to accept injected CIB\, pcs status\, host\_info\, corosync\.conf and HANA global\.ini inputs so checks can be evaluated offline against fixtures

<a id="bugfixes"></a>
### Bugfixes

* hana\_sudoers \- a single SID or data center given as a string is no longer split into characters\.
* hana\_sudoers \- automatic detection of installed SAP HANA SIDs with sap\.sap\_operations\.host\_info now takes effect when hana\_sudoers\_sids is empty\. The role fails if no SID is given or detected\.
* hana\_sudoers \- document hana\_sudoers\_data\_centers as a list of strings\.
* hana\_sudoers \- the role no longer fails while templating the SID list\. It failed in every configuration\, also when hana\_sudoers\_sids was set\.
* hana\_sudoers \- write the records in the format of the Red Hat guide for the SAPHanaSR hook\, including the \"Defaults\!\.\.\. \!requiretty\" exception \([https\://access\.redhat\.com/solutions/6315931](https\://access\.redhat\.com/solutions/6315931)\)\, with file mode 0440\. Records in the previous one\-rule\-per\-command format are removed\.

<a id="new-plugins"></a>
### New Plugins

<a id="filter"></a>
#### Filter

* sap\.sap\_operations\.pcs\_alerts\_from\_cib \- Return cluster alerts from pcs\_cib\_info result
* sap\.sap\_operations\.pcs\_constraints\_from\_cib \- Return constraints from pcs\_cib\_info result
* sap\.sap\_operations\.pcs\_status\_from\_xml \- Parse pacemaker status XML into a dict \(same shape as pcs\_status\_info\)

<a id="v2-17-0"></a>
## v2\.17\.0

<a id="release-summary-1"></a>
### Release Summary

Feature release

<a id="v2-16-0"></a>
## v2\.16\.0

<a id="release-summary-2"></a>
### Release Summary

Feature release

<a id="minor-changes-1"></a>
### Minor Changes

* Add role sapinst\_crl

<a id="v2-15-0"></a>
## v2\.15\.0

<a id="release-summary-3"></a>
### Release Summary

Feature and bugfix release

<a id="minor-changes-2"></a>
### Minor Changes

* Add role saphostagent\_sar to install sap hostagent from SAR receive
* Add sample end to end playbook to install saphostagent
* Fix ansible\-test sanity errors
* Fix downloads on MacOs \(Darwin\)
* Updates to the list of packages to install for role prepare
* Updates to the list of packages to remove for role prepare\_container

<a id="v2-14-0"></a>
## v2\.14\.0

<a id="release-summary-4"></a>
### Release Summary

Feature release

<a id="minor-changes-3"></a>
### Minor Changes

* Add plugins to test for valid hostname and valid fqdn

<a id="v2-13-0"></a>
## v2\.13\.0

<a id="release-summary-5"></a>
### Release Summary

Lifecycle release

<a id="major-changes"></a>
### Major Changes

* Add support for RHEL 10 as controller and managed node

<a id="v2-12-2"></a>
## v2\.12\.2

<a id="release-summary-6"></a>
### Release Summary

Lifecycle release

<a id="minor-changes-4"></a>
### Minor Changes

* Add ansible\.posix collection as dependency

<a id="v2-12-1"></a>
## v2\.12\.1

<a id="release-summary-7"></a>
### Release Summary

Bugfix release

<a id="minor-changes-5"></a>
### Minor Changes

* Do not configure tmpfs in role general\_preconfigure is tmpfs size is zero

<a id="v2-12-0"></a>
## v2\.12\.0

<a id="release-summary-8"></a>
### Release Summary

Lifecycle release

<a id="minor-changes-6"></a>
### Minor Changes

* clarify copyright information in license notice for some files

<a id="v2-11-0"></a>
## v2\.11\.0

<a id="release-summary-9"></a>
### Release Summary

Feature release

<a id="minor-changes-7"></a>
### Minor Changes

* add hana documentation fragment to hdbuserstore module
* add hana documentation fragment to hdbuserstore\_info module
* fix issue in ssfs\_sync role
* move function convert\_string2bool to common module\_utils
* update formatting for module hana\_backup
* update formatting for module hana\_restore
* update formatting for module hdbuserstore
* update formatting for module hdbuserstore\_info

<a id="v2-10-1"></a>
## v2\.10\.1

<a id="release-summary-10"></a>
### Release Summary

License updates

<a id="minor-changes-8"></a>
### Minor Changes

* add LICENSE file to clarify license for role cluster\_preconfigure
* add LICENSE file to clarify license for role firewall
* add LICENSE file to clarify license for role ssfs\_sync
* add LICENSE file to clarify license for role ssh\_keys\_distribute
* add LICENSE file to clarify license for role swpm

<a id="v2-10-0"></a>
## v2\.10\.0

<a id="release-summary-11"></a>
### Release Summary

Feature release

<a id="major-changes-1"></a>
### Major Changes

* add sapinst role
* add swpm\_download\_service role

<a id="minor-changes-9"></a>
### Minor Changes

* add package \'libxcrypt\-compat\' to be installed for general\_preconfigure role for RHEL 8\,
  this package is required by sapinst \(swpm\_download\_service role\)
* update readme for ssfs\_sync role

<a id="v2-9-0"></a>
## v2\.9\.0

<a id="release-summary-12"></a>
### Release Summary

Feature release

<a id="major-changes-2"></a>
### Major Changes

* add hana\_sudoers role

<a id="v2-8-0"></a>
## v2\.8\.0

<a id="release-summary-13"></a>
### Release Summary

Feature release

<a id="major-changes-3"></a>
### Major Changes

* add ssfs\_sync role

<a id="v2-7-0"></a>
## v2\.7\.0

<a id="release-summary-14"></a>
### Release Summary

Feature release and bug fixes

<a id="major-changes-4"></a>
### Major Changes

* add cluster\_preconfigure role
* add firewall role

<a id="minor-changes-10"></a>
### Minor Changes

* fix how suds python library imports are managed for RHEL 9

<a id="v2-6-1"></a>
## v2\.6\.1

<a id="release-summary-15"></a>
### Release Summary

Documentation update

<a id="minor-changes-11"></a>
### Minor Changes

* role download documentation update
* role downloadbasket documentation update
* role general\_preconfigure documentation update
* role prepare documentation update
* role quality documentation update
* role sapcar documentation update

<a id="v2-6-0"></a>
## v2\.6\.0

<a id="release-summary-16"></a>
### Release Summary

Feature release

<a id="major-changes-5"></a>
### Major Changes

* add role sap\_operations

<a id="v2-5-0"></a>
## v2\.5\.0

<a id="release-summary-17"></a>
### Release Summary

Feature release

<a id="major-changes-6"></a>
### Major Changes

* add role subscription\_manager

<a id="v2-4-1"></a>
## v2\.4\.1

<a id="release-summary-18"></a>
### Release Summary

Documentation update

<a id="minor-changes-12"></a>
### Minor Changes

* Documentation update for module host\_info

<a id="v2-4-0"></a>
## v2\.4\.0

<a id="release-summary-19"></a>
### Release Summary

Feature release

<a id="major-changes-7"></a>
### Major Changes

* add role prepare\_container \- this role is intended to be used internally for testing

<a id="v2-3-0"></a>
## v2\.3\.0

<a id="release-summary-20"></a>
### Release Summary

Feature release

<a id="v2-2-0"></a>
## v2\.2\.0

<a id="release-summary-21"></a>
### Release Summary

Feature release

<a id="major-changes-8"></a>
### Major Changes

* add role ssh\_keys\_distribute

<a id="v2-1-0"></a>
## v2\.1\.0

<a id="release-summary-22"></a>
### Release Summary

Feature release

<a id="major-changes-9"></a>
### Major Changes

* add sample\_hana\_present\_e2e playbook to demonstrate how collection content can be used to manage SAP HANA

<a id="minor-changes-13"></a>
### Minor Changes

* download role \- add Darwin \(Macos\, arm64 and x86\_64 architectures\) \- not supported just for testing
* download role \- add missing download username and password parameters to download role
* download role \- fix typos in download role
* download role \- handle checksum checks differently\, role will fail is checksum checks failed
* download role \- improvement role will fail if download destination folder does not exists\, not folder or not writable
* download role \- now by defaults download only one file with latest release date
* download role \- use ansible\.builtin\.uri to download files from SAP SWDC
* enq\_admin\_\* modules \- fix error \- modules failed when lock table is empty
* sapcar role \- add documentation
* sapcar role \- fix issue \- proper handle nested subfolders
* unpack role \- fix issue \- proper handle nested subfolders
* various roles \- LICENSE files are added to several roles to clarify open source license

<a id="v2-0-1"></a>
## v2\.0\.1

<a id="release-summary-23"></a>
### Release Summary

Minor corrections

<a id="minor-changes-14"></a>
### Minor Changes

* me\_downloaditemset\_info add support for ppc64le architecture

<a id="v2-0-0"></a>
## v2\.0\.0

<a id="release-summary-24"></a>
### Release Summary

Lifecycle release

<a id="major-changes-10"></a>
### Major Changes

* clarify what RHEL for SAP versions are supported
* remove support for RHEL 7

<a id="v1-36-1"></a>
## v1\.36\.1

<a id="release-summary-25"></a>
### Release Summary

Bugfix release

<a id="minor-changes-15"></a>
### Minor Changes

* fix how general\_preconfigure role handles reboot
* fix templating issues with general\_preconfigure role
* fix templating issues with hana\_preconfigure role

<a id="v1-36-0"></a>
## v1\.36\.0

<a id="release-summary-26"></a>
### Release Summary

Feature release

<a id="major-changes-11"></a>
### Major Changes

* add role swmp \- to manage SAP SWPM \(download\, install\, uninstall\)

<a id="v1-35-0"></a>
## v1\.35\.0

<a id="release-summary-27"></a>
### Release Summary

Feature release

<a id="v1-34-0"></a>
## v1\.34\.0

<a id="release-summary-28"></a>
### Release Summary

Feature release

<a id="major-changes-12"></a>
### Major Changes

* add role hana\_preconfigure

<a id="v1-33-1"></a>
## v1\.33\.1

<a id="release-summary-29"></a>
### Release Summary

Documentation fix release

<a id="minor-changes-16"></a>
### Minor Changes

* correct release changelog

<a id="v1-33-0"></a>
## v1\.33\.0

<a id="release-summary-30"></a>
### Release Summary

Feature release

<a id="major-changes-13"></a>
### Major Changes

* add filter plugin \- me\_aliases
* add role sapcar \- role will manage SAPCAR installation
* fix issue with download role \- os\_system was handled incorrectly
* make role download download only one file by default with latest change date

<a id="v1-32-0"></a>
## v1\.32\.0

<a id="release-summary-31"></a>
### Release Summary

Feature release

<a id="major-changes-14"></a>
### Major Changes

* add role general\_preconfigure

<a id="v1-31-1"></a>
## v1\.31\.1

<a id="release-summary-32"></a>
### Release Summary

Feature release

<a id="minor-changes-17"></a>
### Minor Changes

* add feedback form

<a id="v1-31-0"></a>
## v1\.31\.0

<a id="release-summary-33"></a>
### Release Summary

Feature release

<a id="major-changes-15"></a>
### Major Changes

* add \'commands\' show\_c and show\_w as mandated by GPL\-3\.0 license

<a id="v1-30-3"></a>
## v1\.30\.3

<a id="release-summary-34"></a>
### Release Summary

Bugfix release

<a id="minor-changes-18"></a>
### Minor Changes

* fix issue with swdc\_auth\_info plugin \- now can download SAP software from CDN as well \(example SAP HANA\)
* reorganize sap\.sap\_operations\.download role to accommodate for changes in swdc\_auth\_info plugin

<a id="v1-30-2"></a>
## v1\.30\.2

<a id="release-summary-35"></a>
### Release Summary

Lifecycle release

<a id="minor-changes-19"></a>
### Minor Changes

* update collection readme file as per recommendations from Ansible Partners organization

<a id="v1-30-1"></a>
## v1\.30\.1

<a id="release-summary-36"></a>
### Release Summary

Bugfix release

<a id="minor-changes-20"></a>
### Minor Changes

* add additional checks to roles sapjvm and cloudconnector to detect if download failed
* add eula parameters to roles sapjvm and cloudconnector
* replace ansible\.builtin\.yum with ansible\.builtin\.dnf

<a id="v1-30-0"></a>
## v1\.30\.0

<a id="release-summary-37"></a>
### Release Summary

Feature release

<a id="major-changes-16"></a>
### Major Changes

* role \- download \- download SAP software from SWDC
* role \- downloadbasket \- download SAP SWDC download basket content

<a id="minor-changes-21"></a>
### Minor Changes

* fix issue with missing python3\-suds package on RHEL 9

<a id="v1-29-0"></a>
## v1\.29\.0

<a id="release-summary-38"></a>
### Release Summary

Feature release

<a id="v1-28-0"></a>
## v1\.28\.0

<a id="release-summary-39"></a>
### Release Summary

Feature and bugfix release

<a id="major-changes-17"></a>
### Major Changes

* add role powershell \- to manage powershell installation
* add role quality \- run SAP quality checks on Azure hosts

<a id="minor-changes-22"></a>
### Minor Changes

* fix issue with host\_info module
* hana role \- add functionality to find hdblcm executable\, otherwise role fails in some scenarios
* unpack role \- fix issue \- when no files where unpacked role fails

<a id="v1-27-0"></a>
## v1\.27\.0

<a id="release-summary-40"></a>
### Release Summary

Feature release

<a id="minor-changes-23"></a>
### Minor Changes

* Add tags to collection metadata
* Update collection description

<a id="v1-26-0"></a>
## v1\.26\.0

<a id="release-summary-41"></a>
### Release Summary

Feature release

<a id="v1-25-0"></a>
## v1\.25\.0

<a id="release-summary-42"></a>
### Release Summary

Feature release

<a id="v1-24-0"></a>
## v1\.24\.0

<a id="release-summary-43"></a>
### Release Summary

Feature release

<a id="v1-23-1"></a>
## v1\.23\.1

<a id="release-summary-44"></a>
### Release Summary

Documentation release

<a id="major-changes-18"></a>
### Major Changes

* Added documentation website docs\.galaxy\.saponrhel\.org

<a id="v1-23-0"></a>
## v1\.23\.0

<a id="release-summary-45"></a>
### Release Summary

Maintenance release

<a id="major-changes-19"></a>
### Major Changes

* minimal ansible version supported is 2\.15

<a id="v1-22-1"></a>
## v1\.22\.1

<a id="release-summary-46"></a>
### Release Summary

Documentation release

<a id="minor-changes-24"></a>
### Minor Changes

* generate CHANGELOG in MD format
* move CHANGELOG to docs folder for better visibility

<a id="v1-22-0"></a>
## v1\.22\.0

<a id="release-summary-47"></a>
### Release Summary

Feature release

<a id="v1-21-0"></a>
## v1\.21\.0

<a id="v1-20-0"></a>
## v1\.20\.0

<a id="release-summary-48"></a>
### Release Summary

Feature release

<a id="major-changes-20"></a>
### Major Changes

* Add role cf \- to manage Cloud Foundry cli

<a id="v1-19-0"></a>
## v1\.19\.0

<a id="release-summary-49"></a>
### Release Summary

Feature release

<a id="major-changes-21"></a>
### Major Changes

* Add role cloudconnector

<a id="v1-18-0"></a>
## v1\.18\.0

<a id="v1-17-0"></a>
## v1\.17\.0

<a id="release-summary-50"></a>
### Release Summary

Feature release

<a id="major-changes-22"></a>
### Major Changes

* Add role sapjvm

<a id="v1-16-0"></a>
## v1\.16\.0

<a id="v1-15-1"></a>
## v1\.15\.1

<a id="release-summary-51"></a>
### Release Summary

Bugfix release

<a id="minor-changes-25"></a>
### Minor Changes

* Update documentation for several modules

<a id="v1-15-0"></a>
## v1\.15\.0

<a id="release-summary-52"></a>
### Release Summary

Feature release

<a id="major-changes-23"></a>
### Major Changes

* Add role hana

<a id="v1-14-1"></a>
## v1\.14\.1

<a id="release-summary-53"></a>
### Release Summary

Bug fix release

<a id="minor-changes-26"></a>
### Minor Changes

* Fix ansible\-lint errors
* Fix bug with hana\_update role

<a id="v1-14-0"></a>
## v1\.14\.0

<a id="v1-13-0"></a>
## v1\.13\.0

<a id="release-summary-54"></a>
### Release Summary

Feature release

<a id="major-changes-24"></a>
### Major Changes

* Add ABAP transport management modules

<a id="v1-12-0"></a>
## v1\.12\.0

<a id="release-summary-55"></a>
### Release Summary

Feature release

<a id="v1-11-0"></a>
## v1\.11\.0

<a id="release-summary-56"></a>
### Release Summary

Feature release

<a id="minor-changes-27"></a>
### Minor Changes

* Add role pcs\_config\_checks

<a id="v1-10-0"></a>
## v1\.10\.0

<a id="release-summary-57"></a>
### Release Summary

Feature release

<a id="v1-9-1"></a>
## v1\.9\.1

<a id="release-summary-58"></a>
### Release Summary

Bug fix release

<a id="minor-changes-28"></a>
### Minor Changes

* Fix bug with hana\_update role
* Remove version checks for hana\_update role

<a id="v1-9-0"></a>
## v1\.9\.0

<a id="release-summary-59"></a>
### Release Summary

Lifecycle release

<a id="major-changes-25"></a>
### Major Changes

* Add \'all\' and \'any\' filter and test plugins
* Add ansble modules to get pacemaker status and configuration
* Add pcs\_cluster\_property\_mapping filter plugin
* Add pcs\_resources filter plugins
* Add plugins to manage SAP licenses with saplikey program\.
* Clarify ansible\-core versions supported by the collection

<a id="v1-3-2"></a>
## v1\.3\.2

<a id="release-summary-60"></a>
### Release Summary

Bugfix release

<a id="minor-changes-29"></a>
### Minor Changes

* Resolve sanity errors for python 2\.7 and lower versions of python 3

<a id="v1-3-1"></a>
## v1\.3\.1

<a id="release-summary-61"></a>
### Release Summary

Bugfix release

<a id="minor-changes-30"></a>
### Minor Changes

* Resolve syntax issues with hana\_update role

<a id="v1-3-0"></a>
## v1\.3\.0

<a id="release-summary-62"></a>
### Release Summary

Feature release

<a id="minor-changes-31"></a>
### Minor Changes

* Add functionality to release different content to AAP and Ansible galaxy
* Clarify collection license
* Collection license applied is GPL\-3\.0\-only

<a id="v1-2-2"></a>
## v1\.2\.2

<a id="release-summary-63"></a>
### Release Summary

Feature release

<a id="minor-changes-32"></a>
### Minor Changes

* Small changes to role argument\_specs \- fixes documentation linting errors

<a id="v1-2-1"></a>
## v1\.2\.1

<a id="release-summary-64"></a>
### Release Summary

Feature release

<a id="minor-changes-33"></a>
### Minor Changes

* Collection automatically uploaded to Ansible Galaxy and AAP

<a id="v1-2-0"></a>
## v1\.2\.0

<a id="release-summary-65"></a>
### Release Summary

Feature release

<a id="major-changes-26"></a>
### Major Changes

* Introduction of NW RFC modules to connect to manage SAP ABAP system with Ansible

<a id="v1-1-2"></a>
## v1\.1\.2

<a id="release-summary-66"></a>
### Release Summary

Bug Fix Release

<a id="minor-changes-34"></a>
### Minor Changes

* Fix issue with role prepare

<a id="v1-1-1"></a>
## v1\.1\.1

<a id="release-summary-67"></a>
### Release Summary

Bug Fix Release

<a id="minor-changes-35"></a>
### Minor Changes

* Fix issue with module host\_info \- module failed if SAP HANA databases installed \(incorrect indexing\)
* Licensing clarification in the README\.md file
* add bindep\.txt to collection
* role prepare will not fail for non RedHat distributions \(role will do nothing\)

<a id="v1-1-0"></a>
## v1\.1\.0

<a id="release-summary-68"></a>
### Release Summary

Feature Release

<a id="v1-0-5"></a>
## v1\.0\.5

<a id="release-summary-69"></a>
### Release Summary

Bug fix release

<a id="minor-changes-36"></a>
### Minor Changes

* Documentation added for roles <em class="title-reference">hana\_update</em> and <em class="title-reference">prepare</em>

<a id="v1-0-4"></a>
## v1\.0\.4

<a id="release-summary-70"></a>
### Release Summary

Two roles are added <em class="title-reference">hana\_update</em> and <em class="title-reference">prepare</em>

<a id="major-changes-27"></a>
### Major Changes

* Role hana\_update \- update SAP HANA system
* Role prepare \- prepare RHEL hosts to run collection content

<a id="minor-changes-37"></a>
### Minor Changes

* GitHub action to publish collection

<a id="v1-0-3"></a>
## v1\.0\.3

<a id="release-summary-71"></a>
### Release Summary

Using changelog fragments to build collection changelog\.

<a id="minor-changes-38"></a>
### Minor Changes

* Improvements in the collection build and publish process\.
* Now using automatic generation of collection changelogs with fragments\.

<a id="v1-0-2"></a>
## v1\.0\.2

<a id="release-summary-72"></a>
### Release Summary

First release of SAP Operations collection\.

<a id="major-changes-28"></a>
### Major Changes

* parameter\_info \- module to fetch parameter information\.
* sap\_kernel\_update \- SAP kernel update role\.
* service \- module to manage SAP HANA services\.
* system  \- module to manage SAP system\.
* system\_info \- module to fetch SAP system information\.

<a id="v1-0-0"></a>
## v1\.0\.0

<a id="release-summary-73"></a>
### Release Summary

First release of SAP Operations collection\.

<a id="major-changes-29"></a>
### Major Changes

* parameter\_info \- module to fetch parameter information\.
* sap\_kernel\_update \- SAP kernel update role\.
* service \- module to manage SAP HANA services\.
* system  \- module to manage SAP system\.
* system\_info \- module to fetch SAP system information\.
