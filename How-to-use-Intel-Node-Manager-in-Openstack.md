This Wiki is used to show how we can use Intel Node Manager in Openstack.
First, it will give a brief introduction to Intel Node Manager;
then it will describe how we can leverage these features in Openstack.

# Introduction of Node Manager

Intel Node Manager is a server management technology that allows management software to accurately monitor and control the platform’s power and thermal behaviors through industry defined standards: [Intelligent Platform Management Interface(IPMI)](http://www.intel.com/content/www/us/en/servers/ipmi/ipmi-home.html) and [Datacenter Manageability Interface (DCMI)](http://www.intel.com/content/www/us/en/data-center/dcmi/data-center-manageability-interface.html).

It allows the administrator of IT to monitor the power and thermal behaviors of servers and make reasonable operation or policy according to the real-time power/thermal status of data center. Using Intel Node Manager,the power and thermal information of these servers can be used to improve overall data center efficiency and maximize overall data center usage. Data center managers can maximize the rack density with the confidence that rack power budget will not be exceeded. During a power or thermal emergency, Intel Node Manager can automatically limit server power consumption and send alert to administrators via the pre-defined policy.

The features of Intel Node Manager been used in OpenStack can be described as following.

1) **Monitor power/temperature**

•	Collect the power/thermal information via IPMI command. It also can collect data of each subsystem, such as CPU, Memory or I/O.

2) **Make policy based on power/thermal.**

•	Pre-defined policy can be made based on power/thermal data.

•	We can set power budget for the server, if power exceeds the threshold, frequency of CPU will decrease to bring power consumption down. (It is also called "Power Capping").

•	Policy also can be made for the power/thermal emergency, if the data exceed threshold, the pre-defined operation will executed, such as shut down server or decrease CPU frequency or send alert, etc.

![Power capping](https://wiki.openstack.org/w/images/1/1c/Power_capping.png)

# How to use Node Manager in Openstack

## Nova
One of reasonable usage of Node Manager in Openstack is for Nova, nova-scheduler.
For now, nova collects some information for scheduler, CPU/Memory. But that may be not enough. Power/temperature can also be used to describe the status of a compute node and Filter/Weight can be made according to the power/temperature information. 

For example, when scheduler need to choose one compute node to launch new instance and the power of the nodes are collected as 100Watts, 120Watts and 150Watts. To balance the power consumption of all nodes, a filter can be made to remove the node with highest power; or to save power, remove the lowest node. That depends on users. 

Another example is that users can set the power threshold for the servers in the data center, 200Watts, for example, then the power consumption higher than 200 is filtered when scheduler choose the available nodes.

Weight can be made for the scheduler via power information. To balance power consumption, higher power node gets lower weight, or higher power node gets higher weight to save power.

The temperature information can be used for the scheduler in the same manner.

![Example of filter/weight](https://wiki.openstack.org/w/images/6/6f/Weight.png)

## ceilometer
Another usage is for ceilometer. Power/temperature status of servers or whole data center can be finding out in ceilometer. (More details is needed)

Policy can be made ad load from configure file(Just take an example, other solutions can be provide either) and threshold/operations can be set. When the power/temperature exceed the threshold, alert message will be send out and showed in the UI of ceilometer or dashboard. Pre-defined operation will be adopted also.


## Steps to enable Node Manager

###Configurations for Ceilometer

* Install ipmitool on all compute nodes.

        _$ sudo yum install ipmitoo_

* Install OpenStack Ceilometer on all the controller & compute nodes.

* Modification on OpenStack Ceilometer source code.

we found that OpenStack Ceilometer fails to collect power/ thermal data of compute nodes because Ceilometer is not able to get the proper slave and channel addresses for ipmitool to execute raw command. To solve this problem, we redefine the method NodeManager. discover_slave_channel in ceilometer/ipmi/platform/ intel_node_manager.py. The following the source code of the method NodeManager. discover_slave_channel defined by ourselves.

    class NodeManager(object):
    def discover_slave_channel(self):
        """Discover target slave address and channel number."""
        slave_address = '0x2c'
        channel = '0x06'
        # String of channel and slave_address
        self.channel_slave = '-b ' + channel + ' -t ' + slave_address

Note that we just set the addresses of slave and channel to constant values. This is just a temporary solution. 

* Configuration

One can set the frequency of the Ceilometer service collecting power/ thermal data from compute nodes by chaning the value of meter_source interval in /etc/ceilometer/ pipeline.yaml. For example, we set that value as follow.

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

To enable filters for PTAS, we don’t query power/thermal data via Ceilometer API directly. Since Ceilometer API service would query the database, which costs quite a long time. To achieve high efficiency, we establish a periodic task in Nova TXT service, which would get the latest power/thermal information from Ceilometer API service periodically. The PTAS filters get power/thermal from Nova TXT service.

* Adjustments on source code

Briefly speaking, we should integrate the Nova TXT module and include HostPowerFilter and HostTemperatureFilter into Nova Scheduler module.

* Configurations

The following configurations shound be contained in /etc/nova/nova.conf.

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

* (Re)start Nova TXT services on all compute nodes and (re)start nova service on controller node.
