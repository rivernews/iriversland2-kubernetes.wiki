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

Works out of the box with our micro service tf module!
As long as cert-manager works, and you make the server expose to the right port - which we did both - then it's no difference from iriversland-api & apply-tracky-api.

## What do to

- [x] Make code-server use TLS
  - Switch to < 1.20 k8s
  - OK!
  - Future: need to think about bumping up and fix deprecated feature.

- [x] Consider write a script to auto recover data from s3 for iriversland2-api and appl-tracky-api
  - [x] Setup droplet size and use 2CPU/4G
  - 🔥 Remove Postgres auto create table
  - 🔥 Iriversland-api/Apply-tracky-api: create table if not exist, then auto recover from s3 here

- [ ] Make git workable, so we can git commit / push in code-server

- [ ] Deploy & recover iriversland2-api and appl-tracks-api deployment

- [ ] Enhancement - we're using 4CPU 8G, probably don't need it. Can downgrade?

- [ ] Enjoy - start working on side projects! 

## Reference

- Dockerhub [Code-Server](https://hub.docker.com/r/codercom/code-server)