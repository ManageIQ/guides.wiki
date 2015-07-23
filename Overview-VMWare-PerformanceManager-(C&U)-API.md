# PerformanceManager Object

ManageIQ uses the [VMWare PerformanceManager](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/vim.PerformanceManager.html) to collect Capacity and Utilization data.
The PerformanceManager object manages collected performance statistics from various
entities such as:

* hosts
* virtual machines
* clusters
* resource pools

# VMWare's _**Unintuitive**_ Terms Defined:

VMWare's PerformanceManager Object is described using unintuitive terminology. Below is an attempt to clarify.

### Performance Providers:
***
Managed entities capable of returning performance data.  

**AKA:**  The _Object_ Performance data is being collected from.

### Performance Counter:
***
A name of a unit of collectable information, represented by a **CounterID**

  **AKA:** The _Name_ of the Performance data being collected.

  **ConterID**
  Can be an integer or a dotted string notation "group.name.type" e.g. cpu.usage.min

### Performance Metric:
***
The information being collected, represented by a **MetricID**

  **AKA:** The Performance _Data_ being collected.

  **MetricID**
Identifies a "Performance Metric" consists of:

* ConterID - name
* InstanceID - instance, e.g.: CPU "0" or disk "A"

### Performance Counter Categories:
***

Each _Performance Counter_ contains information in the following categories

* unit (e.g. milliseconds, kilobytes) 
* description
* type (delta, absolute, rate...)
* rollup type (average, min, max, summation)
* level (min at which "Performance Counter" will be collected by VirtualCenter)

### Performance Counter Values
***

Each Performance Counter is described by _Group Name_**.**_Instance_**.**_Counter Name_  

e.g.: For group CPU:
* CPU.3.usage.unit
* CPU.3.usage.description
* CPU.3.usage.type
* CPU.3.usage.rollup type
* CPU.3.usage.level

### The performance counters categories:
***

Tables showing the _name_, _collection level_, _categories_, and _values_ for counters:
* [CPU](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/cpu.html)
* [ResCpu](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/cpu2.html)
* [Memory](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/mem.html)
* [Network](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/network.html)
* [Disk](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/disk.html)
* [System](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/system.html)
* [ClusterServices](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/clusterService.html)

### ThePerformanceManager Object API used by ManageIQ 
***
ManageIQ interfaces with the VMWare SOAP API via the _pending_ [VMWareWebServices](https://github.com/ManageIQ/manageiq/tree/master/gems/pending/VMwareWebService) gem. _Pending_ because it is not yet released to Rubygems.org
