The goal of this page is to present the anatomy of ACM from the Openshift/Kubernetes resources. We're going to present this information for the  `Hub` cluster and for the `Managed cluster 

# HUB Cluster

## Namespace `open-cluster-management` 


|   Deployment Name                                      | Description      |
| ------------------------------------------------------ | ---------------- |
| application-chart-????-applicationui                   | TODO             |
| cert-manager-????                                      | [Kubernes Cert-Manager Controller](https://cert-manager.io/docs/installation/kubernetes/#verifying-the-installation)             |
| cert-manager-webhook                                   |  [Kubernes Cert-Manager Webhook](https://cert-manager.io/docs/installation/kubernetes/#verifying-the-installation)              |
| cert-manager-webhook-???-cainjector                    |  [Kubernes Cert-Manager CA Injector](https://cert-manager.io/docs/installation/kubernetes/#verifying-the-installation)              | 
| cluster-manager                                        | TODO             | 
| clusterlifecycle-state-metrics                         | TODO             | 
| configmap-watcher-???                                  | TODO             | 
| console-chart-30009-console-v2                         | TODO             | 
| console-chart-30009-consoleapi                         | TODO             | 
| console-header                                         | TODO             | 
| grc-???-grcui                                          | TODO             | 
| grc-???-grcuiapi                                       | TODO             | 
| grc-???-policy-propagator                              | TODO             | 
| hive-operator                                          | TODO             | 
| klusterlet-addon-controller                            | TODO             | 
| kui-web-terminal                                       | TODO             |  
| managedcluster-import-controller                       | TODO             |  
| management-ingress-???                                 | TODO             |  
| multicluster-observability-operator                    | TODO             |  
| multicluster-operators-application                     | TODO             | 
| multicluster-operators-hub-subscription                | TODO             |  
| multicluster-operators-standalone-subscription         | TODO             | 
| multiclusterhub-operator                               | TODO             | 
| multiclusterhub-repo                                   | TODO             | 
| ocm-controller                                         | TODO             | 
| ocm-proxyserver                                        | TODO             | 
| ocm-webhook                                            | TODO             | 
| search-operator                                        | TODO             | 
| search-prod-???-search-aggregator                      | TODO             | 
| search-prod-???-search-api                             | TODO             | 
| search-prod-???-search-collector                       | TODO             | 
| search-ui                                              | TODO             | 
| submariner-addon                                       | TODO             | 
| topology-???-topology                                  | TODO             | 
| topology-???-topologyapi                               | TODO             | 


## Namespace open-cluster-management-hub 

|   Deployment Name                                      | Description  |
| ------------------------------------------------------ | ------------ |
| cluster-manager-registration-controller                | TODO         |
| cluster-manager-registration-webhook                   | TODO         |
| cluster-manager-work-webhook                           | TODO         |