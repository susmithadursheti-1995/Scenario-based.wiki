## Q: You have a web application running on an Azure Virtual Machine, and you want to ensure high availability and fault tolerance. How can you achieve this?

To achieve high availability and fault tolerance for a web application running on an Azure Virtual Machine, you can use Availability Sets or Availability Zones. Availability Sets distribute your VMs across fault domains and update domains, ensuring that your application remains available even if there are hardware or software failures. Availability Zones take this a step further by providing physically separate data centers within a region, offering even higher levels of fault tolerance.

In Azure, an Availability Set is a grouping of virtual machines that ensures high availability by distributing VMs across multiple hardware nodes within a single datacentre

Availability Zones (AZs) are physically isolated locations within a cloud region, designed to enhance availability and fault tolerance.