Step-by-Step Execution
# increase SWAP and /
```
HOME_PART=$(mount | awk '/home/ {print $1}')
ROOT_PART=$(mount | awk '/root/ {print $1}')
SWAP_PART=$(awk '/swap/ {print $1}' /etc/fstab)
umount /home
mount ${HOME_PART} /mnt
mv /mnt/* /home/
umount /mnt
lvremove -y ${HOME_PART}
lvextend -L 32G ${SWAP_PART}
lvextend -l +100%FREE ${ROOT_PART}
xfs_growfs /
sed -i '/home/d' /etc/fstab
swapoff ${SWAP_PART}
mkswap ${SWAP_PART}
swapon -va
```
# install ansible 
```
dnf install ansible-core -y
```

# download the file
```
curl -L https://raw.githubusercontent.com/fardiant/ocp-4.21/refs/heads/main/create-cluster -o /root/create-cluster
curl -L https://github.com/fardiant/ocp-4.21/raw/refs/heads/main/run-command.yml -o /root/run-command.yml
curl -L https://raw.githubusercontent.com/fardiant/ocp-4.21/refs/heads/main/hub-4.21.8.yaml -o /root/hub-4.21.8.yaml.yml
curl -L https://raw.githubusercontent.com/fardiant/ocp-4.21/refs/heads/main/connected-ocp422.yaml -o /root/connected-ocp422.yaml
curl -L https://raw.githubusercontent.com/fardiant/ocp-4.21/refs/heads/main/connected-ocp5.yaml -o /root/connected-ocp5.yaml
curl -L https://raw.githubusercontent.com/fardiant/ocp-4.21/refs/heads/main/sno.yaml -o /root/sno.yaml
```
# run the ansible
```
ansible-playbook -i localhost, -c local run-command.yml
```

# create the cluster ~2h
```
kcli create cluster openshift --pf hub.yml
```

# clone the ztp-repository and ztp-pipeline from Internet to local repo
```
curl -u 'student:student' -H 'Content-Type: application/json' -X POST --data '{"service":"2","clone_addr":"https://github.com/fardiant/ocp-4.21.git","uid":1,"repo_name":"5g-deployment-lab"}' http://infra.5g-deployment.lab:3000/api/v1/repos/migrate
```
<img width="1777" height="797" alt="image" src="https://github.com/user-attachments/assets/2e58468d-4105-46af-aa1b-b66fcc69854e" />


# Configure OpenShift Hub Cluster 
```
export KUBECONFIG=~/.kcli/clusters/hub/auth/kubeconfig
oc -n openshift-storage wait lvmcluster lvmcluster --for=jsonpath='{.status.state}'=Ready --timeout=900s
oc patch storageclass lvms-vg1 -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
curl https://raw.githubusercontent.com/RHsyseng/5g-ran-deployments-on-ocp-lab/lab-4.21/lab-materials/lab-env-data/hub-cluster/argocd-patch.json -o /tmp/argopatch.json
oc patch argocd openshift-gitops -n openshift-gitops --type=merge --patch-file /tmp/argopatch.json
oc wait --for=condition=Ready pod -lapp.kubernetes.io/name=openshift-gitops-repo-server -n openshift-gitops
oc -n openshift-gitops adm policy add-cluster-role-to-user cluster-admin -z openshift-gitops-argocd-application-controller
```

# WA for connected environment by creating new CS
```
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: cs-redhat-operator-index-v4-21-177789
  namespace: openshift-marketplace
spec:
  displayName: Red Hat Operator Index (v4.21)
  image: registry.redhat.io/redhat/redhat-operator-index:v4.21
  publisher: Red Hat
  sourceType: grpc
  grpcPodConfig:
    securityContextConfig: restricted
    extractContent:
      cacheDir: /tmp/cache
      catalogDir: /configs
    memoryTarget: 30Mi
  updateStrategy:
    registryPoll:
      interval: 240m
```
# Deploy OpenShift HUB Cluster Operators anc check on ArgoCD
```
oc apply -f https://raw.githubusercontent.com/RHsyseng/5g-ran-deployments-on-ocp-lab/lab-4.21/lab-materials/lab-env-data/hub-cluster/hub-operators-argoapps.yaml
```
<img width="1491" height="701" alt="image" src="https://github.com/user-attachments/assets/6adb65b1-8958-4efc-8a1d-64b1ba3d7f8b" />

 # clone the repo
```
git clone http://infra.5g-deployment.lab:3000/student/5g-deployment-lab.git
git clone http://infra.5g-deployment.lab:3000/student/5g-ran-deployments-on-ocp-lab.git
git clone http://infra.5g-deployment.lab:3000/student/exoplanet.git
```

# edit sshPublicKey in "5g-deployment-lab/ztp-repository/site-configs/hub-1/ocp-sno-abi.yaml" and commit the changes
```
git add --all
git commit -m 'change sshPublicKey in 5g-deployment-lab/ztp-repository/site-configs/hub-1/ocp-sno-abi.yaml'
git push
```

# Apply the ZTP GitOps Pipeline configuration ~60min to finish
```
oc apply -k ~/5g-deployment-lab/ztp-pipeline/argocd/deployment/
```
<img width="1900" height="722" alt="image" src="https://github.com/user-attachments/assets/ee57592c-b8f8-4700-b2dd-1b96bf83a0af" />

# check the managedcluster sno-abi and sno-seed
```
oc get agentclusterinstall,agent -A
oc get managedcluster -A

oc -n sno-abi extract secret/sno-abi-admin-kubeconfig --to=- > ~/sno-abi-admin-kubeconfig
oc --kubeconfig ~/sno-abi-admin-kubeconfig get nodes,clusterversion

# enable console on SNO
oc --kubeconfig ~/sno-abi-admin-kubeconfig patch clusterversion version --type merge -p '{"spec":{"capabilities":{"additionalEnabledCapabilities":["Console"]}}}'
oc --kubeconfig ~/sno-abi-admin-kubeconfig  patch console.operator.openshift.io cluster --type merge -p '{"spec":{"managementState":"Managed"}}'

# sno-seed
oc -n sno-seed extract secret/sno-seed-admin-kubeconfig --to=- > ~/sno-seed-admin-kubeconfig
oc --kubeconfig ~/sno-seed-admin-kubeconfig get nodes,clusterversion

oc --kubeconfig ~/sno-seed-admin-kubeconfig patch clusterversion version --type merge -p '{"spec":{"capabilities":{"additionalEnabledCapabilities":["Console"]}}}'

oc --kubeconfig ~/sno-seed-admin-kubeconfig patch console.operator.openshift.io cluster --type merge -p '{"spec":{"managementState":"Managed"}}'
```
<img width="1876" height="913" alt="image" src="https://github.com/user-attachments/assets/40369ee2-79ed-4282-80a2-aeb9bd16c17f" />

# check the MINIO GUI
<img width="1911" height="677" alt="image" src="https://github.com/user-attachments/assets/162054a8-8089-41d4-b1f9-c7f4ae9d449a" />

# check the MINIO bucket
```
s3cmd ls
```
<img width="468" height="106" alt="image" src="https://github.com/user-attachments/assets/089cf6bd-0f21-4286-ae4c-b33324041cc8" />

# check grafana
<img width="1902" height="972" alt="image" src="https://github.com/user-attachments/assets/42441490-48b6-4aa6-9c09-cc3aa1ca7d47" />


# Configure backup
```
oc create secret generic cloud-credentials --from-file cloud=cloud-credentials
oc apply -f dap.yaml
```
<img width="1552" height="665" alt="image" src="https://github.com/user-attachments/assets/73279a74-361b-4176-9ef2-5a078f3f50ba" />

# pull and push image for exoplanet
```
mkdir /root/.docker
cp /root/openshift_pull.json /root/.docker/config.json

cp ./quay-install/quay-rootCA/rootCA.pem /etc/pki/ca-trust/source/anchors/
update-ca-trust

podman pull registry.redhat.io/rhel10/postgresql-18
podman tag registry.redhat.io/rhel10/postgresql-18:latest  infra.5g-deployment.lab:8443/rhel10/postgresql-18:latest
podman push infra.5g-deployment.lab:8443/rhel10/postgresql-18:latest --remove-signatures

podman pull docker.io/calvarado2004/exoplanets
podman tag docker.io/calvarado2004/exoplanets infra.5g-deployment.lab:8443/calvarado2004/exoplanets
podman push infra.5g-deployment.lab:8443/calvarado2004/exoplanets --remove-signatures
```

# troubelshooting sno-abi not join cluster enable addon
```
oc edit KlusterletAddonConfig -n sno-abi sno-abi
```

