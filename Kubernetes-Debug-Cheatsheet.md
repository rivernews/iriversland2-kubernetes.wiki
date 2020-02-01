## Targets to view

Pods level
- Service server (microservice)
- Ingress controller
- Cert manager, and its related resources

Resources level
- Deployment

## Various ways to probe

- Descriptive: `kubectl describe` - will show the events

- Logging - pod level: `kubectl logs --follow -n <name space> <pod name>`

- Watch - resource level: `kubectl get pods/pod<+pod name> -n <> -w`

- Watch - observing rollout update: See [the kubernetes doc](https://kubernetes.io/docs/reference/kubectl/cheatsheet/#updating-resources) on this.

- Additional tools - run a test container. This is useful especially for dns / ingress related issues. `kubectl run busybox --image busybox -n cert-manager --restart=Never --rm -it -- sh`