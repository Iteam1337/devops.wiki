# Setting up a kubernetes cluster hosting iteam.se on AWS.

Prerequisites:
- [AWS](https://console.aws.amazon.com) account
- [Containership](https://cloud.containership.io/) account
- `kubectl` installed
- Clone [iteamse "kube" files in devops repo](https://github.com/Iteam1337/devops/tree/master/lab/iteamse/kube)

## Creating a cluster in AWS through containership

- Create an AWS Access Key ( AWS -> account -> Security Credentials -> access keys )
- Create Cluster with AWS as provider in containership with created accessKey ( we used 1 master and 2 workers for this cluster )
- Connect to cluster ( use the "kubectl connection info" in the cluster overview in containership )

### Setup traefik for connecting to our services through http
- cd into "kube" folder of the devops repo
- `kubectl apply -f traefik-rbac.yaml`
- `kubectl apply -f traefik-ds.yaml`

You can verify they're added via `kubectl get all --all-namespaces` or looking in the containership interface ( under core services )

### Add secrets for contentful
- `kubectl create secret generic contentful-auth --from-literal=space='SOME_SPACE_ID' --from-literal=token='SOME_TOKEN'`

View it via `kubectl describe secret contentful-auth`

### Start iteamse

- `kubectl apply -f iteamse-cms.yaml`
- `kubectl apply -f iteamse.yaml`


### TODOS

- Setup Route53 / Potentially cloudfront