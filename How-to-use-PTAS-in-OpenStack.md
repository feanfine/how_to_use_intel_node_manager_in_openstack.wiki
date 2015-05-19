This Wiki is used to show how we can use PTAS features in OpenStack.
First, it will give a brief introduction to Intel® Node Manager;
then it will describe how we can leverage these features in OpenStack.

# Introduction to Node Manager

Intel Node Manager is a server management technology that allows management software to accurately monitor and control the platform’s power and thermal behaviors through industry defined standards: [Intelligent Platform Management Interface(IPMI)](http://www.intel.com/content/www/us/en/servers/ipmi/ipmi-home.html) and [Datacenter Manageability Interface (DCMI)](http://www.intel.com/content/www/us/en/data-center/dcmi/data-center-manageability-interface.html).

It allows the IT administrator to monitor the power and thermal behaviors of servers and make reasonable operation or policy decisions according to the real-time power/thermal status of the data center. Using Intel Node Manager,the power and thermal information of these servers can be used to improve overall data center efficiency and maximize overall data center usage. Data center managers can maximize the rack density with the confidence that rack power budget will not be exceeded. During a power or thermal emergency, Intel Node Manager can automatically limit server power consumption and send an alert to administrators via the pre-defined policy.

The Intel Node Manager features used in OpenStack can be described as follows:

1) **Monitor power/temperature**

•	Collect  power/thermal information via the IPMI command. It also can subsystem data, such as CPU, Memory or I/O.

2) **Make policy based on power/thermal data**

•	Pre-defined policy can be made based on power/thermal data.

•	We can set power budget for the server, iand if power exceeds the threshold, CPU frequency will decrease to bring power consumption down. (This is also called "Power Capping").

•	Policy also can be made for tany power/thermal emergency. If the data exceeds the threshold, the pre-defined operation will be executed, such as shutting down the server, decreasing CPU frequency or sending alert, etc.

![Power capping](https://wiki.openstack.org/w/images/1/1c/Power_capping.png)

# How to use PTAS in OpenStack

## Nova
One reasonable usage of Node Manager in OpenStack is for Nova, nova-scheduler.
For now, Nova collects some information for scheduler, such as CPU/Memory utilization. But that may be not enough. Power/temperature can also be used to describe the status of a compute node and Filter/Weight can be made according to the power/temperature information. 

For example, consider this scenario: Scheduler needs to choose one compute node to launch a new instance and the node power is collected as 100 watts, 120 watts and 150 watts. To balance the power consumption of all nodes, a filter can be made to remove the node with highest power; or to save power, remove the lowest node. That depends on user preference. 

Another example is that the power threshold for the servers in the data center could be set at 200Watts, for example, any power consumption higher than 200 watts is filtered when scheduler chooses the available nodes.

Weight can be made for the scheduler via power information. To balance power consumption, the higher power node gets a lower weight, or the higher power node gets a higher weight to save power.

Scheduler can use the temperature information in the same manner.

![Example of filter/weight](https://wiki.openstack.org/w/images/6/6f/Weight.png)

## Ceilometer
Another usage is for Ceilometer. Power/temperature status of servers can be a center can be captured in ceilometer. (More detail is needed)

Policy can be made to add load from settings in a configuration file that specifies thresholds or certain operations. When the power/temperature exceeds the threshold, an alert message will be sent out and displayed in the UI of ceilometer or dashboard. Pre-defined operations will be adopted also.

Note: For now, Ceilometer in OpenStack kilo version supports user defined alarm.

## Steps to enable PTAS

###Configurations for Ceilometer

* Install ipmitool on all compute nodes.

        _$ sudo yum install ipmitoo_

* Install OpenStack Ceilometer on all the controller and compute nodes.

* Modify OpenStack Ceilometer source code.

We found that OpenStack Ceilometer fails to collect power/ thermal data of compute nodes because Ceilometer is not able to get the proper slave and channel addresses for ipmitool to execute raw commands. To solve this problem, we redefine the method NodeManager. discover_slave_channel in ceilometer/ipmi/platform/ intel_node_manager.py. See sample source code of the method NodeManager. discover_slave_channel defined.

    class NodeManager(object):
    def discover_slave_channel(self):
        """Discover target slave address and channel number."""
        slave_address = '0x2c'
        channel = '0x06'
        # String of channel and slave_address
        self.channel_slave = '-b ' + channel + ' -t ' + slave_address

Note that we just set the addresses of slave and channel to constant values. This is a temporary solution. 

* Configuration

You can set the frequency of the Ceilometer service collecting power/ thermal data from compute nodes by changing the value of meter_source interval in /etc/ceilometer/ pipeline.yaml. For example, we set that value as follows.

    sources:
        - name: meter_source
          interval: 60
          meters:
              - "*"
    …

In the example above, we set the meter_source interval to be 60 (the default value is 600), so that the power/thermal data is collected every 1 minute.

* (Re)start Ceilometer API and Ceilometer Collector services on controller node.

* (Re)start Ceilometer Agent IPMI service on compute nodes.

* Check whether the Ceilometer services work as expected via the following command.

    _$ Ceilometer sample-list_

###Configurations for Nova

To enable filters for PTAS, we don’t query power/thermal data via  the Ceilometer API directly. Since Ceilometer API service would query the database, which could take quite a long time. To achieve high efficiency, we establish a periodic task in Nova TXT service, which would get the latest power/thermal information from Ceilometer API service periodically. The PTAS filters get power/thermal from Nova TXT service.

* Adjustments on source code

Briefly speaking, we should integrate the Nova TXT module and include HostPowerFilter and HostTemperatureFilter into Nova Scheduler module.

* Configurations

The following configurations should be contained in /etc/nova/nova.conf.

    [DEFAULT]
    scheduler_default_filters=RetryFilter,AvailabilityZoneFilter,
    RamFilter,ComputeFilter,ComputeCapabilitiesFilter,ImagePropertiesFilter,
    CoreFilter,HostPowerFilter,HostTemperatireFilter

    host_power_threshold=500
    host_temperature_threshold=100

    [ceilometer]
    cafile = /opt/stack/data/ca-bundle.pem
    url = http://$YOUURL:8777
    project_domain_id = default
    admin_tenant_name = $YOUR_ADMIN_TENANT_NAMW
    user_domain_id = default
    admin_password = $YOUR_ADMIN_PASSWORD
    admin_username = nova
    admin_auth_url = http://$YOUR_AUTH_URL:35357

* (Re)start Nova TXT services on all compute nodes and (re)start nova service on the controller node.
