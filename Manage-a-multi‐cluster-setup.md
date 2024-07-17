# Multi-cluster with Terraform

With Terraform you can manage multi-cluster setups by defining multiple providers for multiple k8s clusters and then refer them by aliases

```HCL
provider "kubernetes" {
  config_context_auth_info = "ops1"
  config_context_cluster   = "mycluster1"
  alias = "cluster1"
}
provider "kubernetes" {
  config_context_auth_info = "ops2"
  config_context_cluster   = "mycluster2"
  alias = "cluster2"
}
resource "kubernetes_secret" "example" {
  ...
  provider = kubernetes.cluster1
}
```

# Multi-cluster management

Having a multi-cluster set up for services published to the internet is an useful approach that shows his strength both when performing deployments and in case of fault events, but there are some key aspects to keep in consideration.

## Load Balancer

A load balancer is a key component in multi-cluster set ups.  
When setting up the load balancer it can be useful to plan in advance which deployment strategy to pursue in the future for the application, based on the infrastructure, the complexity of the application and the user expectations.  
For example, if we plan to apply a blue-green strategy, the load balancer should be able to switch fastly and reliably between the different clusters; instead, if we plan to apply canary deployment, the load balancer should be able to identify the criteria on which the requests will be redirected to the different user or device categories; again, in case of big bang deployment, rolling deployment and feature toggle the load balancer is less crucial but we should be able respectively to minimize downtime, monitor and control the progressing rollout, act on the different toggles.

## Resources redundancy

Robustness and redundancy of resources should be granted, like for example:

- worker nodes should be reliable, with health checks and self-healing mechanisms in place to manage issues promptly;
- the applications should be developed keeping in mind of concurrency operations, allowing multiple replica to run alongside each other and, in case of failures, a seamless shift of the workload between the nodes;
- a robust networking setup involving redundancy and fault-tolerancy should be another requirement of a multi-cluster infrastructre;
- the persistent storage should be resilient and redundant, ensuring that the data remains accessible even if one storage node fails.

## Other principles

Geographically distribution of the resources (like workloads and storage) is an aspect to keep in consideration when the users of the applications are located across different regions.

Having access to easy scaling through dynamic resources provisioning (like with Autoscaling) is useful to meet changing resources demands and facing utilization peaks while keeping costs low during low usage intervals.

Continuous monitoring of clusters health and performance, coupled with an effective alerting system, allows quick responses to potential issues before they escalate into significant problems.

Finally, disaster recovery management is an important aspect too, which can be accomplished through regular backups of critical data, the ability to quickly restore operations in the event of a major failure, and the regular testing of disaster recovery procedures.

## Conclusion

For my opinion, in complex infrastructure management (generally in the IT and in other fields):

- keeping things as simple as possible;
- versioning all the modifications when possible;
- documenting all the manual interventions;

are things that helps to keep higher standards (in terms of efficiency, comprehension and reproducibility) on the infrastructure, the application and the project in general.