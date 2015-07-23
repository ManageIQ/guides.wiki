# PerformanceManager Object

ManageIQ uses the [VMWare PerformanceManager](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/vim.PerformanceManager.html) to collect Capacity and Utilization data.
The PerformanceManager object manages collected performance statistics from various
entities such as:
* hosts
* virtual machines
* clusters
* resource pools

# VMWare's _**Unintuitive**_ Terms Defined:

VMWare's PerformanceManager Object is described using unintuitive terminology. Some of which is:

### Performance Providers:
***
Managed entities capable of returning performance data.  


**AKA:**  The _Object_ Performance data is being collected from.

### Performance Counter:
***
A unit of collectable information, represented by a **CounterID**

  **ConterID**
  Can be an integer or a dotted string notation "group.name.type" e.g. cpu.usage.min

  **AKA:** The Performance _Data_ being collected.

  **ConterID**
  An integer that identifies a `Performance Counter`. Represented with dotted string notation "group.name.type" e.g. cpu.usage.min

### Performance Metric:
The Data Collected

### MetricID
Integer that identifies a "Performance Metric"
consists of:

* ConterID - Integer that Identifies a "Performance Counter"
* InstanceID - Name of the instance, e.g.: CPU "0" or disk "A"  Could be multiple InstanceIDs

### Performance Group:
A collection of "Performance Counters"

Supported counter groups are: cpu, memory, network, disk, system, rescpu and drs

### Performance Counter Categories:

Each "Performance Counter" contains information in the following categories

* unit
* description
* type (delta, absolute, rate...)
* rollup type (average, min, max, summation)
* level (min at which "Performance Counter" will be collected by VirtualCenter)


### Background Information
* [[Get Up to Speed]]
* [[Build Process and Versions and Puddles and BZs]]
 