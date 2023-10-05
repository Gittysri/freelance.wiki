`kubectl get po -n chaos-testing` : To List all the pods inside the Namespace

`kubectl describe po -n chaos-testing chaos-controller-manager-6cb8578f88-l69bm` : Describe the pod to check the container runtime of the pod

`helm upgrade chaos-mesh chaos-mesh/chaos-mesh --namespace chaos-testing --set controllerManager.leaderElection.enabled=false` : Upgrade the Configs of the Chaos mesh

`kubectl get deploy chaos-dashboard -n chaos-testing -o=jsonpath="{.spec.template.spec.containers[0].ports[0].containerPort}{'\n'}"` : Provides the suitable port