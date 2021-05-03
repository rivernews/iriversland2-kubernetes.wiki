## Quickly spin up a code-server pod

Create a on-the-fly pod that will clean up itself:

```sh
kubectl run -i --tty --rm debug --image=codercom/code-server:latest --restart=Never \
    --env="PASSWORD=123" --env="DOCKER_USER:root" --port=8080 -- /home/coder
```

Then, port forward:

```
KUBECONFIG=~/.kube/kubeconfig.yaml kubectl port-forward pod/debug 8080
```

We can now access it in browser at http://localhost:8080!

## Expose Code Server to outside world

## What do to

- [ ] Make code-server use TLS
  - Switch to < 1.20 k8s
  - Test / debug https ... still issue?

- [ ] Make git workable, so we can git commit / push in code-server

- [ ] Consider write a script to auto recover data from s3 for iriversland2-api and appl-tracky-api
  - Remove Postgres auto create table
  - Iriversland-api/Apply-tracky-api: create table if not exist, then auto recover from s3 here

- [ ] Deploy & recover iriversland2-api and appl-tracks-api deployment

- [ ] Enjoy - start working on side projects! 

## Reference

- Dockerhub [Code-Server](https://hub.docker.com/r/codercom/code-server)