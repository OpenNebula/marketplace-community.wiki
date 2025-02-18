# Lithops OneFlow Service

The Lithops OneFlow Service Template provides a way of deploying a Lithops environment using OpenNebula's compute backend and MinIO as a storage bakend. This template will deploy a kubernetes cluster based on [OneKE appliance](https://github.com/OpenNebula/one-apps/wiki/oneke_intro) with a storage role based on [MinIO appliance](https://github.com/OpenNebula/one-apps/wiki/minio_intro) and a lithops role that has a preinstalled [Lithops](https://github.com/OpenNebula/lithops), currently using branch f-569, with the configuration defined by the templates.

The following roles are defined:

* **vnf**: Virtual Router that will configure access between the different components. Based on OneKE.
* **master**: Role for the master node of the k8s cluster. Based on OneKE.
* **worker**: Role for the worker nodes of the k8s cluster. Based on OneKE.
* **minio**: MinIO storage backend. It can be configured as Single-Node or Multi-Node following MinIO appliance's documentation.
* **lithops**: Ubuntu based VM template with a preconfigured working Lithops installation, that will be configured to use the k8s cluster as compute backend and the MinIO server as storage backend.

## Downloading and Deploying Lithops Service Template

1. Download the `Lithops Service Template` appliance from the OpenNebula Community Marketplace:

   ```shell
   $ onemarketapp export 'Lithops Service Template' 'Lithops Service Template' --datastore default
   ```
2. Adjust Lithops Service Template to your needs. Add the necessary additional drives to the MinIO template as documented in the [MinIO -Quick Start](https://github.com/OpenNebula/one-apps/wiki/minio_quick) guide. You can also set the CPU and RAM for the VMs in each role.
3. Configure networks for the Lithops Service Template, by selecting the OpenNebula existing private and public networks that the service will use. 
4. Configure role MinIO parameters to match your needs, following MinIO appliance documentation for Single-Node or Multi-Node deployments.
5. Instantiate the Flow service:
   
   ```shell
   $ oneflow-template instantiate 'Lithops Service Template' /tmp/LithopsService-instantiate
   ```
6. Access the Lithops role instance connecting through the public NIC of the vr role VM.
   ```shell
   $ ssh -A -J root@vr-public-ip root@lithops-private-ip
   ```

## Requirements

* OpenNebula version: >= 6.8
* [OneFlow](https://docs.opennebula.io/stable/management_and_operations/multivm_service_management/overview.html) and [OneGate](https://docs.opennebula.io/stable/management_and_operations/multivm_service_management/onegate_usage.html) for multi-node orchestration.