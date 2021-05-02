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

- Ideally code server can be a long-running deployment, and expose a hostname that can be accessed anywhere.
- This would probably require a terraform apply
- Our local env is M1 which does not allow us to run terraform apply because too many terraform provider vendors haven't support M1.
- We may leverage the on-the-fly vscode to do the terraform apply.

See how we can do so
- Get our k8s terraform source code: git clone
- Dump credential files in: just a few of them, should be easy
- Init terraform.
  - Will probably need to install terraform.
- Terraform plan, resolve any error
- Secret-management repo: run apply, should be able to run this on M1.
- Terraform apply
- Try out accessing code-server on browser!

## Reference

- Dockerhub [Code-Server](https://hub.docker.com/r/codercom/code-server)