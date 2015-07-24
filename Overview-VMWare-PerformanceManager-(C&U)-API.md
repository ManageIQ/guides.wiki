##### Table of Contents        
[VMWare PerformanceManage Object](#PerformanceManagerObject)
[ManageIQ VMWare Cap & U Usage Overview](#ManageIQ_Usage)

# ManageIQ access to VMWare Cap & U Data
***
ManageIQ accesses the VMWare Capacity and Utilization date through the VMWare SOAP API via the _pending_ [VMWareWebServices](https://github.com/ManageIQ/manageiq/tree/master/gems/pending/VMwareWebService) gem. _Pending_ because it is not yet released to Rubygems.org  

The VMWare SOAP API used to access Cap & U data is exposed throught the VMWare PerformanceManager Object.

<a name="PerformanceManager_Object"/>
# [VMWare PerformanceManage Object](#PerformanceManagerObject)

ManageIQ uses the [VMWare PerformanceManager](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/vim.PerformanceManager.html) to collect Capacity and Utilization data.
The PerformanceManager object manages collected performance statistics from various
entities such as:

* hosts
* virtual machines
* clusters
* resource pools

  ## VMWare's _**Unintuitive**_ Terms Defined:

  VMWare's PerformanceManager Object is described using unintuitive terminology. Below is an attempt to clarify.

  ### Performance Providers:
  ***
  Managed entities capable of returning performance data.  

  **AKA:**  The _Object_ data is being collected from.

  ### Performance Counter:
  ***
  A name of a unit of collectable information, represented by a **CounterID**

  **AKA:** The _Name_ of the data being collected.

  **ConterID**
  Can be an integer or a dotted string notation "group.name.type" e.g. cpu.usage.min

  ### Performance Metric:
  ***
  The information being collected, represented by a **MetricID**

  **AKA:** The _Data_ being collected.

  **MetricID**
  Identifies a "Performance Metric" consists of:

  * ConterID - name
  * InstanceID - instance, e.g.: CPU "0" or disk "A"

  ### Performance Counter Categories:
  ***

  Every _Performance Counter_ contains the following fields:

  * unit (e.g. milliseconds, kilobytes) 
  * description
  * type (delta, absolute, rate...)
  * rollup type (average, min, max, summation)
  * level (min at which "Performance Counter" will be collected by VirtualCenter)

  ### Performance Counter Values
  ***

  Each Performance Counter is described using the format:
  <_group name_> **.** <_instance_> **.** <_counter name_>  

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
  * [ClusterServices](https://www.vmware.com/support/developer/vc-sdk/visdk25pubs/ReferenceGuide/clusterServices.html)

<a name="ManageIQUsage"/>
# [ManageIQ VMWare Cap & U Usage Overview](#ManageIQUsage)

  ## Acreonyms that show up in the code

  * **CI** Configuration Item
    * A single entity manage by a configuration management system
  * **VIM** Virtual Infrastructure Methodology
    * A VMWare concept encompassing both their Best Practices methodology and a tool set. **VIM** is pervasive in VMWare documentation and both VMWare and MiQ code.
    * **e.g.:** The MiQ Performance Metrics Capture methods for VMWare are found in file [vim.rb](https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture/vim.rb)
  * **MOR** Manage Object Reference
    * A VMWare term used to refer to reference a server-side Managed Object.
  * **EMS** External Management System
    * **EMS** ~= **MOR**



VMWare C&U

Counters
https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture.rb
https://github.com/ManageIQ/manageiq/tree/master/app/models/metric/ci_mixin/capture
https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture/vim.rb#L15




 begin
      @perf_vim = self.ext_management_system.connect
      @perf_vim_hist = @perf_vim.getVimPerfHistory


we collect "preformance mangager" 




https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture/vim.rb#L34
 def perf_collect_metrics_vim(interval_name, start_time = nil, end_time = nil)

https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture/vim.rb#L46


realtime data is every 20 seconds
MiQ rolls up the realtime data

vmware also does hourly data.
their realitime data is only historied for a couple hours
so if MiQ goes down we need to get the vmware hourly data


get Counters
https://github.com/ManageIQ/ovirt_metrics/blob/master/lib/ovirt_metrics/column_definitions.rb#L7o

For RHEVm we store the C&U data 
counter_key == <counter value>_<description>_<state type>_<rollup type>

counter value == category
description  == 
state type 
rollup type


First Capture 
THen build request


perf_capture_intervals
  https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture/vim.rb#L45

perf_capture_counters
  https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture/vim.rb#L46

perf_build_query_params
  https://github.com/ManageIQ/manageiq/blob/master/app/models/metric/ci_mixin/capture/vim.rb#L47

Counters_by_mor_ {
  "counter-1234" => {"cpu_usage_readl_}
  "counter-4567" => {"....
}

Counters_value_by_mor_and_ts => {
  "counter-1234" => {"cpu_usage_readl_}
  "counter-4567" => {"....
}

