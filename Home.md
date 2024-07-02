### Demo steps

* Deploy JCNR on the vRAN node Kubernetes cluster using JCNR helm charts.

* Verify that the JCNR instance deployed in the last step is registered with itential IAG that was automated by the JCNR post-install hook.

* Verify the JCNR day-0 configuration and test for the JCNR instance connectivity from itential gateway.

* JCNR Day-1 configuration workflow: The goal of the Day-1 workflow is to make sure that the vRAN node through the JCNR has underlay connectivity to the mobile xHAUL network and remote data-center endpoints. This workflow will configure IGP, BGP and SR-MPLS ( required for VPN services ). Following are the steps
	 * [ ] Trigger the Day-1 task from itential cloud.
	 * [ ] Enter the values for core-facing interface, interface ip address, local loopback adderss, route-reflector loopback address and the SR-MPLS node id.
	 * [ ] Ensure that workflow is successfully completed with all post-checks have passed successfully. Look for the task completion notification message for success/failure status and also verify the connectivity status on the JCNR instance ( optional ... just in case)
	 * [ ] End of the workflow

* JCNR Day-2 configuration workflow: This workflow will provision on top of where we left in the previous step. In this workflow a Layer-3 VPN instance will be provisioned on the JCNR vCSR instance with CE ( RU ) facing interface as the PE-CE interface inside the VPN ( Think of this as a OAM/M-Plane VRF in the vRAN deployment use case). In a real deployment the PE-CE link could also be a DPDK vhost virtual interface that will connect the vDU instance to the JCNR L3VPN VRF for midhaul ( F1C, F1U and OAM ) traffics.
	 * [ ] Trigger the Day-1 task from itential cloud.
	 * [ ] Enter the values for VPN name, PE-CE interface, PE-CE interface local and remote ipv4 addresses ( used for PE-CE eBGP peering), VRF route-target. And here we also provide the remote VPN prefixes that will be checked in the VRF routing table as part of the post-check verification.
	 * [ ] Ensure that workflow is successfully completed with all post-checks have passed successfully. Look for the task completion notification message for success/failure status and also verify the connectivity status on the JCNR instance ( optional ... just in case)
	 * [ ] As a last check send real traffic from the vRAN node ( JCNR ) connected CE towards the remote endpoint.