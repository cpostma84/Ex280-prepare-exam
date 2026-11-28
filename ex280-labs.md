## EX280 Practice Labs – OpenShift Administrator

## Table of Contents

- [Lab 1 – HTPasswd Identity Provider](#lab-1-htpasswd-identity-provider)
- [Lab 2 – Managing Users](#lab-2-managing-users)
- [Lab 3 – Managing Groups](#lab-3-managing-groups)
- [Lab 4 – RBAC and Permissions](#lab-4-rbac-and-permissions)
- [Lab 4b – User Roles and Permissions](#lab-4b-user-roles-and-permissions)
- [Lab 4c – Project Permissions](#lab-4c-project-permissions)
- [Lab 5 – Custom Roles](#lab-5-custom-roles)
- [Lab 6 – Resource Quota](#lab-6-resource-quota)
- [Lab 7 – Limit Range](#lab-7-limit-range)
- [Lab 8 – Deploy from Resource Manifests](#lab-8-deploy-from-resource-manifests)
- [Lab 9 – Deploy from Images, Templates and Helm Charts](#lab-9-deploy-from-images-templates-and-helm-charts)
- [Lab 10 – Deploy Jobs for One-time Tasks](#lab-10-deploy-jobs-for-one-time-tasks)
- [Lab 11 – Manage Application Deployments](#lab-11-manage-application-deployments)
- [Lab 12 – ReplicaSets](#lab-12-replicasets)
- [Lab 13 – Labels and Selectors](#lab-13-labels-and-selectors)
- [Lab 14 – Configure Services](#lab-14-configure-services)
- [Lab 15 – Manage Secrets](#lab-15-manage-secrets)
- [Lab 16 – Manage Configuration Maps](#lab-16-manage-configuration-maps)
- [Lab 17 – Mount Storage (PV, PVC, Deployment & Route)](#lab-17-mount-storage-pv-pvc-deployment-route)
- [Lab 18 – Storage Classes](#lab-18-storage-classes)
- [Lab 19 – StatefulSets](#lab-19-statefulsets)
- [Lab 20 – Mount Storage – PV and PVC](#lab-20-mount-storage-pv-and-pvc)
- [Lab 21 – ServiceAccounts and SCC](#lab-21-serviceaccounts-and-scc)
- [Lab 22 – Install and Configure an Operator (File Integrity Operator)](#lab-22-install-and-configure-an-operator-file-integrity-operator)
- [Lab 23 – Networking: Expose Applications through a Secure Route](#lab-23-networking-expose-applications-through-a-secure-route)
- [Lab 24 – Automatically Scale an Application (Horizontal Pod Autoscaler)](#lab-24-automatically-scale-an-application-horizontal-pod-autoscaler)
- [Lab 25 – Configure a Project Template with a LimitRange](#lab-25-configure-a-project-template-with-a-limitrange)
- [Lab 26 – Configure Network Policies](#lab-26-configure-network-policies)
- [Lab 27 – Configure Liveness Probes](#lab-27-configure-liveness-probes)
- [Lab 28 – Kustomize: Base Resources](#lab-28-kustomize-base-resources)
- [Lab 29 – Kustomize: Overlays and Patches](#lab-29-kustomize-overlays-and-patches)
- [Lab 30 – Import, Export and Configure Kubernetes Resources](#lab-30-import-export-and-configure-kubernetes-resources)
- [Lab 31 – Locate and Examine Container Images](#lab-31-locate-and-examine-container-images)
- [Lab 32 – Query, Format and Filter Kubernetes Resources](#lab-32-query-format-and-filter-kubernetes-resources)
- [Lab 33 – Cluster Health, Status, Events and Alerts](#lab-33-cluster-health-status-events-and-alerts)
- [Lab 34 – Logs and Container/Pod Troubleshooting](#lab-34-logs-and-containerpod-troubleshooting)
- [Lab 35 – Use OpenShift Product Documentation](#lab-35-use-openshift-product-documentation)
- [Lab 36 – Ingress Controller and Cluster Network Ingress](#lab-36-ingress-controller-and-cluster-network-ingress)
- [Lab 37 – Software Defined Networking and Network Troubleshooting](#lab-37-software-defined-networking-and-network-troubleshooting)
- [Lab 38 – TLS for External and Internal Application Traffic](#lab-38-tls-for-external-and-internal-application-traffic)
- [Lab 39 – Configure a LoadBalancer Service](#lab-39-configure-a-loadbalancer-service)
- [Lab 40 – Expose Non-HTTP Applications with SNI](#lab-40-expose-non-http-applications-with-sni)
- [Lab 41 – Operator Lifecycle: Uninstall and Delete](#lab-41-operator-lifecycle-uninstall-and-delete)
- [Lab 42 – Run Privileged Applications and Manage SCC](#lab-42-run-privileged-applications-and-manage-scc)
- [Lab 43 – Configure Application Access to Kubernetes APIs](#lab-43-configure-application-access-to-kubernetes-apis)
- [Lab 44 – Create and Manage Kubernetes CronJobs](#lab-44-create-and-manage-kubernetes-cronjobs)
- [Lab 45 – Cluster Resource Quotas](#lab-45-cluster-resource-quotas)

---

<a id="lab-1-htpasswd-identity-provider"></a>
## Lab 1 – HTPasswd Identity Provider

**Objective:** Configure HTPasswd as an identity provider and manage users

**Task details:**
1. Create an htpasswd file with users alice, bob, charlie and ted
2. Create a secret from the htpasswd file in the openshift-config namespace
3. Configure OAuth to use the htpasswd secret
4. Wait for the OAuth pods to restart
5. Verify the users and identities

**Solution**

**Step 1 – Create the htpasswd file**
```bash
htpasswd -c -B -b htpasswd alice redhat
htpasswd -B -b htpasswd ted redhat
htpasswd -B -b htpasswd bob redhat
htpasswd -B -b htpasswd charlie redhat

# Verify
cat htpasswd
```

**Step 2 – Create the secret in openshift-config**
```bash
oc create secret generic my-htpass-secret \
  --from-file=htpasswd=htpasswd \
  -n openshift-config

# Verify
oc get secret my-htpass-secret -n openshift-config
```

**Step 3 – Configure OAuth**
```bash
oc get oauth cluster -o yaml > oauth.yaml
vi oauth.yaml
```

Ensure the spec section contains:
```yaml
spec:
  identityProviders:
  - htpasswd:
      fileData:
        name: my-htpass-secret
    mappingMethod: claim
    name: developer
    type: HTPasswd
```

```bash
oc replace -f oauth.yaml
```

**Step 4 – Wait for OAuth to restart**
```bash
oc get pods -n openshift-authentication -w
# Wait until: oauth-openshift-xxxx   1/1   Running
```

**Step 5 – Verify users and identities**
```bash
oc get users
oc get identities
```

---

<a id="lab-2-managing-users"></a>
## Lab 2 – Managing Users

**Objective:** Remove a user and change a user password

**Task details:**
1. Remove user ted from the htpasswd file and update the secret
2. Clean up the OpenShift user and identity objects for ted
3. Verify ted can no longer log in
4. Change the password of alice to 'password'
5. Verify alice can log in with the new password

**Solution**

**Step 1 – Remove ted from htpasswd and update the secret**
```bash
htpasswd -D htpasswd ted

# Verify
cat htpasswd

# Update the secret
oc create secret generic my-htpass-secret \
  --from-file=htpasswd=htpasswd \
  --dry-run=client -o yaml \
  -n openshift-config | oc replace -f -
```

**Step 2 – Clean up OpenShift objects**
```bash
oc delete user ted
oc delete identity developer:ted
```

**Step 3 – Verify**
```bash
oc login -u ted -p redhat
# Should fail 

oc login -u alice -p redhat
# Should succeed 
```

**Step 4 – Change alice's password**
```bash
htpasswd -B -b htpasswd alice password

# Update the secret
oc create secret generic my-htpass-secret \
  --from-file=htpasswd=htpasswd \
  --dry-run=client -o yaml \
  -n openshift-config | oc replace -f -

# Wait for OAuth to reload
oc get pods -n openshift-authentication -w
```

**Step 5 – Verify new password**
```bash
oc login -u alice -p password
# Should succeed 
```

---

<a id="lab-3-managing-groups"></a>
## Lab 3 – Managing Groups

**Objective:** Create groups, assign users and manage group permissions

**Task details:**
1. Create a new project called manage-groups
2. Create a group called testers with users alice, bob and charlie
3. Assign the view role to the testers group in the manage-groups project
4. Remove alice from the testers group
5. Verify only bob and charlie have access to the project

**Solution**

**Step 1 – Create the project**
```bash
oc new-project manage-groups
```

**Step 2 – Create the group and add users**
```bash
oc adm groups new testers alice bob charlie
```

**Step 3 – Assign the view role to the group**
```bash
oc adm policy add-role-to-group view testers -n manage-groups
```

**Step 4 – Remove alice from the group**
```bash
oc adm groups remove-users testers alice
```

**Step 5 – Verify**
```bash
oc describe group testers
oc get rolebindings -n manage-groups
```

---

<a id="lab-4-rbac-and-permissions"></a>
## Lab 4 – RBAC and Permissions

**Objective:** Manage cluster roles, project roles and self-provisioner permissions

**Task details:**
1. View existing cluster role bindings
2. Test whether a regular user can create projects by default
3. Remove the default self-provisioner rights from all OAuth users
4. Grant user alice explicit permission to create projects
5. Create a new project called permissions
6. Grant user bob admin rights in the permissions project
7. Create a group called developers and add user bob

**Solution**

**Step 1 – View cluster role bindings**
```bash
oc get clusterrolebindings -o wide | grep self
oc describe clusterrolebinding.rbac self-provisioners
```

**Step 2 – Test as alice**
```bash
oc login -u alice -p password
oc new-project alice10
# Succeeds by default 
```

**Step 3 – Remove self-provisioner from all OAuth users**
```bash
oc login -u kubeadmin
oc adm policy remove-cluster-role-from-group self-provisioner system:authenticated:oauth
```

**Step 4 – Verify alice can no longer create projects**
```bash
oc login -u alice -p password
oc new-project alice10
# Should fail 
```

**Step 5 – Check who can create projects**
```bash
oc adm policy who-can create project
```

**Step 6 – Grant alice self-provisioner explicitly**
```bash
oc adm policy add-cluster-role-to-user self-provisioner alice

# Verify
oc login -u alice -p password
oc new-project alice22
# Should succeed 
```

**Step 7 – Create project and grant bob admin rights**
```bash
oc login -u kubeadmin
oc new-project permissions
oc policy add-role-to-user admin bob -n permissions

# Verify
oc get rolebinding -o wide -n permissions
```

**Step 8 – Create developers group and add bob**
```bash
oc adm groups new developers
oc adm groups add-users developers bob
```

---

<a id="lab-4b-user-roles-and-permissions"></a>
## Lab 4b – User Roles and Permissions

**Objective:** Manage user roles and permissions in OpenShift

**Task details:**
- mariam: full cluster administration rights
- jane: able to create new projects
- john: not able to create new projects
- ian: view access to all projects in the cluster
- alice: not able to modify the cluster
- Ensure mariam is the only user with permission to modify the cluster

**Solution**

```bash
# mariam: full cluster admin
oc adm policy add-cluster-role-to-user cluster-admin mariam

# jane: can create new projects
oc adm policy add-cluster-role-to-user self-provisioner jane

# john: cannot create new projects
oc adm policy remove-cluster-role-from-user self-provisioner john

# ian: view access to all projects
oc adm policy add-cluster-role-to-user view ian

# alice: cannot modify the cluster
oc adm policy remove-cluster-role-from-user self-provisioner alice
```

---

<a id="lab-4c-project-permissions"></a>
## Lab 4c – Project Permissions

**Objective:** Set up project permissions for users and groups

**Task details:**
- Create projects: avalon, atlantis, neptune, siren, triton, garuda, nagas
- jane: admin for avalon, atlantis and garuda
- john: view access for avalon and siren
- alice: edit access in avalon (excluding roles and rolebindings)
- Create group heroes (member: alice) with admin rights for neptune, siren, triton, nagas
- Create group wizards (member: ian) with view access for atlantis and edit access for siren

**Solution**

**Create projects**
```bash
oc new-project avalon
oc new-project atlantis
oc new-project neptune
oc new-project siren
oc new-project triton
oc new-project garuda
oc new-project nagas
```

**Assign user permissions**
```bash
# jane as admin
oc adm policy add-role-to-user admin jane -n avalon
oc adm policy add-role-to-user admin jane -n atlantis
oc adm policy add-role-to-user admin jane -n garuda

# john view access
oc adm policy add-role-to-user view john -n avalon
oc adm policy add-role-to-user view john -n siren

# alice edit access
oc adm policy add-role-to-user edit alice -n avalon
```

**Create groups and assign permissions**
```bash
oc adm groups new heroes
oc adm groups new wizards

oc adm groups add-users heroes alice
oc adm groups add-users wizards ian

oc adm policy add-role-to-group admin heroes -n neptune
oc adm policy add-role-to-group admin heroes -n siren
oc adm policy add-role-to-group admin heroes -n triton
oc adm policy add-role-to-group admin heroes -n nagas

oc adm policy add-role-to-group view wizards -n atlantis
oc adm policy add-role-to-group edit wizards -n siren
```

**Verify**
```bash
oc get groups
oc get rolebindings -n avalon
oc get rolebindings -n siren
oc adm policy who-can get pods -n avalon | grep john
oc adm policy who-can create deployments -n avalon | grep alice
```

---

<a id="lab-5-custom-roles"></a>
## Lab 5 – Custom Roles

**Objective:** Create a custom role and assign it to a user

**Task details:**
- Create a custom role viewnagas in the nagas project
- The role should provide read-only access to pods, deployments and imagestreams
- The role should permit get, list and watch
- Assign the viewnagas role to john

**Solution**

```bash
# Create the custom role
oc create role viewnagas \
  --verb=get,list,watch \
  --resource=pods,deployments,imagestreams \
  -n nagas

# Assign the role to john
oc adm policy add-role-to-user viewnagas john -n nagas

# Verify
oc describe role viewnagas -n nagas
oc get rolebindings -n nagas
```

---

<a id="lab-6-resource-quota"></a>
## Lab 6 – Resource Quota

**Objective:** Create a ResourceQuota for the neptune project

**Task details:**
- Create a ResourceQuota named neptune-quota in the neptune project
- Total memory consumption across all containers: 3Gi maximum
- Total CPU usage across all containers: 2 cores maximum
- Total memory requests across all containers: 1Gi maximum
- Maximum number of replication controllers: 3
- Maximum number of pods: 5
- Maximum number of services: 3

**Solution**

```bash
# Create the ResourceQuota
oc create quota neptune-quota \
  --hard=limits.memory=3Gi,limits.cpu=2,requests.memory=1Gi,replicationcontrollers=3,pods=5,services=3 \
  -n neptune

# Verify
oc describe quota neptune-quota -n neptune
```

---

<a id="lab-7-limit-range"></a>
## Lab 7 – LimitRange

**Task details:**

Create a LimitRange named `avalon-limits` in the `avalon` namespace.

- Memory (per container):
  - minimum request: `50Mi`
  - maximum limit: `250Mi`
  - default request: `100Mi`
- CPU (per pod):
  - minimum request: `50m`
  - maximum limit: `250m`
  - default request: `100m`

**Solution**

```bash
# Step 1 – Switch to the avalon project
oc project avalon

# Step 2 – Create the LimitRange manifest
vi limitrange.yaml

# Step 3 – Apply the LimitRange
oc apply -f limitrange.yaml

# Step 4 – Verify the LimitRange
oc describe limitrange avalon-limits
```

---

<a id="lab-8-deploy-from-resource-manifests"></a>
## Lab 8 – Deploy from Resource Manifests

**Objective:** Deploy and manage an application using YAML manifests

**Task details:**
1. Generate a YAML manifest for a deployment named webserver using image bitnami/nginx in project manifests-demo
2. Edit the manifest to set replicas to 3
3. Apply the manifest to the cluster
4. Verify the pods are running
5. Update the manifest to change replicas to 5
6. Use dry-run to validate the change before applying
7. Check the diff between your local manifest and the cluster
8. Apply the update
9. Restart the deployment
10. Delete all resources using the manifest file

**Solution**

```bash
# Step 1 – Create the project and generate the manifest
oc new-project manifests-demo

oc create deployment webserver --image=bitnami/nginx \
  -o yaml --dry-run=client --save-config > webserver.yaml

# Step 2 – Edit the manifest
vi webserver.yaml
# Change: replicas: 1 → replicas: 3

# Step 3 – Apply the manifest
oc apply -f webserver.yaml

# Step 4 – Verify
oc get pods -w

# Step 5 – Update replicas to 5
vi webserver.yaml
# Change: replicas: 3 → replicas: 5

# Step 6 – Validate with dry-run
oc apply -f webserver.yaml --dry-run=server --validate=true

# Step 7 – Check the diff
oc diff -f webserver.yaml

# Step 8 – Apply the update
oc apply -f webserver.yaml

# Step 9 – Restart the deployment
oc rollout restart deployment webserver

# Step 10 – Delete all resources
oc delete -f webserver.yaml
```

---

<a id="lab-9-deploy-from-images-templates-and-helm-charts"></a>
## Lab 9 – Deploy from Images, Templates and Helm Charts

**Objective**

Deploy applications using three different methods:
- Container images
- OpenShift templates
- Helm charts

**Task details:**

**Part 1 – Deploy from image**

1. Create a new project called `deploy-demo`
2. Deploy an application named `myapp` using the image `docker.io/bitnami/nginx`
3. Verify the Pods are running

**Part 2 – Deploy from OpenShift template**

4. List the available templates in the `openshift` namespace
5. Examine the `httpd-example` template to see its parameters
6. Save the template to a local file
7. Process the template with parameter `NAME=frontend` and label `app=web`, then apply it to the cluster
8. Verify the created resources

**Part 3 – Deploy from Helm chart**

9. Add the Helm repository with the name `nginx-repo` using `https://kubernetesway.github.io/my-helm-repo`
10. Update the Helm repository index
11. Find the chart name and available versions
12. Install the chart using release name `example-app` and chart version `0.1.0`
13. Verify the Helm release
14. Upgrade the `example-app` release to chart version `0.2.0`
15. Verify the upgrade

**Solution**

```bash
# Part 1 – Deploy from image

oc new-project deploy-demo
oc new-app --image=docker.io/bitnami/nginx --name=myapp --allow-missing-images
oc get pods -w

# Part 2 – Deploy from OpenShift template

# List available templates
oc get templates -n openshift

# Examine the template
oc describe template httpd-example -n openshift

# List template parameters
oc process --parameters httpd-example -n openshift

# Save the template to a local file
oc get template httpd-example -n openshift -o yaml > httpd-example-template.yaml

# Process and apply the template
oc process httpd-example -n openshift \
  -p NAME=frontend \
  -l app=web \
  -o yaml | oc apply -f -

# Verify the created resources
oc get all -l app=web

# Part 3 – Deploy from Helm chart

# Add the Helm repository
helm repo add nginx-repo https://kubernetesway.github.io/my-helm-repo

# Update the repository index
helm repo update

# Find the chart name and available versions
helm search repo nginx-repo --versions

# Install chart version 0.1.0
helm install example-app nginx-repo/<chart-name> --version 0.1.0

# Verify the release
helm list
helm status example-app

# Upgrade to chart version 0.2.0
helm upgrade example-app nginx-repo/<chart-name> --version 0.2.0

# Verify the upgrade
helm history example-app
helm status example-app

# Uninstall the Helm release when finished
helm uninstall example-app
```

---

<a id="lab-10-deploy-jobs-for-one-time-tasks"></a>
## Lab 10 – Deploy Jobs for One-time Tasks

**Objective:** Create and manage a Job in OpenShift for a one-time task.

**Task details:**

1. Generate a Job manifest named `one-time-task` using image `bitnami/nginx` that runs the command `ls`.
2. Save the manifest to a file named `myjob.yaml`.
3. Edit the manifest to add `backoffLimit: 2` and `ttlSecondsAfterFinished: 60`.
4. Deploy the Job.
5. Monitor the Job status.
6. View the logs of the Job Pod.
7. Delete the Job manually.

**Solution**

**Step 1 – Generate and save the manifest**

```bash
oc create job one-time-task \
  --image=bitnami/nginx \
  --dry-run=client -o yaml \
  -- ls > myjob.yaml
```

**Step 2 – Edit the manifest**

```bash
vi myjob.yaml
```

Ensure the `spec` section looks like this:

```yaml
spec:
  backoffLimit: 2
  ttlSecondsAfterFinished: 60
  template:
    spec:
      containers:
      - name: one-time-task
        image: bitnami/nginx
        command: ["ls"]
      restartPolicy: Never
```

**Step 3 – Deploy the Job**

```bash
oc create -f myjob.yaml
```

**Step 4 – Monitor the Job status**

```bash
oc get jobs
oc get pods
```

**Step 5 – View the Job Pod logs**

```bash
oc logs <pod-name>
```

**Step 6 – Delete the Job manually**

```bash
oc delete job one-time-task
```

---

<a id="lab-11-manage-application-deployments"></a>
## Lab 11 – Manage Application Deployments

**Objective:** Deploy, update, scale, rollback and monitor an application deployment

**Task details:**
1. Create a new project called deployment-demo
2. Create a deployment manifest named httpd-deployment.yaml using image nginxinc/nginx-unprivileged:stable with 2 replicas and rolling update strategy
3. Apply the manifest and verify the pods are running
4. Monitor the rollout status
5. Update the nginx-unprivileged container image to nginxinc/nginx-unprivileged:alpine
6. Monitor the rollout and verify the update
7. View the rollout history
8. Rollback to the previous version
9. Verify the rollback was successful
10. Scale the deployment to 5 replicas
11. Pause the deployment
12. Resume the deployment
13. Change the deployment strategy to Recreate and apply

**Solution**

**Step 1 – Create the project**
```bash
oc new-project deployment-demo
```

**Step 2 – Create the manifest**
```bash
vi httpd-deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: httpd
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    metadata:
      labels:
        app: httpd
    spec:
      containers:
      - name: httpd
        image: bitnamix/nginx-unprivileged:stable
```

```bash
# Step 3 – Apply and verify
oc apply -f httpd-deployment.yaml
oc get pods -w

# Step 4 – Monitor rollout
oc rollout status deployment httpd-deployment

# Step 5 – Update the image
oc set image deployment/httpd-deployment httpd=nginxinc/nginx-unprivileged:alpine

# Step 6 – Monitor and verify update
oc rollout status deployment httpd-deployment
oc get all

# Step 7 – View rollout history
oc rollout history deployment httpd-deployment
oc rollout history deployment httpd-deployment --revision=1
oc rollout history deployment httpd-deployment --revision=2

# Step 8 – Rollback to previous version
oc rollout undo deployment httpd-deployment

# Step 9 – Verify rollback
oc describe pod <pod-name> | grep Image

# Step 10 – Scale to 5 replicas
oc scale deployment httpd-deployment --replicas=5
oc get pods

# Step 11 – Pause the deployment
oc rollout pause deployment httpd-deployment

# Step 12 – Resume the deployment
oc rollout resume deployment httpd-deployment

# Step 13 – Change strategy to Recreate
vi httpd-deployment.yaml
# Change: type: RollingUpdate → type: Recreate
# Remove the rollingUpdate section entirely
oc apply -f httpd-deployment.yaml
```

---

<a id="lab-12-replicasets"></a>
## Lab 12 – ReplicaSets

**Objective:** Understand and manage ReplicaSets in OpenShift

**Task details:**
1. Create replicaset.yaml with a ReplicaSet named my-replicaset. The ReplicaSet must run 3 replicas of bitnami/nginx and use the label app=myapp.
2. Apply the manifest and verify the pods are running
3. Check the status of the ReplicaSet
4. Scale the ReplicaSet to 5 replicas using oc scale
5. Scale back down to 2 replicas by editing the manifest
6. Delete one pod manually and verify the ReplicaSet recreates it
7. Create a Deployment named my-app-deployment with 3 replicas using image docker.io/bitnami/nginx
8. Observe the ReplicaSet created by the Deployment
9. Update the image to docker.io/nginx
10. Observe how the Deployment creates a new ReplicaSet and scales down the old one
11. Delete the ReplicaSet directly and observe what happens
12. Delete the Deployment

**Solution**

**Step 1 – Create the ReplicaSet manifest**
```bash
vi replicaset.yaml
```

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: httpd
        image: docker.io/httpd:2.4
```

```bash
# Step 2 – Apply and verify
oc apply -f replicaset.yaml
oc get pods -w

# Step 3 – Check ReplicaSet status
oc get rs
oc describe rs my-replicaset

# Step 4 – Scale to 5 replicas
oc scale rs my-replicaset --replicas=5
oc get pods

# Step 5 – Scale down to 2 via manifest
vi replicaset.yaml
# Change: replicas: 3 → replicas: 2
oc apply -f replicaset.yaml
oc get pods

# Step 6 – Delete one pod manually
oc get pods
oc delete pod <pod-name>
oc get pods
# ReplicaSet recreates the pod automatically 

# Step 7 – Create a Deployment
oc create deployment my-app-deployment \
  --image=docker.io/bitnami/nginx \
  --replicas=3

# Step 8 – Observe the ReplicaSet
oc get rs
oc get all

# Step 9 – Update the image
oc set image deployment/my-app-deployment nginx=docker.io/nginx

# Step 10 – Observe new ReplicaSet
oc get rs
# New ReplicaSet scales up, old ReplicaSet scales to 0 

# Step 11 – Delete the ReplicaSet directly
oc get rs
oc delete rs <replicaset-name>
oc get rs
# Deployment immediately recreates the ReplicaSet 

# Step 12 – Delete the Deployment
oc delete deployment my-app-deployment
oc delete rs my-replicaset
```

---

<a id="lab-13-labels-and-selectors"></a>
## Lab 13 – Labels and Selectors

**Objective:** Assign labels to resources, query with selectors and manage labels dynamically

**Task details:**
1. Create a Pod manifest named label-pod.yaml with labels app=my-app, environment=production and tier=frontend
2. Deploy the pod and verify the labels are assigned
3. Query pods by label app=my-app
4. Create a Deployment manifest named selector-deployment.yaml that uses a selector for label app=my-app
5. Update the environment label on the pod to staging
6. Verify the updated label
7. Remove the tier label from the pod
8. Verify the tier label is gone

**Solution**

**Step 1 – Create the Pod manifest**
```bash
vi label-pod.yaml
```
```bash
oc run label-pod \
  --image=nginx \
  --labels="app=my-app,environment=production,tier=frontend" \
  --dry-run=client -o yaml > label-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-labeled-pod
  labels:
    app: my-app
    environment: production
    tier: frontend
spec:
  containers:
  - name: httpd
    image: docker.io/httpd:2.4
```

```bash
# Step 2 – Deploy and verify
oc create -f label-pod.yaml
oc get pod my-labeled-pod --show-labels

# Step 3 – Query by label (equality-based)
oc get pod -l app=my-app

# Query by label (set-based)
oc get pod -l 'environment in (production,staging)'
```

**Step 4 – Create Deployment with selector**
```bash
vi selector-deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: httpd
        image: docker.io/httpd:2.4
```

```bash
oc apply -f selector-deployment.yaml

# Step 5 – Update environment label
oc label pod my-labeled-pod environment=staging --overwrite=true

# Step 6 – Verify updated label
oc describe pod my-labeled-pod | grep Labels

# Step 7 – Remove tier label
oc label pod my-labeled-pod tier-

# Step 8 – Verify tier label is gone
oc describe pod my-labeled-pod | grep Labels
```

---

<a id="lab-14-configure-services"></a>
## Lab 14 – Configure Services

**Objective:** Deploy an application, expose it as a service and create a route for external access

**Task details:**

1. Create a new project called httpdemo
2. Deploy an application named my-http-app using image docker.io/bitnami/nginx
3. Verify the pods are running
4. Expose the application as a service
5. Verify the service is created
6. Create a route with hostname my-app.httpdemo.apps-crc.testing
7. Verify the route is created
8. Describe the route to see the details
9. Test the route by curling the hostname

**Solution**

```bash
# Step 1 – Create the project
oc new-project httpdemo

# Step 2 – Deploy the application
oc create deployment my-http-app --image=docker.io/bitnami/nginx

# Step 3 – Verify pods
oc get pods -w

# Step 4 – Expose the application as a service
oc expose deployment my-http-app --port=8080

# Step 5 – Verify the service
oc get service

# Step 6 – Create a route
oc expose service my-http-app --hostname=my-app.httpdemo.apps-crc.testing

# Step 7 – Verify the route
oc get route

# Step 8 – Describe the route
oc describe route my-http-app

# Step 9 – Test the route
curl http://my-app.httpdemo.apps-crc.testing
```

---

<a id="lab-15-manage-secrets"></a>
## Lab 15 – Manage Secrets

**Objective:** Create, inspect and use OpenShift Secrets to securely manage sensitive application data

**Task details:**
1. Create a new project called `secrets-demo`
2. Create a generic Secret called `my-secret` with `username=myuser` and `password=mypassword`
3. Verify the Secret and inspect its keys
4. Create `username.txt` and `password.txt` and create a Secret called `my-file-secret` from these files
5. Create a Pod called `secret-pod` using the `busybox` image and inject the values from `my-secret` as environment variables
6. Verify the Secret values using the Pod logs
7. Create a Pod called `secret-volume-pod` and mount `my-secret` as files under `/etc/secrets`
8. Verify the Secret values from the mounted files
9. Create a Docker registry Secret called `registry-secret`
10. Create a TLS Secret called `my-tls-secret` using `tls.crt` and `tls.key`
11. Display `my-secret` as YAML and inspect the Base64 encoded values
12. Decode one of the Base64 encoded Secret values

**Solution**

```bash
# Step 1 – Create the project
oc new-project secrets-demo

# Step 2 – Create a generic Secret
oc create secret generic my-secret \
  --from-literal=username=myuser \
  --from-literal=password=mypassword

# Step 3 – Verify the Secret
oc get secret my-secret
oc describe secret my-secret

# Step 4 – Create a Secret from files
echo -n 'myuser' > username.txt
echo -n 'mypassword' > password.txt

oc create secret generic my-file-secret \
  --from-file=username=username.txt \
  --from-file=password=password.txt

# Verify
oc describe secret my-file-secret

# Step 5 – Create a Pod using Secret environment variables
vi secret-pod.yaml
```

`secret-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
  - name: secret-container
    image: busybox
    command:
    - sh
    - -c
    - "echo Username: $USERNAME; echo Password: $PASSWORD"
    env:
    - name: USERNAME
      valueFrom:
        secretKeyRef:
          name: my-secret
          key: username
    - name: PASSWORD
      valueFrom:
        secretKeyRef:
          name: my-secret
          key: password
```

```bash
# Create the Pod
oc apply -f secret-pod.yaml

# Step 6 – Verify the Secret values
oc get pod secret-pod
oc logs secret-pod

# Step 7 – Create a Pod with the Secret mounted as files
vi secret-volume-pod.yaml
```

`secret-volume-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-volume-pod
spec:
  containers:
  - name: secret-container
    image: busybox
    command:
    - sh
    - -c
    - "cat /etc/secrets/username; echo; cat /etc/secrets/password"
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: my-secret
```

```bash
# Create the Pod
# OR:
oc run secret-volume-pod --image=bitnami/nginx --dry-run=client -o yaml | oc set volume -f - \
  --add --name=secret-volume --type=secret --secret-name=my-secret --mount-path=/etc/secrets --local -o yaml > secret-volume-pod.yaml

oc apply -f secret-volume-pod.yaml

# Step 8 – Verify the mounted files
oc logs secret-volume-pod

# Step 9 – Create a Docker registry Secret
oc create secret docker-registry registry-secret \
  --docker-server=registry.example.com \
  --docker-username=myuser \
  --docker-password=mypassword

# Verify
oc get secret registry-secret

# Step 10 – Create a TLS Secret
oc create secret tls my-tls-secret \
  --cert=tls.crt \
  --key=tls.key

# Verify
oc get secret my-tls-secret

# Step 11 – Inspect Secret data
oc get secret my-secret -o yaml

# Step 12 – Decode a Base64 encoded value
echo 'bXl1c2Vy' | base64 -d
# Output: myuser
```

### Key Concepts

```text
oc create secret generic
    → Generic Secret

--from-literal
    → Secret value directly from command line

--from-file
    → Secret value from file

secretKeyRef
    → Specific Secret key as environment variable

volumes.secret
    → Secret mounted as files

oc create secret docker-registry
    → Registry credentials

oc create secret tls
    → TLS certificate and key

Base64
    → Encoding, not encryption
```

---

<a id="lab-16-manage-configuration-maps"></a>
## Lab 16 – Manage Configuration Maps

**Objective:** Create and use OpenShift ConfigMaps to manage non-sensitive application configuration

**Task details:**
1. Create a new project called `config-demo`
2. Create a ConfigMap called `my-config` with `APP_ENV=production` and `APP_DEBUG=false`
3. Verify the ConfigMap and inspect its data
4. Create a file called `index.html` containing a custom web page
5. Create a ConfigMap called `nginx-config` from the `index.html` file
6. Verify the ConfigMap contains the `index.html` key
7. Create an nginx Pod called `cm-nginx` using the `bitnami/nginx` image
8. Mount `nginx-config` as a volume at `/app`
9. Verify that `index.html` is available inside the Pod
10. Expose the Pod and use port forwarding to access the custom web page
11. Create a Pod named var-pod using the bitnami/nginx image and configure it to use all key-value pairs from the my-config ConfigMap as environment variables.
12. Explain the difference between ConfigMaps and Secrets

**Solution**

```bash
# Step 1 – Create the project
oc new-project config-demo

# Step 2 – Create a ConfigMap
oc create configmap my-config \
  --from-literal=APP_ENV=production \
  --from-literal=APP_DEBUG=false

# Step 3 – Verify the ConfigMap
oc get configmap my-config
oc describe configmap my-config

# Step 4 – Create the custom web page
echo '<html><body><h1>Hello from OpenShift ConfigMap</h1></body></html>' > index.html

# Step 5 – Create a ConfigMap from the file
oc create configmap nginx-config \
  --from-file=index.html

# Step 6 – Verify the ConfigMap
oc get configmap nginx-config
oc describe configmap nginx-config

# Step 7-8 – Create the nginx Pod and mount the ConfigMap
oc run cm-nginx --image=bitnami/nginx --dry-run=client -o yaml | oc set volume -f - --add --name=nginx-config-vol --type=configmap --configmap-name=nginx-config --mount-path=/app --local -o yaml > cm-nginx-pod.yaml

# Create the Pod
oc apply -f cm-nginx-pod.yaml

# Step 9 – Verify the mounted file
oc get pod cm-nginx
oc exec cm-nginx -- ls -l /app
oc exec cm-nginx -- cat /app/index.html

# Step 10 – Port forward to the nginx Pod
oc port-forward pod/cm-nginx 8080:8080
```

Open:

```text
http://localhost:8080
```

```bash
# Step 11 – Use the ConfigMap as environment variables
oc run cm-env-pod --image=bitnami/nginx --env-from-configmap=my-config --dry-run=client -o yaml > cm-env-pod.yaml

# Verify
oc logs cm-env-pod

# Step 12 – Inspect the ConfigMap
oc get configmap my-config -o yaml
```

### Key Concepts

```text
oc create configmap
    → Create a ConfigMap

--from-literal
    → Configuration value directly from command line

--from-file
    → Configuration from a file

envFrom
    → Import ConfigMap keys as environment variables

configMap volume
    → Mount ConfigMap data as files

ConfigMap
    → Non-sensitive configuration

Secret
    → Sensitive data such as passwords and credentials

Base64
    → ConfigMaps store data as plain text
```

---

<a id="lab-17-mount-storage-pv-pvc-deployment-route"></a>
## Lab 17 – Mount Storage (PV, PVC, Deployment & Route)

**Objective:** Create and use persistent storage with PersistentVolumes (PV), PersistentVolumeClaims (PVC), Deployments and Routes in OpenShift using an NFS backend.

**Task details:**

1. Inspect the existing NFS-backed StorageClass and determine its details and Reclaim Policy.
2. Create a new project named `webserver`.
3. Create a PersistentVolume named `web-pv` with the following specifications:
  - Access Mode: `ReadOnlyMany`
  - Size: `1Gi`
  - Reclaim Policy: `Retain`
  - NFS Path: `/exports/nfs-share` (or `/exports-ocp4/page`)
4. Create a PersistentVolumeClaim named `web-pvc` in the `webserver` project with:
  - Size: `1Gi`
  - Access Mode: `ReadOnlyMany`
5. Verify that the PVC is successfully bound to the PV.
6. Deploy an application with the following requirements:
  - Project: `webserver`
  - Deployment name: `web-landing`
  - Container image: `nginx:alpine`
  - Replicas: `3`
  - Mount `web-pvc` at `/usr/share/nginx/html`.
7. Expose the Deployment via a Service and a secure Edge Route accessible at:
   `https://exoplanets-declarative-manifests.apps.ocp4.example.com`
8. Verify that all 3 Pods are running and that the web application responds correctly.

**Solution**

```bash
# Step 1 – Inspect the StorageClass
oc get storageclass
oc describe storageclass <storageclass-name>

# Step 2 – Create the project
oc new-project webserver

# Step 3 – Create the PersistentVolume
vi web-pv.yaml
```

**web-pv.yaml**

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: web-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadOnlyMany
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: <NFS_SERVER_IP>
    path: /exports/nfs-share
```

```bash
# Apply the PersistentVolume
oc apply -f web-pv.yaml

# Verify
oc get pv web-pv

# Step 4 – Create the PersistentVolumeClaim
vi web-pvc.yaml
```

**web-pvc.yaml**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: web-pvc
  namespace: webserver
spec:
  accessModes:
  - ReadOnlyMany
  resources:
    requests:
      storage: 1Gi
```

```bash
# Apply the PersistentVolumeClaim
oc apply -f web-pvc.yaml

# Step 5 – Verify the PVC is bound
oc get pvc web-pvc -n webserver
oc get pv web-pv

# Step 6 – Create the Deployment
vi deployment.yaml
```

**deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-landing
  namespace: webserver
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-landing
  template:
    metadata:
      labels:
        app: web-landing
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: html-volume
          mountPath: /usr/share/nginx/html
      volumes:
      - name: html-volume
        persistentVolumeClaim:
          claimName: web-pvc
```

```bash
# Apply the Deployment
oc apply -f deployment.yaml

# Verify the Deployment and Pods
oc get deployment web-landing -n webserver
oc get pods -n webserver

# Step 7 – Expose via Service and secure Edge Route
oc expose deployment web-landing --port=80 --target-port=80 -n webserver

oc create route edge web-route \
  --service=web-landing \
  --hostname=exoplanets-declarative-manifests.apps.ocp4.example.com \
  -n webserver

# Step 8 – Verify the Route
oc get route web-route -n webserver

# Test application access
curl -k https://exoplanets-declarative-manifests.apps.ocp4.example.com
```

**Expected output:**

```text
HTTP/1.1 200 OK
(Contents of index.html mounted from the NFS volume)
```

**Key Concepts**

- **PersistentVolume (PV):** Cluster-wide storage resource backed by NFS.
- **PersistentVolumeClaim (PVC):** Request for storage by an application in a project.
- **ReadOnlyMany (ROX):** Allows multiple nodes to mount the volume as read-only.
- **Deployment replicas:** Three application Pods sharing the same NFS web root.
- **Edge Route:** Exposes the application externally with TLS termination at the OpenShift Router.

---

<a id="lab-18-storage-classes"></a>
## Lab 18 – Storage Classes

**Objective:** Use StorageClasses to dynamically provision persistent storage in OpenShift

**Task details:**
1. Create a new project called `storageclass-demo`
2. List the available StorageClasses
3. Identify the default StorageClass
4. Create a PersistentVolumeClaim called `my-hostpath-claim` using the default StorageClass
5. Request 1Gi of storage with `ReadWriteOnce` access
6. Verify that the PVC is created and becomes bound
7. Verify that OpenShift dynamically created a PersistentVolume
8. Create a Pod called `storage-pod` using the `bitnami/nginx` image
9. Mount the PVC at `/data`
10. Create a file in `/data` and verify that it is stored on the persistent volume
11. Inspect the StorageClass, PVC and PV
12. Explain the difference between a manually created PV and dynamically provisioned storage

**Solution**

```bash
# Step 1 – Create the project
oc new-project storageclass-demo

# Step 2 – List the available StorageClasses
oc get storageclass

# Step 3 – Identify the default StorageClass
oc get storageclass

# Step 4-5 – Create a PVC using the default StorageClass
vi pvc.yaml
```

`pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-hostpath-claim
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

```bash
# Create the PVC
oc apply -f pvc.yaml

# Step 6 – Verify the PVC
oc get pvc

# Step 7 – Verify the dynamically created PV
oc get pv

# Step 8-9 – Create a Pod using the PVC
vi storage-pod.yaml
```

`storage-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
spec:
  containers:
  - name: nginx
    image: bitnami/nginx
    command:
    - sh
    - -c
    - "touch /data/storage-test.txt && sleep 3600"
    volumeMounts:
    - name: data-volume
      mountPath: /data
  volumes:
  - name: data-volume
    persistentVolumeClaim:
      claimName: my-hostpath-claim
```

```bash
# Create the Pod
oc apply -f storage-pod.yaml

# Verify the Pod
oc get pod storage-pod

# Step 10 – Create and verify a file
oc exec storage-pod -- sh -c 'echo "StorageClass works" > /data/storage-test.txt'
oc exec storage-pod -- cat /data/storage-test.txt

# Step 11 – Inspect the StorageClass, PVC and PV
oc get storageclass
oc describe pvc my-hostpath-claim
oc get pv
```

### Key Concepts

```text
StorageClass
    → Defines how storage is dynamically provisioned

PVC
    → Requests storage from a StorageClass

StorageClass → PVC → Dynamic PV → Pod

Static provisioning
    → Administrator creates PV manually

Dynamic provisioning
    → PVC requests storage
    → StorageClass automatically provisions the PV
```

---

<a id="lab-19-statefulsets"></a>
## Lab 19 – StatefulSets

**Objective:** Deploy and manage stateful applications using StatefulSets with stable identities and dedicated persistent storage

**Task details:**
**Preparation**

1. Create a project called `stateful-demo`.
2. Create a headless Service called `mysql` with `clusterIP: None`.

**StatefulSet**

3. Create a StatefulSet called `mysql` with the following properties:
  - 2 replicas
  - image `bitnami/mysql`
  - `serviceName: mysql` (uses the headless Service from step 2)
  - a `volumeClaimTemplate` requesting 1Gi of storage for each Pod
4. Apply the Service and the StatefulSet.

**Verification**

5. Verify the StatefulSet, the Pods and the Service.
6. Verify that each Pod has its own PersistentVolumeClaim.

**Scaling and recovery**

7. Scale the StatefulSet to 3 replicas and verify that the new Pod receives its own PersistentVolumeClaim.
8. Delete a Pod and verify that it is recreated with the same name.

**Solution**

```bash
# Step 1 – Create the project
oc new-project stateful-demo

# Step 2 – Create the headless Service
vi mysql-service.yaml
```

`mysql-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306
    targetPort: 3306
```

```bash
# Create the Service
oc apply -f mysql-service.yaml

# Step 3-6 – Create the StatefulSet
vi mysql-statefulset.yaml
```

`mysql-statefulset.yaml`:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 2
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: bitnami/mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: password
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-data
          mountPath: /bitnami/mysql
  volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: 1Gi
```

```bash
# Step 7 – Create the StatefulSet
oc apply -f mysql-statefulset.yaml

# Step 8 – Verify the StatefulSet, Pods and Service
oc get statefulset
oc get pods
oc get service

# Step 9 – Verify the PVCs and PVs
oc get pvc
oc get pv

# Step 10 – Scale the StatefulSet
oc scale statefulset mysql --replicas=3

# Step 11 – Verify the new Pod and PVC
oc get pods
oc get pvc

# Step 12 – Delete a Pod
oc delete pod mysql-0

# Verify that the Pod is recreated with the same name
oc get pods
```

### Key Concepts

```text
Deployment
    → Stateless applications
    → Pods have replaceable identities

StatefulSet
    → Stateful applications
    → Pods have stable identities

StatefulSet → mysql-0, mysql-1, mysql-2

volumeClaimTemplates → One PVC per Pod

Headless Service
    → clusterIP: None
    → Stable network identities

StatefulSet
    → Stable Pod names
    → Ordered creation/scaling
    → Dedicated storage per Pod
```

---

<a id="lab-20-mount-storage-pv-and-pvc"></a>
## Lab 20 – Mount Storage – PV and PVC

**Task**

An NFS backend StorageClass is already configured.

Create a PersistentVolume (PV):

- Name: `web-pv`
- Size: `1Gi`
- Access Mode: `ReadOnlyMany`
- Reclaim Policy: same as the existing StorageClass
- StorageClass: use the existing NFS StorageClass
- NFS path: `/exports-ocp4/page`

Create a PersistentVolumeClaim (PVC):

- Project: `webserver`
- Name: `web-pvc`
- Size: `1Gi`
- Access Mode: `ReadOnlyMany`
- StorageClass: same as the PV

Deploy:

- Deployment: `web-landing`
- Image: `registry.ocp4.example.com:8443/redhattraining/hello-world-nginx:v1.0`
- Replicas: `3`
- Mount PVC at `/usr/share/nginx/html`
- Create a Service and Route
- Hostname: `exoplanets-declarative-manifests.apps.ocp4.example.com`

**Solution**

```bash
# Step 1 – Create project
oc new-project webserver

# Step 2 – Inspect the existing StorageClass
oc get storageclass
oc describe storageclass <nfs-storageclass>

# Step 3 – Create a temporary PVC to discover NFS details
# Use the existing/default NFS StorageClass.
# The dynamically created PV reveals:
# - NFS server
# - NFS export path
# - volumeMode
# - reclaimPolicy

oc get pvc
oc get pv
oc get pv <temporary-pv> -o yaml

# Step 4 – Create the required PV
vi web-pv.yaml

# Use the NFS server, path, volumeMode and reclaimPolicy
# discovered from the temporary PV.

# Step 5 – Apply the PV
oc apply -f web-pv.yaml

# Step 6 – Create the PVC
vi web-pvc.yaml

# Step 7 – Apply the PVC
oc apply -f web-pvc.yaml

# Step 8 – Verify PV/PVC binding
oc get pv
oc get pvc

# Step 9 – Create the Deployment
oc create deployment web-landing \
  --image=registry.ocp4.example.com:8443/redhattraining/hello-world-nginx:v1.0

# Step 10 – Scale to 3 replicas
oc scale deployment web-landing --replicas=3

# Step 11 – Mount the PVC
oc set volume deployment/web-landing \
  --add \
  --name=web-content \
  --type=persistentVolumeClaim \
  --claim-name=web-pvc \
  --mount-path=/usr/share/nginx/html \
  --read-only

# Step 12 – Create Service
oc expose deployment web-landing

# Step 13 – Create Route
oc create route edge web-landing-route \
  --service=web-landing \
  --hostname=exoplanets-declarative-manifests.apps.ocp4.example.com

# Step 14 – Verify
oc get pv
oc get pvc
oc get deployment
oc get pods
oc get svc
oc get route
```

---

<a id="lab-21-serviceaccounts-and-scc"></a>
## Lab 21 – ServiceAccounts and SCC

**Objective:** Configure a ServiceAccount with permission to run Pods as any user and deploy an application using that ServiceAccount.

**Task details:**

1. Create a ServiceAccount named `redhat-sa` in the `production` project.
2. Allow the ServiceAccount to use the `anyuid` SCC.
3. Configure the existing application `team` in the `production` project to use the `redhat-sa` ServiceAccount.
4. Do not add or remove any configuration components from the application.
5. Ensure the application produces output when accessed.

**Solution**

```bash
# Create the ServiceAccount
oc create serviceaccount redhat-sa -n production

# Allow the ServiceAccount to use anyuid
oc adm policy add-scc-to-user anyuid -z redhat-sa -n production

# Configure the existing application to use redhat-sa
oc set serviceaccount deployment/team redhat-sa -n production

# Verify the rollout
oc rollout status deployment/team -n production

# Verify the ServiceAccount
oc get deployment team -n production \
  -o jsonpath='{.spec.template.spec.serviceAccountName}{"\n"}'

# Verify the SCC permission
oc auth can-i use scc/anyuid \
  --as=system:serviceaccount:production:redhat-sa

# Check the application resources
oc get pods,svc,routes -n production
```

**Success criteria:** The `redhat-sa` ServiceAccount exists, is allowed to use `anyuid`, and the existing `team` Deployment uses that ServiceAccount without adding or removing application configuration components.

---

<a id="lab-22-install-and-configure-an-operator-file-integrity-operator"></a>
## Lab 22 – Install and Configure an Operator (File Integrity Operator)

**Objective:** Install and configure the File Integrity Operator in OpenShift.

**Task details:**
1. Install the File Integrity Operator.
2. Install the Operator in the `openshift-integrity` project.
3. Set the approval strategy to `Automatic`.
4. Enable cluster monitoring for the `openshift-file-integrity` project.
5. Verify that the Operator is successfully installed.

**Solution**

```bash
# Step 1 – Create the Operator project
oc new-project openshift-integrity

# Step 2 – Create the project for File Integrity monitoring
oc new-project openshift-file-integrity

# Step 3 – Enable cluster monitoring
oc label namespace openshift-file-integrity \
  openshift.io/cluster-monitoring=true
```

**Step 4 – Install the File Integrity Operator**

1. Open the OpenShift Web Console.
2. Navigate to **Ecosystem → Software Catalog (OperatorHub)**.
3. Search for `File Integrity Operator`.
4. Select the Operator and click **Install**.
5. Configure the installation:
  - Installed Namespace: `openshift-integrity`
  - Update Approval: `Automatic`
6. Click **Install**.

**Step 5 – Verify the installation**

```bash
# Check the Subscription
oc get subscriptions -n openshift-integrity

# Check the ClusterServiceVersion
oc get csv -n openshift-integrity

# Check Operator Pods
oc get pods -n openshift-integrity

# Verify cluster monitoring label
oc get namespace openshift-file-integrity --show-labels
```

**Key Concepts**

- **OperatorHub:** Catalog for discovering and installing OpenShift Operators.
- **Subscription:** Defines the Operator package, channel and update approval strategy.
- **Automatic approval:** Automatically approves Operator update InstallPlans.
- **ClusterServiceVersion (CSV):** Represents an installed Operator version.
- **Cluster monitoring:** Enables monitoring of user workloads in a namespace.
- **Namespace label:** `openshift.io/cluster-monitoring=true` enables monitoring for the namespace.

---

<a id="lab-23-networking-expose-applications-through-a-secure-route"></a>
## Lab 23 – Networking: Expose Applications through a Secure Route

**Objective:** Deploy an application in OpenShift and secure external access using an Edge Route with a CA-signed SSL certificate.

**Task details:**
1. Create a project named `business`.
2. Create a Deployment named `marketing`.
3. Use the image `nginxinc/nginx-unprivileged:stable`.
4. Expose the Deployment through a Service.
5. Create an unsecured Route named `marketing-route`.
6. Generate an SSL certificate and private key using the provided `cert-manager.sh` script.
7. The certificate must be CA-signed and use the following subject:
   `/C=US/ST=NV/L=California/O=Hat/OU=IT/CN=webapplication.apps.domain1.exampledomain.com`
8. Configure the existing Route `marketing-route` with Edge TLS termination.
9. The application must be accessible only through:
   `https://webapplication.apps.domain1.exampledomain.com`
10. Ensure that client-to-route communication uses HTTPS and router-to-backend communication remains HTTP.

**Solution**

```bash
# Step 1 – Create the project
oc new-project business

# Step 2 – Create the Deployment
oc create deployment marketing \
  --image=nginxinc/nginx-unprivileged:stable

# Step 3 – Expose the Deployment through a Service
oc expose deployment marketing --port=8080 --target-port=8080

# Step 4 – Create an unsecured Route
oc create route edge marketing-route \
  --service=marketing \
  --port=8080 \
  --hostname=webapplication.apps.domain1.exampledomain.com

# Step 5 – Verify the Route
oc get route marketing-route
```

**Step 6 – Generate the SSL certificate**

Use the provided `cert-manager.sh` script to generate a CA-signed certificate and private key.

The certificate must contain the following subject:

```text
/C=US/ST=NV/L=California/O=Hat/OU=IT/CN=webapplication.apps.domain1.exampledomain.com
```

Check the script's usage instructions to determine the required arguments and output filenames.

For this lab, assume the generated files are:

- `tls.crt` – CA-signed certificate
- `tls.key` – Private key

If the script also provides a CA certificate, keep that file available.

**Step 7 – Configure the Route with a CA-signed certificate using the Web Console**

1. Log in to the OpenShift Web Console.
2. Select the `business` project.
3. Navigate to **Networking → Routes**.
4. Find the Route named `marketing-route`.
5. Open the Route and select **Actions → Edit Route**.
6. Locate the **Security** or **TLS Settings** section.
7. Enable **Secure route**.
8. Configure the following settings:
  - **TLS Termination:** `Edge`
  - **Insecure Traffic:** `Redirect`
9. Open the generated certificate file `tls.crt` on your workstation and copy its complete contents.
10. Paste the certificate into the **Certificate** field.
11. Open the private key file `tls.key` and copy its complete contents.
12. Paste the private key into the **Private Key** field.
13. If the certificate was signed by a separate CA, copy the CA certificate into the **CA Certificate** field.
14. Save the Route configuration.

**Step 8 – Verify the Route**

Navigate to **Networking → Routes** and open `marketing-route`.

Verify:
- The Route is secure.
- TLS termination is set to `Edge`.
- HTTP traffic is redirected to HTTPS.
- The Route uses the correct hostname.

**Step 9 – Test HTTPS access**

```bash
curl -k https://webapplication.apps.domain1.exampledomain.com
```
Expected result: The Nginx welcome page is returned over HTTPS.

### Key Concepts

- **Route:** Exposes an application outside the OpenShift cluster.
- **Edge TLS termination:** TLS is terminated at the OpenShift Router.
- **Backend HTTP:** Communication between the Router and application remains unencrypted HTTP.
- **Certificate:** Public certificate used to secure the HTTPS connection.
- **Private key:** Used by the Router for TLS encryption.
- **CA-signed certificate:** Certificate signed by a trusted Certificate Authority.
- **InsecureEdgeTerminationPolicy: Redirect:** Redirects HTTP requests to HTTPS.

---

<a id="lab-24-automatically-scale-an-application-horizontal-pod-autoscaler"></a>
## Lab 24 – Automatically Scale an Application (Horizontal Pod Autoscaler)

**Objective:** Configure horizontal pod autoscaling (HPA) to automatically scale an application based on CPU utilization.

**Task details:**
1. Use an existing OpenShift project or create a new project.
2. Create a Deployment named `titan`.
3. Configure the CPU request to `50m` per Pod.
4. Configure the CPU limit to `250m` per Pod.
5. Configure horizontal pod autoscaling for the `titan` Deployment with:
  - Minimum number of Pods: `2`
  - Maximum number of Pods: `5`
  - Target average CPU utilization: `75%`
6. Verify the HPA configuration and scaling status.

**Solution**

```bash
# Step 1 – Select an existing project
oc project <project-name>

# Alternatively, create a new project
oc new-project autoscale-demo

# Step 2 – Create the Deployment
oc create deployment titan --image=nginxinc/nginx-unprivileged:stable

# Step 3 – Configure CPU requests and limits
oc set resources deployment titan \
  --requests=cpu=50m \
  --limits=cpu=250m

# Step 4 – Configure horizontal pod autoscaling
oc autoscale deployment titan \
  --min=2 \
  --max=5 \
  --cpu-percent=75

# Step 5 – Verify the Deployment
oc get deployment titan

# Step 6 – Verify the HPA
oc get hpa titan

# View detailed HPA information
oc describe hpa titan

# Verify the Pods
oc get pods
```

**Expected result:**

The HPA should show:

```text
NAME    REFERENCE           TARGETS   MINPODS   MAXPODS
titan   Deployment/titan    0%/75%    2         5
```

The CPU utilization may initially show `<unknown>` while metrics are being collected.

### Key Concepts

- **Horizontal Pod Autoscaler (HPA):** Automatically adjusts the number of Pod replicas based on resource utilization.
- **Minimum replicas:** Minimum number of Pods.
- **Maximum replicas:** Maximum number of Pods.
- **CPU request:** CPU amount used as the reference for calculating utilization.
- **CPU limit:** Maximum CPU amount a container can use.
- **CPU utilization target:** Average CPU utilization relative to the configured CPU request.
- **oc autoscale:** Creates an HPA for an existing Deployment.

---

<a id="lab-25-configure-a-project-template-with-a-limitrange"></a>
## Lab 25 – Configure a Project Template with a LimitRange

**Objective:** Configure OpenShift so that every newly created project automatically receives a LimitRange with predefined memory constraints.

**Task details:**

1. Generate the default OpenShift Project Template.
2. Save it as `project-template.yaml`.
3. Generate a LimitRange YAML using the Web Console.
4. Add the LimitRange to the Project Template.
5. Set the LimitRange name to `<PROJECT_NAME>-limits`.
6. Apply the Project Template in the `openshift-config` namespace.
7. Configure OpenShift to use the Project Template automatically.
8. Monitor the OpenShift API Server pods while the configuration is being applied.
9. Create a new test project.
10. Verify that the LimitRange is automatically created.

**Solution**

**Step 1 – Generate the Project Template**

```bash
oc adm create-bootstrap-project-template -o yaml > project-template.yaml
```

**Step 2 – Edit the Project Template**

```bash
vi project-template.yaml
```

Ensure the template name is:

```yaml
metadata:
  name: project-request
```

Do not remove the existing objects or RoleBindings.

**Step 3 – Create the LimitRange using the Web Console**

1. Switch to the **Administrator** view.
2. Navigate to **Administration → Limit Ranges**.
3. Use the YAML editor to generate a LimitRange.
4. Configure the following requirements:

| Setting | Value |
|---|---|
| Type | Container |
| Minimum memory | `128Mi` |
| Maximum memory | `256Mi` |
| Default memory limit | `256Mi` |
| Default memory request | `256Mi` |

The generated LimitRange YAML should look like this:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limit-range
  namespace: default
spec:
  limits:
  - default:
      memory: 256Mi
    defaultRequest:
      memory: 256Mi
    type: Container
    min:
      memory: 128Mi
    max:
      memory: 256Mi
```

Copy this YAML. Do not create the LimitRange directly in the project. It will be added to the Project Template instead.

**Step 4 – Add the LimitRange to the Project Template**

Open `project-template.yaml` and find the `objects:` section.

Leave the existing RoleBinding objects untouched. Add the LimitRange as another object in the `objects` list:

```yaml
- apiVersion: v1
  kind: LimitRange
  metadata:
    name: mem-limit-range
    namespace: default
  spec:
    limits:
    - default:
        memory: 256Mi
      defaultRequest:
        memory: 256Mi
      type: Container
      min:
        memory: 128Mi
      max:
        memory: 256Mi
```

**Step 5 – Replace the LimitRange name and namespace**

Change the LimitRange metadata to use the project name variable:

```yaml
metadata:
  name: ${PROJECT_NAME}-limits
  namespace: ${PROJECT_NAME}
```

The complete LimitRange object should now look like this:

```yaml
- apiVersion: v1
  kind: LimitRange
  metadata:
    name: ${PROJECT_NAME}-limits
    namespace: ${PROJECT_NAME}
  spec:
    limits:
    - default:
        memory: 256Mi
      defaultRequest:
        memory: 256Mi
      type: Container
      min:
        memory: 128Mi
      max:
        memory: 256Mi
```

OpenShift replaces `${PROJECT_NAME}` with the name of the newly created project.

**Step 6 – Save and apply the Project Template**

```bash
oc apply -f project-template.yaml -n openshift-config
```

Verify the template:

```bash
oc get templates -n openshift-config
```

The template should be named `project-request`.

**Step 7 – Configure OpenShift to use the Project Template**

Edit the cluster project configuration:

```bash
oc edit projects.config.openshift.io cluster
```

Find:

```yaml
spec: {}
```

Replace it with:

```yaml
spec:
  projectRequestTemplate:
    name: project-request
```

Save and exit.

This instructs OpenShift to use the `project-request` template whenever a new project is created through the project request mechanism.

**Step 8 – Monitor the OpenShift API Server pods**

The configuration change may trigger an update of the OpenShift API Server. Monitor the pods:

```bash
oc get pods -n openshift-apiserver -w
```

Wait until the API Server pods are running and ready again. Press `Ctrl+C` to stop monitoring.

**Step 9 – Create a new test project**

```bash
oc new-project sample-project
```

**Step 10 – Verify the automatically created LimitRange**

```bash
oc get limitrange
```

Expected LimitRange name:

```text
sample-project-limits
```

Inspect the LimitRange:

```bash
oc describe limitrange sample-project-limits
```

Verify the following values:

| Setting | Expected value |
|---|---|
| Minimum memory | `128Mi` |
| Maximum memory | `256Mi` |
| Default memory limit | `256Mi` |
| Default memory request | `256Mi` |

### Key Concepts

| Command / Concept | Purpose |
|---|---|
| `oc adm create-bootstrap-project-template` | Generates the default Project Template. |
| `${PROJECT_NAME}` | Variable containing the name of the newly created project. |
| `oc apply -f project-template.yaml -n openshift-config` | Creates or updates the Project Template. |
| `oc edit projects.config.openshift.io cluster` | Configures the cluster to use the Project Template. |
| `projectRequestTemplate` | Specifies which template OpenShift uses for new project requests. |
| `LimitRange` | Defines minimum, maximum and default resource values. |

**EX280 Exam Tips:**

- Creating the Project Template alone is not sufficient. You must also configure OpenShift to use it.
- The template must be stored in the `openshift-config` namespace.
- The template name must match the name configured in `projectRequestTemplate`.
- The `${PROJECT_NAME}` variable ensures that every new project gets its own LimitRange name.
- Existing projects are not automatically updated. The template applies to new project requests.
- A LimitRange controls individual container or Pod resource constraints; a ResourceQuota controls total resource consumption within a project.

**Remember the sequence:**

1. Generate the bootstrap template.
2. Generate the LimitRange YAML.
3. Add the LimitRange to the template.
4. Apply the template.
5. Configure `projectRequestTemplate`.
6. Create a new project and verify the result.

---

<a id="lab-26-configure-network-policies"></a>
## Lab 26 – Configure Network Policies

**Objective:** Configure network traffic restrictions between OpenShift projects using NetworkPolicies.

**Task details:**

An application is running in two OpenShift projects:

- `frontend`
- `backend`

The backend project contains a MySQL application that must only be accessible from an authorized frontend application.

Configure a NetworkPolicy with the following requirements:

1. Create a NetworkPolicy named `db-allow-conn` in the `backend` project.
2. Use the Pod selector `network.openshift.io/policy-group=backend` to select the backend Pods.
3. Allow incoming traffic only from Pods in namespaces with the label `team=security`.
4. Additionally, restrict access to Pods with the label `deployment=sc`.
5. Allow only TCP traffic on port `3306`.
6. Verify the configuration by checking the application logs in the `frontend` project.

**Preparation:**

Use the separate setup script to prepare the frontend and backend projects and deploy the applications. The script also creates the default-deny NetworkPolicy.

**Solution**

**Step 1 – Open the OpenShift Web Console**

1. Log in to the OpenShift Web Console.
2. Switch to the **Administrator** perspective.
3. Navigate to **Networking → NetworkPolicies**.
4. Select the `backend` project.
5. Click **Create NetworkPolicy**.

**Step 2 – Create the NetworkPolicy**

Configure the following:

| Setting | Value |
|---|---|
| Name | `db-allow-conn` |
| Project | `backend` |
| Policy type | Ingress |
| Pod selector | `network.openshift.io/policy-group=backend` |

**Step 3 – Configure the Ingress rule**

Configure the source selectors:

Namespace selector:

| Key | Value |
|---|---|
| `team` | `security` |

Pod selector:

| Key | Value |
|---|---|
| `deployment` | `sc` |

Configure the allowed port:

| Setting | Value |
|---|---|
| Protocol | TCP |
| Port | `3306` |

Save the NetworkPolicy.

**Step 4 – Verify the configuration**

Navigate to **Networking → NetworkPolicies** in the `backend` project and inspect `db-allow-conn`.

Verify that the Pod selector, namespace selector, Pod selector and port match the task requirements.

**Step 5 – Verify application connectivity**

1. Navigate to **Workloads → Deployments**.
2. Select project `frontend`.
3. Open Deployment `frontend-checker`.
4. Open its Pod.
5. Select the **Logs** tab.
6. Verify whether the frontend application can connect to MySQL.

Alternatively, use:

```bash
oc logs deployment/frontend-checker -n frontend
```

### Key Concepts

- **NetworkPolicy:** Controls network traffic to and from selected Pods.
- **Pod selector:** Determines which Pods the policy protects.
- **Namespace selector:** Selects namespaces based on labels.
- **Ingress:** Controls incoming network traffic.
- **NetworkPolicies are additive:** Multiple policies can allow traffic to the same Pod.

**EX280 Exam Tips:**

- Namespace and Pod selectors in the same `from` entry are combined with AND logic.
- A NetworkPolicy only applies to Pods selected by its `podSelector`.
- Always verify namespace labels and Pod labels.
- A default-deny policy does not override an explicit allow rule in another applicable policy.

### Appendix – Cleanup script

Save as `cleanup-network-policy-lab.sh`.

```bash
#!/bin/bash
set -e

echo "Deleting frontend project..."
oc delete project frontend --ignore-not-found

echo "Deleting backend project..."
oc delete project backend --ignore-not-found

echo "Network Policy lab environment removed."
```

Run:

```bash
chmod +x cleanup-network-policy-lab.sh
./cleanup-network-policy-lab.sh
```

---

<a id="lab-27-configure-liveness-probes"></a>
## Lab 27 – Configure Liveness Probes

**Objective:** Configure a liveness probe for an existing application Deployment in OpenShift.

**Task details:**

An application named `cart` is deployed in the `crt-kubernetesway-dev` project using a single-container setup.

Configure a liveness probe for this container with the following requirements:

1. Use a TCP socket check.
2. Configure the probe to check port `8080`.
3. Set the initial delay to `10` seconds.
4. Set the timeout to `30` seconds.

**Solution**

**Step 1 – Select the project**

```bash
oc project crt-kubernetesway-dev
```

**Step 2 – Configure the liveness probe**

```bash
oc set probe deployment/cart \
  --liveness=true \
  --initial-delay-seconds=10 \
  --timeout-seconds=30 \
  --open-tcp=8080
```

**Step 3 – Verify the configuration**

```bash
oc get deployment cart -o yaml
```

Check the container configuration for:

```yaml
livenessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 10
  timeoutSeconds: 30
```

You can also inspect the Deployment:

```bash
oc describe deployment cart
```

### Key Concepts

| Setting | Purpose |
|---|---|
| `livenessProbe` | Checks whether the container is still healthy. |
| `tcpSocket` | Checks whether a TCP connection can be established on the specified port. |
| `port: 8080` | Port used for the health check. |
| `initialDelaySeconds: 10` | Waits 10 seconds after container startup before the first probe. |
| `timeoutSeconds: 30` | Allows up to 30 seconds for each probe to complete. |

**EX280 Exam Tips:**

- A failed liveness probe can cause Kubernetes to restart the container.
- A liveness probe checks whether the application is still running correctly.
- A readiness probe determines whether the application is ready to receive traffic.
- A startup probe gives applications additional time to start.
- Use `oc set probe` to configure probes directly from the command line.

**Remember the command:**

```bash
oc set probe deployment/NAME --liveness=true \
  --open-tcp=PORT \
  --initial-delay-seconds=SECONDS \
  --timeout-seconds=SECONDS
```

---

<a id="lab-28-kustomize-base-resources"></a>
## Lab 28 – Kustomize: Base Resources

**Objective:** Build and deploy a reusable set of Kubernetes resources using Kustomize.

**Task details:**
1. Create a new project named `portal-base`.
2. Create a local directory structure `~/portal-kustomize/base`.
3. Create a Deployment manifest `deployment.yaml` named `portal-web` using image `nginxinc/nginx-unprivileged:stable`, `2` replicas, and Pod label `app=portal`.
4. Create a ClusterIP Service manifest `service.yaml` named `portal-web` exposing port `8080` targeting container port `8080`.
5. Create a `kustomization.yaml` file referencing both manifests.
6. Preview the generated manifests using `oc kustomize` and deploy them using `oc apply -k`.
7. Verify that the Deployment, Pods and Service endpoints are active.

**Solution**

```bash
# Step 1 – Create project and directory
oc new-project portal-base
mkdir -p ~/portal-kustomize/base
cd ~/portal-kustomize/base

# Step 2 – Create deployment.yaml
vi deployment.yaml
```

`deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: portal-web
  labels:
    app: portal
spec:
  replicas: 2
  selector:
    matchLabels:
      app: portal
  template:
    metadata:
      labels:
        app: portal
    spec:
      containers:
      - name: nginx
        image: nginxinc/nginx-unprivileged:stable
        ports:
        - name: http
          containerPort: 8080
```

```bash
# Step 3 – Create service.yaml
vi service.yaml
```

`service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: portal-web
spec:
  selector:
    app: portal
  ports:
  - name: http
    port: 8080
    targetPort: 8080
```

```bash
# Step 4 – Create kustomization.yaml
vi kustomization.yaml
```

`kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
```

```bash
# Step 5 – Preview and apply
oc kustomize .
oc apply -k .

# Step 6 – Verify
oc get deployments,pods,services -n portal-base
oc get endpoints portal-web -n portal-base
```

### Key Concepts

- **Kustomize:** Template-free configuration management built into `oc` (`oc apply -k`).
- **Base:** The common, reusable set of YAML manifests shared across environments.
- **`kustomization.yaml`:** Defines which resources belong to the Kustomize build and what transformations to apply.

**EX280 Exam Tips:**

- Always preview the rendered output with `oc kustomize <dir>` before applying it with `oc apply -k <dir>`.
- `nginxinc/nginx-unprivileged` listens on port `8080` by default, making it compatible with OpenShift's default `restricted` SCC without requiring root privileges.

---

<a id="lab-29-kustomize-overlays-and-patches"></a>
## Lab 29 – Kustomize: Overlays and Patches

**Objective:** Use Kustomize overlays to deploy environment-specific variants (`dev` and `prod`) from a shared base without duplicating YAML files.

**Task details:**
1. Create two target projects: `portal-dev` and `portal-prod`.
2. Reuse the base manifests in `~/portal-kustomize/base` (set base replicas to `1`).
3. Create a `dev` overlay under `~/portal-kustomize/overlays/dev`:
   - Target namespace: `portal-dev`
   - Replicas: `1`
   - Label: `env=dev`
4. Create a `prod` overlay under `~/portal-kustomize/overlays/prod`:
   - Target namespace: `portal-prod`
   - Replicas: `3`
   - Label: `env=prod`
   - Add a JSON/strategic merge patch setting the container CPU request to `100m` and memory request to `128Mi`.
5. Apply both overlays and verify the replica counts, labels and resource requests in both projects.

**Solution**

```bash
# Step 1 – Create projects and overlay directories
oc new-project portal-dev
oc new-project portal-prod

mkdir -p ~/portal-kustomize/overlays/{dev,prod}
cd ~/portal-kustomize

# Step 2 – Create dev overlay
vi overlays/dev/kustomization.yaml
```

`overlays/dev/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: portal-dev
resources:
- ../../base
labels:
- pairs:
    env: dev
replicas:
- name: portal-web
  count: 1
```

```bash
# Step 3 – Create prod resource patch and overlay
vi overlays/prod/resources-patch.yaml
```

`overlays/prod/resources-patch.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: portal-web
spec:
  template:
    spec:
      containers:
      - name: nginx
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
```

```bash
vi overlays/prod/kustomization.yaml
```

`overlays/prod/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: portal-prod
resources:
- ../../base
labels:
- pairs:
    env: prod
replicas:
- name: portal-web
  count: 3
patches:
- path: resources-patch.yaml
```

```bash
# Step 4 – Preview and deploy both overlays
oc kustomize overlays/dev
oc kustomize overlays/prod

oc apply -k overlays/dev
oc apply -k overlays/prod

# Step 5 – Verify
oc get deployment,pods --show-labels -n portal-dev
oc get deployment,pods --show-labels -n portal-prod
oc describe deployment portal-web -n portal-prod | grep -A 4 Requests
```

### Key Concepts

- **Overlay:** A directory referencing a base (`../../base`) and applying environment-specific overrides.
- **`namespace` field:** Overrides the namespace on all resources rendered by that overlay.
- **`replicas` transformer:** Cleanly adjusts replica counts without writing a full patch file.
- **`patches`:** Modifies specific fields (such as resource requests, environment variables or image tags) on a base resource.

**EX280 Exam Tips:**

- When using a strategic merge patch (`patches:`), the `apiVersion`, `kind`, and `metadata.name` in the patch file must match the target resource in the base exactly.
- Make sure the target namespace already exists (`oc new-project`) before running `oc apply -k`, unless the namespace manifest itself is included in the Kustomization.

---

<a id="lab-30-import-export-and-configure-kubernetes-resources"></a>
## Lab 30 – Import, Export and Configure Kubernetes Resources

**Objective:** Export a live Kubernetes resource, clean server-generated metadata, modify its desired state and apply it declaratively.

**Task details:**
1. Create a new project named `legacy-migrate`.
2. Imperatively create a Deployment named `inventory-api` using image `nginxinc/nginx-unprivileged:stable` with `1` replica and expose it on port `8080`.
3. Export the live `inventory-api` Deployment to `inventory-api.yaml`.
4. Clean the exported manifest by removing cluster-generated fields (`status`, `uid`, `resourceVersion`, `creationTimestamp`, `generation`, `managedFields`).
5. Update the manifest to set `replicas: 3` and add an environment variable `APP_MODE=production`.
6. Check the differences with `oc diff` and apply the manifest declaratively.
7. Verify that the live Deployment matches the updated manifest.

**Solution**

```bash
# Step 1 – Create project and imperative resources
oc new-project legacy-migrate
oc create deployment inventory-api --image=nginxinc/nginx-unprivileged:stable
oc expose deployment inventory-api --port=8080

# Step 2 – Export the live Deployment
oc get deployment inventory-api -o yaml > inventory-api.yaml

# Step 3 – Clean and update the manifest
vi inventory-api.yaml
```

Cleaned `inventory-api.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inventory-api
  namespace: legacy-migrate
  labels:
    app: inventory-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: inventory-api
  template:
    metadata:
      labels:
        app: inventory-api
    spec:
      containers:
      - name: nginx-unprivileged
        image: nginxinc/nginx-unprivileged:stable
        env:
        - name: APP_MODE
          value: production
```

```bash
# Step 4 – Check diff and apply declaratively
oc diff -f inventory-api.yaml
oc apply -f inventory-api.yaml

# Step 5 – Verify
oc rollout status deployment/inventory-api
oc get pods -n legacy-migrate
oc set env deployment/inventory-api --list
```

### Key Concepts

- **Imperative vs. Declarative:** `oc create` / `oc expose` creates objects imperatively; `oc apply -f` reconciles live objects with a YAML source of truth.
- **Server-generated fields:** Live exports contain `status`, `uid`, `resourceVersion` and `managedFields` that should be stripped before re-importing into another project or Git repository.
- **`oc diff -f`:** Shows exact line-by-line changes before applying a manifest.

**EX280 Exam Tips:**

- When migrating or cloning a resource from one project to another on the exam, export it with `-o yaml`, strip `namespace`, `uid`, `resourceVersion`, `creationTimestamp`, `managedFields` and `status`, and apply it in the target project.

---

<a id="lab-31-locate-and-examine-container-images"></a>
## Lab 31 – Locate and Examine Container Images

**Objective:** Locate container images in OpenShift ImageStreams and external registries, inspect image metadata, and deploy workloads pinned by immutable image digest.

**Task details:**
1. Create a new project named `image-audit`.
2. Search the cluster's built-in `openshift` namespace for available `httpd` or `nginx` ImageStreams and inspect their tags and full image references.
3. Inspect the remote image `docker.io/nginxinc/nginx-unprivileged:stable` using `skopeo inspect` to determine its architecture, exposed ports and SHA256 digest.
4. Deploy an application named `pinned-web` in `image-audit` using the immutable `@sha256:<DIGEST>` reference instead of a mutable tag.
5. Verify that the running Pod uses the exact requested digest.

**Solution**

```bash
# Step 1 – Create project
oc new-project image-audit

# Step 2 – Locate ImageStreams in the openshift namespace
oc get imagestreams -n openshift | grep -E 'httpd|nginx'
oc describe imagestream httpd -n openshift

# Step 3 – Inspect remote image metadata and digest
skopeo inspect docker://docker.io/nginxinc/nginx-unprivileged:stable

# Extract just the digest
DIGEST=$(skopeo inspect --format '{{.Digest}}' docker://docker.io/nginxinc/nginx-unprivileged:stable)
echo $DIGEST

# Step 4 – Deploy using the immutable image digest
oc create deployment pinned-web \
  --image="docker.io/nginxinc/nginx-unprivileged@${DIGEST}"

# Step 5 – Verify the Pod image and resolved imageID
oc rollout status deployment/pinned-web
oc get pod -l app=pinned-web -o jsonpath='{.items[0].spec.containers[0].image}{"\n"}'
oc get pod -l app=pinned-web -o jsonpath='{.items[0].status.containerStatuses[0].imageID}{"\n"}'
```

### Key Concepts

| Reference Type | Format | Behavior |
|---|---|---|
| **Tag** | `registry/repo/image:tag` | Mutable pointer; underlying image content can change when rebuilt. |
| **Digest** | `registry/repo/image@sha256:<hash>` | Content-addressed immutable identifier; guarantees identical image layers. |
| **ImageStream** | OpenShift resource (`is`) | Tracks container image tags and digests inside an OpenShift project. |

**EX280 Exam Tips:**

- If an exam question asks you to deploy a specific image by **digest**, always use the `@sha256:...` separator (never `:sha256:...`).
- Use `skopeo inspect docker://<image>` when you need to find out which user ID, entrypoint or exposed port an image uses before deploying it.

---

<a id="lab-32-query-format-and-filter-kubernetes-resources"></a>
## Lab 32 – Query, Format and Filter Kubernetes Resources

**Objective:** Query, filter, sort and format Kubernetes and OpenShift resource attributes using CLI flags, field selectors and custom output formats.

**Task details:**
1. Create a new project named `query-lab`.
2. Deploy three applications:
   - `web-alpha` (image `nginxinc/nginx-unprivileged:stable`, `2` replicas, labels `tier=frontend,env=prod`)
   - `web-beta` (image `nginxinc/nginx-unprivileged:alpine`, `1` replica, labels `tier=frontend,env=dev`)
   - `api-core` (image `nginxinc/nginx-unprivileged:stable`, `1` replica, labels `tier=backend,env=prod`)
3. Query only Deployments matching `env=prod` and `tier=frontend`.
4. List all Pods in `query-lab` using `--field-selector` to show only Pods in the `Running` phase.
5. Display a custom table (`-o custom-columns`) showing `NAME`, `IMAGE` and `REPLICAS` for all Deployments in `query-lab`.
6. Save a sorted list of cluster events in `query-lab` to `/tmp/query-events.txt`.

**Solution**

```bash
# Step 1 – Create project and deployments
oc new-project query-lab

oc create deployment web-alpha --image=nginxinc/nginx-unprivileged:stable --replicas=2
oc label deployment web-alpha tier=frontend env=prod

oc create deployment web-beta --image=nginxinc/nginx-unprivileged:alpine --replicas=1
oc label deployment web-beta tier=frontend env=dev

oc create deployment api-core --image=nginxinc/nginx-unprivileged:stable --replicas=1
oc label deployment api-core tier=backend env=prod

# Step 2 – Filter by multiple labels
oc get deployments -l tier=frontend,env=prod
oc get deployments -l 'env in (prod,dev)' --show-labels

# Step 3 – Filter by field selector
oc get pods --field-selector=status.phase=Running -o wide

# Step 4 – Custom columns output
oc get deployments \
  -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image,REPLICAS:.spec.replicas

# Step 5 – Sort events by timestamp and export
oc get events --sort-by=.lastTimestamp > /tmp/query-events.txt
cat /tmp/query-events.txt
```

### Key Concepts

| Flag / Option | Purpose |
|---|---|
| `-l key=value,key2=value2` | Filters resources by matching labels (AND logic). |
| `--field-selector=...` | Filters resources based on API object fields (e.g. `status.phase=Running`). |
| `--sort-by=.lastTimestamp` | Sorts output chronologically by a JSON field path. |
| `-o custom-columns=...` | Prints a clean table with only the requested JSON paths. |
| `-o jsonpath='{...}'` | Extracts a raw value for scripting or shell variables. |

**EX280 Exam Tips:**

- You do not need to memorize complex `jsonpath` loops for the exam; `-o wide`, `-o yaml | grep`, and `oc get --help` (which contains copy-pasteable `custom-columns` and `jsonpath` examples) are more than sufficient.

---

<a id="lab-33-cluster-health-status-events-and-alerts"></a>
## Lab 33 – Cluster Health, Status, Events and Alerts

**Objective:** Assess cluster health, inspect ClusterOperators, node conditions, warning events, and silence or inspect monitoring alerts.

**Task details:**
1. Check the overall OpenShift cluster version and upgrade status.
2. Verify all `ClusterOperators` and identify any operator where `AVAILABLE` is not `True`, `PROGRESSING` is `True`, or `DEGRADED` is `True`.
3. Inspect all cluster nodes, verify their `Ready` status, roles, and check for any `MemoryPressure`, `DiskPressure`, or unschedulable cordons (`SchedulingDisabled`).
4. Query all `Warning` events across the entire cluster sorted by timestamp.
5. Open the OpenShift Web Console (**Observe → Alerting → Alerts**), inspect active alerts, and create a 1-hour Silence for a non-critical `Watchdog` alert.

**Solution**

```bash
# Step 1 – Check cluster version and status
oc get clusterversion
oc describe clusterversion version

# Step 2 – Check ClusterOperators
oc get clusteroperators
# Quick filter for operators not in normal state (True / False / False):
oc get co | awk '$3 != "True" || $4 != "False" || $5 != "False"'

# Step 3 – Check nodes and conditions
oc get nodes -o wide
oc describe nodes | grep -E "Name:|Roles:|Taints:|Ready|Pressure"

# Step 4 – Filter Warning events across all namespaces
oc get events -A --field-selector=type=Warning --sort-by=.lastTimestamp
```

**Step 5 – Inspect and silence an alert in the Web Console**

1. Log in to the OpenShift Web Console as an administrator.
2. Switch to the **Administrator** perspective.
3. Navigate to **Observe → Alerting → Alerts**.
4. Filter by **Alert State: Firing** to review active cluster alerts.
5. Click on the `Watchdog` alert (or an active test alert) and click **Silence Alert**.
6. Configure:
   - **Duration:** `1h`
   - **Comment:** `EX280 practice maintenance silence`
7. Click **Silence** and verify it appears under **Observe → Alerting → Silences**.

### Key Concepts

- **ClusterOperator (`co`):** Represents a core OpenShift control-plane or infrastructure component; healthy state is `AVAILABLE=True`, `PROGRESSING=False`, `DEGRADED=False`.
- **Node Conditions:** `Ready=True` with `DiskPressure=False`, `MemoryPressure=False`, `PIDPressure=False`.
- **Warning Events:** Highlight scheduling failures, volume mount errors, and image pull issues.
- **Alert Silences:** Temporarily mute notifications for known/expected firing alerts without disabling the underlying PrometheusRule.

**EX280 Exam Tips:**

- If a question states *"the cluster is experiencing issues"* or *"a node is not scheduling Pods"*, check `oc get nodes` (for `SchedulingDisabled` / `NotReady` / taints) and `oc get co` first.

---

<a id="lab-34-logs-and-containerpod-troubleshooting"></a>
## Lab 34 – Logs and Container/Pod Troubleshooting

**Objective:** Diagnose and resolve common Pod startup and runtime failures (`ImagePullBackOff`, `CrashLoopBackOff`, and `CreateContainerConfigError`).

**Task details:**
1. Create a new project named `troubleshoot-lab`.
2. Deploy three broken workloads:
   - `app-bad-image`: Deployment using non-existent image `nginxinc/nginx-unprivileged:v99.99`
   - `app-crash`: Deployment using image `registry.access.redhat.com/ubi9/ubi` running command `["/bin/sh", "-c", "echo Starting app; exit 1"]`
   - `app-missing-cfg`: Deployment using image `nginxinc/nginx-unprivileged:stable` referencing a non-existent ConfigMap `missing-env-cm` via `envFrom`
3. Diagnose each failing Pod using `oc get pods`, `oc describe pod`, `oc get events`, and `oc logs` (including `--previous`).
4. Fix all three Deployments so that every Pod reaches `Running` (`1/1 Ready`):
   - Update `app-bad-image` to `nginxinc/nginx-unprivileged:stable`
   - Update `app-crash` command to `["/bin/sh", "-c", "echo Starting app; sleep 3600"]`
   - Create the missing ConfigMap `missing-env-cm` with `ENV_READY=true`

**Solution**

```bash
# Step 1 – Create project and broken deployments
oc new-project troubleshoot-lab

# 1. ImagePullBackOff
oc create deployment app-bad-image --image=nginxinc/nginx-unprivileged:v99.99

# 2. CrashLoopBackOff
cat <<EOF | oc apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-crash
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-crash
  template:
    metadata:
      labels:
        app: app-crash
    spec:
      containers:
      - name: worker
        image: registry.access.redhat.com/ubi9/ubi
        command: ["/bin/sh", "-c", "echo Starting app; exit 1"]
EOF

# 3. CreateContainerConfigError
cat <<EOF | oc apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-missing-cfg
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-missing-cfg
  template:
    metadata:
      labels:
        app: app-missing-cfg
    spec:
      containers:
      - name: web
        image: nginxinc/nginx-unprivileged:stable
        envFrom:
        - configMapRef:
            name: missing-env-cm
EOF

# Step 2 – Diagnose failures
oc get pods
oc get events --sort-by=.lastTimestamp

# Inspect specific Pod details and previous crash logs
oc describe pod -l app=app-bad-image
oc logs -l app=app-crash --previous
oc describe pod -l app=app-missing-cfg

# Step 3 – Fix all three issues
# Fix 1: Correct image tag
oc set image deployment/app-bad-image nginx-unprivileged=nginxinc/nginx-unprivileged:stable

# Fix 2: Patch container command
oc patch deployment app-crash --type='json' \
  -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/command", "value": ["/bin/sh", "-c", "echo Starting app; sleep 3600"]}]'

# Fix 3: Create missing ConfigMap
oc create configmap missing-env-cm --from-literal=ENV_READY=true

# Step 4 – Verify recovery
oc get pods -w
```

### Key Concepts

| Pod Status | Root Cause | First Diagnostic Command |
|---|---|---|
| `Pending` | Insufficient cluster CPU/memory, node taints, or unbound PVC | `oc describe pod <pod>` |
| `ImagePullBackOff` | Wrong image name/tag, registry unreachable, or missing pull secret | `oc describe pod <pod>` |
| `CrashLoopBackOff` | Container starts and immediately exits with non-zero code | `oc logs <pod> --previous` |
| `CreateContainerConfigError` | Referenced Secret or ConfigMap does not exist | `oc describe pod <pod>` |

**EX280 Exam Tips:**

- Always check `oc logs <pod> --previous` when a container is in `CrashLoopBackOff` to capture the error message right before the container terminated.

---

<a id="lab-35-use-openshift-product-documentation"></a>
## Lab 35 – Use OpenShift Product Documentation

**Objective:** Use `oc explain`, CLI help, server-side dry runs, and version-matched OpenShift documentation to build valid resource manifests without memorizing field syntax.

**Task details:**
1. Determine the exact OpenShift version running on the cluster.
2. Create a new project named `docs-validation`.
3. Using only `oc explain` (without external internet search), look up the exact YAML structure for a `PodDisruptionBudget` (`policy/v1`) and write a manifest `pdb.yaml` named `web-pdb` that requires `minAvailable: 1` for Pods with label `app=web`.
4. Validate `pdb.yaml` against the API server using `--dry-run=server` before applying it.
5. Apply `pdb.yaml` and verify the `PodDisruptionBudget` resource.

**Solution**

```bash
# Step 1 – Check exact cluster version
oc get clusterversion version
oc version

# Step 2 – Create project
oc new-project docs-validation

# Step 3 – Query live API schema using oc explain
oc api-resources | grep -i disruption
oc explain poddisruptionbudget --api-version=policy/v1
oc explain poddisruptionbudget.spec --api-version=policy/v1

# Step 4 – Create pdb.yaml based on oc explain output
vi pdb.yaml
```

`pdb.yaml`:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: web
```

```bash
# Step 5 – Server-side validation and apply
oc apply --dry-run=server -f pdb.yaml
oc apply -f pdb.yaml

# Verify
oc get pdb web-pdb
oc describe pdb web-pdb
```

### Key Concepts

- **`oc explain <resource>.<field>`:** Queries the OpenShift API server's OpenAPI schema directly for exact field names, data types, and descriptions.
- **`--dry-run=server`:** Sends the manifest to the API server for full admission and schema validation without persisting the object.
- **Version matching:** Always verify `oc get clusterversion` before consulting `https://docs.openshift.com/` or offline exam documentation so API versions match your cluster.

**EX280 Exam Tips:**

- `oc explain` works completely offline in the exam environment and is the fastest way to verify exact YAML indentation and field names (such as `networkpolicy.spec.ingress.from` or `cronjob.spec.jobTemplate`).

---

<a id="lab-36-ingress-controller-and-cluster-network-ingress"></a>
## Lab 36 – Ingress Controller and Cluster Network Ingress

**Objective:** Inspect the OpenShift IngressOperator configuration, verify router pods and ingress domains, and configure custom Route admission and ingress behavior.

**Task details:**
1. Inspect the default `IngressController` in `openshift-ingress-operator` to identify:
   - The cluster default ingress domain
   - The current number of router replicas
   - The endpoint publishing strategy (`HostNetwork`, `LoadBalancerService`, etc.)
2. Create a new project named `ingress-lab` and deploy `web-app` using image `nginxinc/nginx-unprivileged:stable` exposed on port `8080`.
3. Create an HTTP Route named `web-app-route` and verify which router admitted the Route under `status.ingress`.
4. Scale the default `IngressController` router replicas to `2` (or inspect/restore its original replica count) and verify the router Pods in `openshift-ingress`.

**Solution**

```bash
# Step 1 – Inspect default IngressController and cluster ingress config
oc get ingresscontroller default -n openshift-ingress-operator
oc describe ingresscontroller default -n openshift-ingress-operator
oc get ingress.config.openshift.io cluster -o jsonpath='{.spec.domain}{"\n"}'

# Check router pods in openshift-ingress
oc get pods -n openshift-ingress -o wide

# Step 2 – Deploy test application and Route
oc new-project ingress-lab
oc create deployment web-app --image=nginxinc/nginx-unprivileged:stable
oc expose deployment web-app --port=8080
oc expose service web-app --name=web-app-route

# Step 3 – Verify Route admission and test HTTP response
oc get route web-app-route -o yaml | grep -A 10 "status:"
HOST=$(oc get route web-app-route -o jsonpath='{.spec.host}')
curl -I "http://${HOST}"

# Step 4 – Check/scale IngressController replicas (record original count first)
ORIG_REPLICAS=$(oc get ingresscontroller default -n openshift-ingress-operator -o jsonpath='{.spec.replicas}')
echo "Original replicas: ${ORIG_REPLICAS}"

oc patch ingresscontroller default -n openshift-ingress-operator \
  --type=merge -p '{"spec":{"replicas":2}}'
oc get pods -n openshift-ingress

# Restore original replica count
oc patch ingresscontroller default -n openshift-ingress-operator \
  --type=merge -p "{\"spec\":{\"replicas\":${ORIG_REPLICAS}}}"
```

### Key Concepts

- **IngressController (`openshift-ingress-operator`):** Manages the HAProxy router deployment in `openshift-ingress`.
- **Cluster Ingress Domain:** Typically `apps.<cluster-name>.<base-domain>`, used to auto-generate hostnames for Routes when `--hostname` is omitted.
- **Route Admission:** Confirmed in `status.ingress[].conditions` (`Type: Admitted`, `Status: True`).

**EX280 Exam Tips:**

- If a Route is created but returns `503 Service Unavailable` or is not admitted, check `oc describe route <name>` for admission errors (such as duplicate hostnames or namespace ownership restrictions) and verify `oc get endpoints <service>`.

---

<a id="lab-37-software-defined-networking-and-network-troubleshooting"></a>
## Lab 37 – Software Defined Networking and Network Troubleshooting

**Objective:** Troubleshoot Pod-to-Service connectivity issues caused by mismatched Service selectors, wrong targetPorts, and restrictive NetworkPolicies.

**Task details:**
1. Create a new project named `sdn-debug`.
2. Deploy a backend web server `payments-api` using image `nginxinc/nginx-unprivileged:stable` with Pod label `app=payments,tier=api`.
3. Create a broken Service `payments-svc` that selects `app=payment` (typo) on `port: 8080` and `targetPort: 80` (wrong port), plus a default-deny NetworkPolicy `deny-all` on all Pods in `sdn-debug`.
4. Deploy a client Pod `debug-client` (`registry.access.redhat.com/ubi9/ubi`) and test connectivity to `http://payments-svc:8080`.
5. Diagnose and fix all three network issues:
   - Fix the Service selector to `app=payments`
   - Fix the Service `targetPort` to `8080`
   - Create a NetworkPolicy `allow-client-to-payments` allowing ingress TCP traffic on port `8080` to Pods with `app=payments`
6. Verify that `curl -I http://payments-svc:8080` from `debug-client` succeeds with `HTTP/1.1 200 OK`.

**Solution**

```bash
# Step 1 – Create project and broken setup
oc new-project sdn-debug

oc create deployment payments-api --image=nginxinc/nginx-unprivileged:stable
oc patch deployment payments-api --type=merge \
  -p '{"spec":{"template":{"metadata":{"labels":{"app":"payments","tier":"api"}}}}}'

# Create broken Service (wrong selector & wrong targetPort)
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Service
metadata:
  name: payments-svc
spec:
  selector:
    app: payment
  ports:
  - port: 8080
    targetPort: 80
EOF

# Apply default-deny NetworkPolicy
cat <<EOF | oc apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
EOF

# Deploy diagnostic client Pod
oc run debug-client --image=registry.access.redhat.com/ubi9/ubi \
  --restart=Never --command -- sleep 3600
oc wait --for=condition=Ready pod/debug-client --timeout=60s

# Step 2 – Diagnose Service endpoints, DNS and connectivity
oc get endpoints payments-svc
oc get pods --show-labels
oc get networkpolicy
oc exec debug-client -- curl -sI --connect-timeout 3 http://payments-svc:8080 || echo "Connection failed"

# Step 3 – Fix Service selector and targetPort
oc patch service payments-svc --type=merge \
  -p '{"spec":{"selector":{"app":"payments"},"ports":[{"port":8080,"targetPort":8080}]}}'

# Verify endpoints now populate
oc get endpoints payments-svc

# Step 4 – Allow ingress traffic on port 8080 via NetworkPolicy
cat <<EOF | oc apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-to-payments
spec:
  podSelector:
    matchLabels:
      app: payments
  policyTypes:
  - Ingress
  ingress:
  - ports:
    - protocol: TCP
      port: 8080
EOF

# Step 5 – Verify end-to-end connectivity
oc exec debug-client -- curl -sI http://payments-svc:8080
```

### Key Concepts

- **Endpoints (`oc get endpoints`):** The single most important check for Service troubleshooting. Empty endpoints always mean the Service `spec.selector` does not match any `Ready` Pod labels.
- **`port` vs `targetPort`:** `port` is exposed on the ClusterIP Service; `targetPort` must match the port the container process actually listens on (`8080` for unprivileged nginx).
- **NetworkPolicy `port` matching:** Evaluates against the Pod's `targetPort` (`8080`), not the Service port if they differ.

**EX280 Exam Tips:**

- Follow this exact 4-step network troubleshooting sequence on the exam:
  1. `oc get pods --show-labels` (are Pods `Ready` and properly labelled?)
  2. `oc get endpoints <svc>` (does the Service resolve to Pod IPs?)
  3. Check `targetPort` vs container listening port (`oc describe svc <svc>`)
  4. `oc get networkpolicy` (is ingress/egress blocked by a policy?)

---

<a id="lab-38-tls-for-external-and-internal-application-traffic"></a>
## Lab 38 – TLS for External and Internal Application Traffic

**Objective:** Configure Edge, Re-encrypt, and Passthrough Routes and understand where TLS termination occurs for external and internal traffic.

**Task details:**
1. Create a new project named `tls-modes`.
2. Deploy an HTTP backend `web-http` (`nginxinc/nginx-unprivileged:stable`, port `8080`) and expose it via Service `web-http`.
3. Generate a self-signed certificate and key (`tls.crt`, `tls.key`) for `*.apps.ocp4.example.com` and store them in a TLS Secret named `backend-tls-secret`.
4. Deploy a TLS-enabled backend `web-tls` (`registry.access.redhat.com/ubi9/ubi`) running `openssl s_server` on port `8443` mounting `backend-tls-secret`, and expose it via Service `web-tls`.
5. Create three Routes:
   - `route-edge`: Edge termination pointing to `web-http` with `Redirect` for insecure HTTP traffic
   - `route-reencrypt`: Re-encrypt termination pointing to `web-tls` using `--dest-ca-cert=tls.crt`
   - `route-passthrough`: Passthrough termination pointing to `web-tls`
6. Test all three HTTPS endpoints with `curl -k` and verify the table of termination behaviors.

**Solution**

```bash
# Step 1 – Create project and HTTP backend
oc new-project tls-modes
oc create deployment web-http --image=nginxinc/nginx-unprivileged:stable
oc expose deployment web-http --port=8080

# Step 2 – Generate test certificate and TLS Secret
openssl req -x509 -nodes -days 30 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=tls-modes.example.test"

oc create secret tls backend-tls-secret --cert=tls.crt --key=tls.key

# Step 3 – Deploy TLS backend (port 8443)
cat <<EOF | oc apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-tls
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-tls
  template:
    metadata:
      labels:
        app: web-tls
    spec:
      containers:
      - name: tls-server
        image: registry.access.redhat.com/ubi9/ubi
        command: ["/bin/sh", "-c"]
        args:
        - exec openssl s_server -accept 8443 -cert /certs/tls.crt -key /certs/tls.key -www
        ports:
        - name: tls
          containerPort: 8443
        volumeMounts:
        - name: certificate
          mountPath: /certs
          readOnly: true
      volumes:
      - name: certificate
        secret:
          secretName: backend-tls-secret
---
apiVersion: v1
kind: Service
metadata:
  name: web-tls
spec:
  selector:
    app: web-tls
  ports:
  - name: tls
    port: 8443
    targetPort: tls
EOF

oc rollout status deployment/web-tls

# Step 4 – Create Edge, Re-encrypt, and Passthrough Routes
oc create route edge route-edge --service=web-http --insecure-policy=Redirect

oc create route reencrypt route-reencrypt --service=web-tls \
  --cert=tls.crt --key=tls.key --dest-ca-cert=tls.crt

oc create route passthrough route-passthrough --service=web-tls

# Step 5 – Verify all three Routes
oc get routes
curl -kI "https://$(oc get route route-edge -o jsonpath='{.spec.host}')"
curl -kI "https://$(oc get route route-reencrypt -o jsonpath='{.spec.host}')"
curl -kI "https://$(oc get route route-passthrough -o jsonpath='{.spec.host}')"
```

### Key Concepts

| Termination Type | TLS Terminates At | Router → Pod Traffic | CLI Command |
|---|---|---|---|
| **Edge** | OpenShift Router | Unencrypted HTTP | `oc create route edge` |
| **Re-encrypt** | OpenShift Router + Backend Pod | Re-encrypted HTTPS | `oc create route reencrypt --dest-ca-cert=...` |
| **Passthrough** | Backend Pod directly | Encrypted TLS (untouched by router) | `oc create route passthrough` |

**EX280 Exam Tips:**

- For **Re-encrypt** Routes, `--dest-ca-cert` is required so the OpenShift Router trusts the certificate presented by the internal backend Pod.
- For **Passthrough** Routes, the router never decrypts the traffic, so `--insecure-policy=Redirect` cannot be used (HTTP requests cannot be redirected at the HTTP layer).

---

<a id="lab-39-configure-a-loadbalancer-service"></a>
## Lab 39 – Configure a LoadBalancer Service

**Objective:** Expose an application using a `LoadBalancer` Service and compare its behavior with `ClusterIP` and `NodePort` Services.

**Task details:**
1. Create a new project named `lb-service-lab`.
2. Create a Deployment named `gateway-app` using image `nginxinc/nginx-unprivileged:stable` with `2` replicas.
3. Expose `gateway-app` using a Service of type `LoadBalancer` named `gateway-lb` on port `80` targeting container port `8080`.
4. Also expose `gateway-app` using a `NodePort` Service named `gateway-nodeport` on port `8080`.
5. Inspect both Services (`EXTERNAL-IP`, allocated `NodePort`, and `Endpoints`) and verify connectivity.

**Solution**

```bash
# Step 1 – Create project and Deployment
oc new-project lb-service-lab
oc create deployment gateway-app --image=nginxinc/nginx-unprivileged:stable --replicas=2

# Step 2 – Create LoadBalancer Service
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Service
metadata:
  name: gateway-lb
spec:
  type: LoadBalancer
  selector:
    app: gateway-app
  ports:
  - name: http
    port: 80
    targetPort: 8080
EOF

# Step 3 – Create NodePort Service for comparison
oc expose deployment gateway-app \
  --name=gateway-nodeport \
  --type=NodePort \
  --port=8080 \
  --target-port=8080

# Step 4 – Inspect Services and Endpoints
oc get services -o wide
oc describe service gateway-lb
oc get endpoints gateway-lb
```

### Key Concepts

| Service Type | Accessibility | Use Case |
|---|---|---|
| `ClusterIP` | Internal cluster IP only | Service-to-service communication inside OpenShift |
| `NodePort` | `<NodeIP>:<30000-32767>` on every node | Direct node-level port exposure without L7 routing |
| `LoadBalancer` | External IP/hostname provisioned by cloud/MetalLB | Exposing non-HTTP or dedicated L4 services externally |

**EX280 Exam Tips:**

- On cloud providers or clusters configured with MetalLB, `EXTERNAL-IP` populates automatically. On standalone/CRC lab clusters without an external LB provider, `EXTERNAL-IP` remains `<pending>`, while the underlying `NodePort` is still allocated and functional.

---

<a id="lab-40-expose-non-http-applications-with-sni"></a>
## Lab 40 – Expose Non-HTTP Applications with SNI

**Objective:** Expose a TLS-encrypted non-HTTP TCP service externally through an OpenShift Passthrough Route using TLS Server Name Indication (SNI).

**Task details:**
1. Create a new project named `sni-nonhttp`.
2. Generate a self-signed certificate and key (`sni.crt`, `sni.key`) with `CN=tcp-echo.apps.ocp4.example.com` and create a TLS Secret named `sni-cert-secret`.
3. Deploy a raw TLS TCP echo server `tcp-echo` using image `registry.access.redhat.com/ubi9/ubi` listening on port `9443` via `openssl s_server -accept 9443 -cert /certs/sni.crt -key /certs/sni.key`.
4. Expose `tcp-echo` via a ClusterIP Service `tcp-echo-svc` on port `9443`.
5. Create a **Passthrough** Route named `tcp-echo-route` with hostname `tcp-echo.apps.ocp4.example.com` pointing to `tcp-echo-svc`.
6. Verify SNI routing using `openssl s_client -connect <ROUTER_IP>:443 -servername tcp-echo.apps.ocp4.example.com`.

**Solution**

```bash
# Step 1 – Create project and TLS Secret
oc new-project sni-nonhttp

openssl req -x509 -nodes -days 30 -newkey rsa:2048 \
  -keyout sni.key -out sni.crt \
  -subj "/CN=tcp-echo.apps.ocp4.example.com"

oc create secret tls sni-cert-secret --cert=sni.crt --key=sni.key

# Step 2 – Deploy raw TLS TCP application and Service
cat <<EOF | oc apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tcp-echo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: tcp-echo
  template:
    metadata:
      labels:
        app: tcp-echo
    spec:
      containers:
      - name: tls-echo
        image: registry.access.redhat.com/ubi9/ubi
        command: ["/bin/sh", "-c"]
        args:
        - exec openssl s_server -accept 9443 -cert /certs/sni.crt -key /certs/sni.key
        ports:
        - name: tls-tcp
          containerPort: 9443
        volumeMounts:
        - name: certs
          mountPath: /certs
          readOnly: true
      volumes:
      - name: certs
        secret:
          secretName: sni-cert-secret
---
apiVersion: v1
kind: Service
metadata:
  name: tcp-echo-svc
spec:
  selector:
    app: tcp-echo
  ports:
  - name: tls-tcp
    port: 9443
    targetPort: tls-tcp
EOF

# Step 3 – Create Passthrough Route with explicit SNI hostname
oc create route passthrough tcp-echo-route \
  --service=tcp-echo-svc \
  --port=tls-tcp \
  --hostname=tcp-echo.apps.ocp4.example.com

# Step 4 – Verify Route and test SNI handshake
oc get route tcp-echo-route
ROUTER_IP=$(oc get pods -n openshift-ingress -o jsonpath='{.items[0].status.hostIP}')
echo "QUIT" | openssl s_client -connect "${ROUTER_IP}:443" -servername tcp-echo.apps.ocp4.example.com
```

### Key Concepts

- **SNI (Server Name Indication):** Extension to the TLS protocol where the client indicates the target hostname during the unencrypted TLS `ClientHello` handshake.
- **Passthrough Route for Non-HTTP:** Allows OpenShift's HAProxy router to route non-HTTP TLS protocols (such as PostgreSQL over TLS, MQTT, or custom TCP/TLS services) on port `443` without terminating TLS.
- **Unencrypted Non-HTTP TCP:** Cannot use OpenShift Routes because there is no HTTP `Host` header or TLS SNI `ClientHello`; must use `LoadBalancer` or `NodePort` instead.

**EX280 Exam Tips:**

- Whenever an exam task asks to *"expose a non-HTTP application using SNI"* or *"expose a TLS database/TCP service via a Route"*, the required solution is always a **Passthrough Route** (`termination: passthrough`).

---

<a id="lab-41-operator-lifecycle-uninstall-and-delete"></a>
## Lab 41 – Operator Lifecycle: Uninstall and Delete

**Objective:** Properly uninstall an Operator and clean up its Subscription, ClusterServiceVersion (CSV), Custom Resource Definitions (CRDs), and namespace.

**Task details:**
1. Verify the installed `File Integrity Operator` in the `openshift-integrity` namespace (installed in Lab 22).
2. Check for any active Custom Resources (such as `FileIntegrity` objects) managed by the Operator and delete them if present.
3. Uninstall the Operator by deleting its `Subscription` in `openshift-integrity`.
4. Delete the remaining `ClusterServiceVersion` (`CSV`) in `openshift-integrity`.
5. Remove the `OperatorGroup` and delete the `openshift-integrity` and `openshift-file-integrity` namespaces.
6. Verify that no Subscriptions, CSVs, or Operator Pods remain in those namespaces.

**Solution**

```bash
# Step 1 – Inspect installed Operator resources
oc get subscriptions,csv,installplans,operatorgroups -n openshift-integrity

# Step 2 – Check and delete any Custom Resources created by the Operator
oc get fileintegrities -A --ignore-not-found

# Step 3 – Delete the Subscription (stops future updates/reinstalls)
SUB_NAME=$(oc get subscriptions -n openshift-integrity -o jsonpath='{.items[0].metadata.name}')
oc delete subscription "${SUB_NAME}" -n openshift-integrity

# Step 4 – Delete the ClusterServiceVersion (removes Operator Deployment & RBAC)
CSV_NAME=$(oc get csv -n openshift-integrity -o jsonpath='{.items[0].metadata.name}')
oc delete csv "${CSV_NAME}" -n openshift-integrity

# Step 5 – Delete OperatorGroup and namespaces
oc delete operatorgroup --all -n openshift-integrity
oc delete project openshift-integrity openshift-file-integrity

# Step 6 – Verify removal
oc get subscriptions,csv -A | grep -i integrity || echo "Operator completely removed"
```

### Key Concepts

| Resource | Role in Operator Lifecycle | Effect of Deletion |
|---|---|---|
| **Subscription** | Connects an Operator catalog package to an `InstallPlan` | Stops OLM from installing or upgrading the Operator |
| **ClusterServiceVersion (CSV)** | Defines the running Operator Deployment, RBAC, and owned CRDs | Removes the Operator controller Pods and roles |
| **OperatorGroup** | Defines which namespaces the Operator watches | Required only while an Operator is installed in that namespace |
| **CRD** | Cluster-wide API schema extension | Preserved by default so existing Custom Resource data is not lost |

**EX280 Exam Tips:**

- Deleting only the `Subscription` does **not** remove the running Operator Pod—you must also delete the `ClusterServiceVersion` (`oc delete csv <name>`), or uninstall the Operator via **Operators → Installed Operators → Actions → Uninstall Operator** in the Web Console.

---

<a id="lab-42-run-privileged-applications-and-manage-scc"></a>
## Lab 42 – Run Privileged Applications and Manage SCC

**Objective:** Troubleshoot an application failing due to Security Context Constraints (SCC), create a dedicated ServiceAccount, and grant the minimum required SCC (`anyuid` or `privileged`).

**Task details:**
1. Create a new project named `legacy-root-app`.
2. Deploy an application named `root-nginx` using the upstream `docker.io/library/nginx:1.25` image (which requires running as UID `0` / root and binding to port `80`).
3. Observe why the Pod fails to start under the default `restricted` SCC.
4. Create a dedicated ServiceAccount named `nginx-root-sa` in `legacy-root-app`.
5. Grant the `anyuid` SCC to `nginx-root-sa`.
6. Assign `nginx-root-sa` to the `root-nginx` Deployment and verify that the Pod starts successfully and reports `openshift.io/scc: anyuid`.
7. Also verify how to grant and verify the `privileged` SCC for a system daemon ServiceAccount `sys-agent-sa`, then revoke it.

**Solution**

```bash
# Step 1 – Create project and deploy root-requiring container
oc new-project legacy-root-app
oc create deployment root-nginx --image=docker.io/library/nginx:1.25

# Step 2 – Observe SCC failure in logs/events
oc get pods
oc logs deployment/root-nginx || oc describe pod -l app=root-nginx

# Step 3 – Create dedicated ServiceAccount and grant anyuid SCC
oc create serviceaccount nginx-root-sa -n legacy-root-app
oc adm policy add-scc-to-user anyuid -z nginx-root-sa -n legacy-root-app

# Step 4 – Assign ServiceAccount to the Deployment
oc set serviceaccount deployment/root-nginx nginx-root-sa -n legacy-root-app
oc rollout status deployment/root-nginx

# Step 5 – Verify Pod status and applied SCC annotation
oc get pods -n legacy-root-app
oc get pod -l app=root-nginx -o jsonpath='{.items[0].metadata.annotations.openshift\.io/scc}{"\n"}'

# Step 6 – Practice granting and revoking privileged SCC on a dedicated SA
oc create serviceaccount sys-agent-sa -n legacy-root-app
oc adm policy add-scc-to-user privileged -z sys-agent-sa -n legacy-root-app
oc auth can-i use scc/privileged --as=system:serviceaccount:legacy-root-app:sys-agent-sa

# Revoke privileged SCC when no longer needed
oc adm policy remove-scc-from-user privileged -z sys-agent-sa -n legacy-root-app
```

### Key Concepts

| SCC | Capabilities | Typical Use Case |
|---|---|---|
| `restricted-v2` / `restricted` | Drops all capabilities, enforces non-root random UID | Default baseline for modern cloud-native workloads |
| `anyuid` | Allows container to run as any UID (including UID `0` / root) | Standard upstream Docker images (`nginx`, `httpd`, `mysql`) |
| `privileged` | Disables all sandbox isolation, grants full host access | Node-level monitoring/storage agents (use only when explicitly required) |

**EX280 Exam Tips:**

- Never grant an SCC to the `default` ServiceAccount in a project—always create a dedicated ServiceAccount (`oc create sa <name>`), bind the SCC to it (`oc adm policy add-scc-to-user <scc> -z <sa>`), and attach it to the Deployment (`oc set sa deployment/<name> <sa>`).

---

<a id="lab-43-configure-application-access-to-kubernetes-apis"></a>
## Lab 43 – Configure Application Access to Kubernetes APIs

**Objective:** Configure a Pod to query the Kubernetes/OpenShift API securely using a dedicated ServiceAccount, custom RBAC permissions, and its mounted service account token.

**Task details:**
1. Create a new project named `api-client-lab`.
2. Create a ServiceAccount named `pod-inspector-sa`.
3. Create a Role named `pod-inspector-role` permitting `get`, `list`, and `watch` on `pods` and `services` in `api-client-lab`.
4. Bind `pod-inspector-role` to `pod-inspector-sa` via a RoleBinding named `pod-inspector-binding`.
5. Deploy a Pod named `api-querier` using image `registry.access.redhat.com/ubi9/ubi` with `serviceAccountName: pod-inspector-sa`.
6. From inside the `api-querier` Pod, query the Kubernetes API (`https://kubernetes.default.svc/api/v1/namespaces/api-client-lab/pods`) using the mounted token and CA certificate, and verify that listing Pods succeeds while listing Secrets (`403 Forbidden`) is denied.

**Solution**

```bash
# Step 1 – Create project and ServiceAccount
oc new-project api-client-lab
oc create serviceaccount pod-inspector-sa

# Step 2 – Create Role and RoleBinding
oc create role pod-inspector-role \
  --verb=get,list,watch \
  --resource=pods,services

oc create rolebinding pod-inspector-binding \
  --role=pod-inspector-role \
  --serviceaccount=api-client-lab:pod-inspector-sa

# Step 3 – Verify permissions with oc auth can-i
oc auth can-i list pods --as=system:serviceaccount:api-client-lab:pod-inspector-sa
oc auth can-i list secrets --as=system:serviceaccount:api-client-lab:pod-inspector-sa

# Step 4 – Deploy Pod using the ServiceAccount
oc run api-querier \
  --image=registry.access.redhat.com/ubi9/ubi \
  --serviceaccount=pod-inspector-sa \
  --restart=Never \
  --command -- sleep 3600

oc wait --for=condition=Ready pod/api-querier --timeout=60s

# Step 5 – Query the Kubernetes API from inside the Pod
oc exec api-querier -- /bin/sh -c '
  TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
  CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  curl -s --cacert "$CACERT" -H "Authorization: Bearer $TOKEN" \
    https://kubernetes.default.svc/api/v1/namespaces/api-client-lab/pods | head -n 20
'

# Verify unauthorized resource returns 403
oc exec api-querier -- /bin/sh -c '
  TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
  CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  curl -s -o /dev/null -w "%{http_code}\n" --cacert "$CACERT" -H "Authorization: Bearer $TOKEN" \
    https://kubernetes.default.svc/api/v1/namespaces/api-client-lab/secrets
'
```

### Key Concepts

- **In-cluster API endpoint:** `https://kubernetes.default.svc` resolves to the internal cluster API server.
- **Projected ServiceAccount Volume:** Automatically mounted at `/var/run/secrets/kubernetes.io/serviceaccount/` containing `token`, `ca.crt`, and `namespace`.
- **Least-Privilege API Access:** Pods authenticate as `system:serviceaccount:<namespace>:<sa-name>` and have zero API permissions unless explicitly granted via a `RoleBinding` or `ClusterRoleBinding`.

**EX280 Exam Tips:**

- Always test RBAC rules from the administrator CLI using `oc auth can-i <verb> <resource> --as=system:serviceaccount:<namespace>:<sa-name>` to confirm both allowed and denied actions immediately.

---

<a id="lab-44-create-and-manage-kubernetes-cronjobs"></a>
## Lab 44 – Create and Manage Kubernetes CronJobs

**Objective:** Create, configure, manually trigger, suspend, and verify Kubernetes CronJobs in OpenShift.

**Task details:**
1. Create a new project named `cron-batch`.
2. Create a CronJob named `db-backup` with the following specifications:
   - Schedule: every 2 minutes (`*/2 * * * *`)
   - Concurrency policy: `Forbid`
   - Successful jobs history limit: `3`
   - Failed jobs history limit: `1`
   - Container image: `registry.access.redhat.com/ubi9/ubi`
   - Command: `["/bin/sh", "-c", "date; echo Backup completed successfully"]`
   - Restart policy: `OnFailure`
3. Trigger an immediate manual Job named `db-backup-now` from the `db-backup` CronJob and check its logs.
4. Wait for a scheduled run to execute and verify that old Jobs are pruned according to `successfulJobsHistoryLimit`.
5. Suspend the `db-backup` CronJob so no further scheduled runs occur.

**Solution**

```bash
# Step 1 – Create project
oc new-project cron-batch

# Step 2 – Create CronJob manifest
cat <<EOF | oc apply -f -
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "*/2 * * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: registry.access.redhat.com/ubi9/ubi
            command: ["/bin/sh", "-c", "date; echo Backup completed successfully"]
EOF

# Step 3 – Trigger a manual one-off Job from the CronJob
oc create job db-backup-now --from=cronjob/db-backup
oc get jobs,pods
oc logs job/db-backup-now

# Step 4 – Observe scheduled Job execution
oc get cronjob db-backup
oc get jobs -w

# Step 5 – Suspend the CronJob
oc patch cronjob db-backup --type=merge -p '{"spec":{"suspend":true}}'
oc get cronjob db-backup
```

### Key Concepts

| Field | Purpose |
|---|---|
| `schedule` | Standard 5-field cron expression (`minute hour day-of-month month day-of-week`). |
| `concurrencyPolicy` | `Allow` (parallel runs), `Forbid` (skip if previous still running), or `Replace` (cancel old, start new). |
| `successfulJobsHistoryLimit` | Number of completed `Job` objects retained before automatic garbage collection. |
| `restartPolicy` | Must be `OnFailure` or `Never` inside `jobTemplate.spec.template.spec` (`Always` is invalid for Jobs). |

**EX280 Exam Tips:**

- You can quickly scaffold a CronJob manifest on the exam using `oc create cronjob <name> --image=<image> --schedule="*/5 * * * *" --dry-run=client -o yaml -- <command> > cronjob.yaml` and then add `concurrencyPolicy` and history limits.
- Use `oc create job <test-name> --from=cronjob/<cronjob-name>` to verify your CronJob immediately without waiting for the next cron interval.

---

<a id="lab-45-cluster-resource-quotas"></a>
## Lab 45 – Cluster Resource Quotas

**Objective:** Configure a `ClusterResourceQuota` to enforce combined resource limits across multiple projects matching a project label or owner annotation.

**Task details:**
1. Create two new projects: `team-alpha-dev` and `team-alpha-test`, both labelled `team=alpha`.
2. Create a `ClusterResourceQuota` named `alpha-cluster-quota` selecting all projects with label `team=alpha`.
3. Configure the following combined hard limits:
   - Total CPU requests: `1` (`1000m`)
   - Total CPU limits: `2` (`2000m`)
   - Total memory requests: `1Gi`
   - Total memory limits: `2Gi`
   - Maximum number of Pods: `6`
4. Deploy `app-dev` in `team-alpha-dev` (`3` replicas, requesting `200m` CPU and `256Mi` memory per Pod) and verify that `ClusterResourceQuota` tracks usage across both namespaces.
5. Attempt to deploy `app-test` in `team-alpha-test` (`4` replicas with the same resource requests) and verify that exceeding the combined quota across the projects is blocked.
6. Clean up the `ClusterResourceQuota` and both projects.

**Solution**

```bash
# Step 1 – Create and label both projects
oc new-project team-alpha-dev
oc new-project team-alpha-test

oc label namespace team-alpha-dev team=alpha
oc label namespace team-alpha-test team=alpha

# Step 2 – Create the ClusterResourceQuota
oc create clusterquota alpha-cluster-quota \
  --project-label-selector=team=alpha \
  --hard=requests.cpu=1,limits.cpu=2,requests.memory=1Gi,limits.memory=2Gi,pods=6

# Alternative: select projects by owner annotation instead of label
# oc create clusterquota alice-cluster-quota \
#   --project-annotation-selector=openshift.io/requester=alice \
#   --hard=pods=10,requests.memory=2Gi

# Step 3 – Deploy workload in team-alpha-dev and inspect aggregated quota usage
oc create deployment app-dev --image=nginxinc/nginx-unprivileged:stable --replicas=3 -n team-alpha-dev
oc set resources deployment/app-dev \
  --requests=cpu=200m,memory=256Mi \
  --limits=cpu=400m,memory=512Mi \
  -n team-alpha-dev

oc describe clusterresourcequota alpha-cluster-quota

# Step 4 – Attempt to exceed combined quota in team-alpha-test
oc create deployment app-test --image=nginxinc/nginx-unprivileged:stable --replicas=4 -n team-alpha-test
oc set resources deployment/app-test \
  --requests=cpu=200m,memory=256Mi \
  --limits=cpu=400m,memory=512Mi \
  -n team-alpha-test

oc get events -n team-alpha-test --sort-by=.lastTimestamp | grep -i quota

# Step 5 – Cleanup
oc delete clusterresourcequota alpha-cluster-quota
oc delete project team-alpha-dev team-alpha-test
```

### Key Concepts

| Concept / Flag | Purpose |
|---|---|
| `ResourceQuota` | Enforces resource limits within a **single** project/namespace. |
| `ClusterResourceQuota` | Enforces aggregated resource limits across **multiple** projects matching a selector. |
| `--project-label-selector` | Matches projects by namespace label (e.g. `team=alpha`). |
| `--project-annotation-selector` | Matches projects by namespace annotation (e.g. `openshift.io/requester=alice`). |

**EX280 Exam Tips:**

- Check carefully whether the exam task asks for a **project quota** (`oc create quota ... -n <project>`) or a **cluster resource quota** (`oc create clusterquota ...` without `-n`).
- When selecting by user, OpenShift records the project creator in the `openshift.io/requester=<username>` annotation.
