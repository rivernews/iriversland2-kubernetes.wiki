## Logging - pod level

`kubectl logs --follow -n <name space> <pod name>`

## Watch - resource level

`kubectl get pods/pod<+pod name> -n <> -w`

## Watch - observing rollout update

See [the kubernetes doc](https://kubernetes.io/docs/reference/kubectl/cheatsheet/#updating-resources) on this.