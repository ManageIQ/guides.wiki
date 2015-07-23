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

### Performance Group:
A collection of "Performance Counters"

Supported counter groups are:
* cpu
* memory
* network
* disk
* system
* rescpu
* drs

### Performance Counter Categories:

Each "Performance Counter" contains information in the following categories

* unit (e.g. milliseconds, kilobytes) 
* description
* type (delta, absolute, rate...)
* rollup type (average, min, max, summation)
* level (min at which "Performance Counter" will be collected by VirtualCenter)

### Performance Counter Values

Each Performance Counter is described by _Group Name_**.**_Instance_**.**_Counter Name_  

e.g.: For group CPU:
* CPU.3.usage.unit
* CPU.3.usage.description
* CPU.3.usage.type
* CPU.3.usage.rollup type
* CPU.3.usage.level

The performance counters and categories for each counter data object type are listed in the tables associated with the following links:

    CPU
    ResCpu
    Memory
    Network
    Disk
    System
    ClusterServices 
