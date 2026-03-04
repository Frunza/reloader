# Reloader

## Goal

Learn how `Reloader` works and test it out.

## Prerequisites

A `k8s` cluster.

## Why

One of the first questions should be something like: What problem does `Reloader` solve? Why would I want to add `Reloader` in my `k8s` cluster?

To understand why a tool like `Reloader` exists, let us think about how update works for `k8s` secrets and `ConfigMaps`; when you add secrets or `ConfigMaps` as Volume mounts, if you update a secret or `ConfigMap`, the mounted files in running pods are automatically updated (though it may take up to ~60 seconds due to the kubelet's periodic sync cache); when you add secrets or `ConfigMaps` as environment variables, these are not updated right away. If you update a secret or `ConfigMap`, any running pods will continue using the old value until the pod is restarted. So depending on usage, you might end up with secrets or `ConfigMaps` values that are not up to date. `Reloader` can help us with this, and this is the problem it solve. Depending on your use-cases, `Reloader` might make your life easier.

## Setting up Reloader

Let's first create a namespace:
```yaml
# reloader/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: reloader
```
, and apply it:
```sh
kubectl apply -f reloader/namespace.yaml
```

`Reloader` can be found in a `Helm` repository. Let’s add it:
```sh
helm repo add stakater https://stakater.github.io/stakater-charts
helm repo update
```

Let's see what versions are available for `Reloader` by running:
```sh
helm search repo stakater/reloader --versions
```
, which will give us something like:
```sh
NAME             	CHART VERSION	APP VERSION	DESCRIPTION
stakater/reloader	2.2.8        	v1.4.13    	Reloader chart that runs on kubernetes
stakater/reloader	2.2.7        	v1.4.12    	Reloader chart that runs on kubernetes
stakater/reloader	2.2.6        	v1.4.11    	Reloader chart that runs on kubernetes
```

Now we can install the `Reloader` helm chart with the version we desire:
```sh
helm install reloader stakater/reloader --namespace reloader --version 2.2.8
```

## What we have

Let's create a secret to use for demonstration purposes:
```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
stringData:
  api_key: my super secret APIKey !!!
  username: my super secret username !!!
  password: my super secret password !!!
data:
  ssh_key: QUNDREVGR0hJSktMTU5PUFFSU1RVVldYWVo=
```
, and apply it:
```sh
kubectl apply -f secret.yaml
```
If we now retrieve the secret with:
```sh
kubectl get secret my-secret -o yaml
```
, we get something like:
```sh
apiVersion: v1
data:
  api_key: bXkgc3VwZXIgc2VjcmV0IEFQSUtleSAhISE=
  password: bXkgc3VwZXIgc2VjcmV0IHBhc3N3b3JkICEhIQ==
  ssh_key: QUNDREVGR0hJSktMTU5PUFFSU1RVVldYWVo=
  username: bXkgc3VwZXIgc2VjcmV0IHVzZXJuYW1lICEhIQ==
```
, so do note that our *stringData* was Base64 encoded by `k8s`.

Now let's also create a `ConfigMap` for demonstration purposes:
```yaml
# config-map.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: test-config
data:
  version: "3.1.4"
  main_app_name: "myapp"
  startup.script: |
    #!/bin/sh

    echo abc
    echo 111
```
, and apply it:
```sh
kubectl apply -f config-map.yaml
```

Let's create a deployment to use the secret and `ConfigMap`:
```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-deployment-app
  template:
    metadata:
      labels:
        app: my-deployment-app
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            while true; do              
              echo "===== CONFIGMAP VALUES ====="
              echo "VERSION=$VERSION"
              echo "MAIN_APP_NAME=$MAIN_APP_NAME"
              echo ""
              echo "===== SCRIPT FROM CONFIGMAP ====="
              echo "Execute script:"
              sh /etc/config/startup.script
              echo ""
              echo "===== SECRET VALUES ====="
              echo "API_KEY=$API_KEY"
              echo "USERNAME=$USERNAME"
              echo "PASSWORD=$PASSWORD"
              echo "SSH_KEY=$SSH_KEY"
              echo ""
              echo "===== SECRET MOUNTED AS FILE ====="
              echo "Contents of /etc/secret/api_key:"
              cat /etc/secret/api_key
              echo ""
              echo "Contents of /etc/secret/username:"
              cat /etc/secret/username
              echo ""
              echo "Contents of /etc/secret/password:"
              cat /etc/secret/password
              echo ""
              echo "Contents of /etc/secret/ssh_key:"
              cat /etc/secret/ssh_key
              echo ""
              sleep 5
            done
        securityContext:
          readOnlyRootFilesystem: true
        env:
        # ConfigMap values as environment variables
        - name: VERSION
          valueFrom:
            configMapKeyRef:
              name: test-config
              key: version
        - name: MAIN_APP_NAME
          valueFrom:
            configMapKeyRef:
              name: test-config
              key: main_app_name
        
        # Secret values as environment variables
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: api_key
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
        - name: SSH_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: ssh_key
        
        volumeMounts:
        # ConfigMap mounted as volume
        - name: test-config-volume
          mountPath: /etc/config
          readOnly: true
        
        # Secret mounted as volume
        - name: secret-volume
          mountPath: /etc/secret
          readOnly: true
      
      volumes:
      # ConfigMap volume
      - name: test-config-volume
        configMap:
          name: test-config
      
      # Secret volume - this will create one file per key in the secret
      - name: secret-volume
        secret:
          secretName: my-secret
```
In the container we print the values of the simple keys from the `ConfigMap` and execute the key that contains a script, which is mounted as a volume. For the secret, we print all the keys as environment variables, but also as files created from a volume mount. We do the printing in a loop to catch any updates of secrets and `ConfigMaps`.

Now we now apply it:
```sh
kubectl apply -f deployment.yaml
```
, and query the logs:
```sh
kubectl logs deployment/my-deployment
```
, we get:
```sh
===== CONFIGMAP VALUES =====
VERSION=3.1.4
MAIN_APP_NAME=myapp

===== SCRIPT FROM CONFIGMAP =====
Execute script:
abc
111

===== SECRET VALUES =====
API_KEY=my super secret APIKey !!!
USERNAME=my super secret username !!!
PASSWORD=my super secret password !!!
SSH_KEY=ACCDEFGHIJKLMNOPQRSTUVWXYZ

===== SECRET MOUNTED AS FILE =====
Contents of /etc/secret/api_key:
my super secret APIKey !!!
Contents of /etc/secret/username:
my super secret username !!!
Contents of /etc/secret/password:
my super secret password !!!
Contents of /etc/secret/ssh_key:
ACCDEFGHIJKLMNOPQRSTUVWXYZ
```
This looks good. Let's update our `ConfigMap` to:
```yaml
# config-map.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: test-config
data:
  version: "3.1.5"
  main_app_name: "myapp2"
  startup.script: |
    #!/bin/sh

    echo abc
    echo 222
```
, and out secret to:
```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
stringData:
  api_key: my super secret APIKey 2 !!!
  username: my super secret username 2 !!!
  password: my super secret password 2 !!!
data:
  ssh_key: AAAAREVGR0hJSktMTU5PUFFSU1RVVldYWVo=
```
We now can apply them:
```sh
kubectl apply -f secret.yaml
kubectl apply -f config-map.yaml
```
If we now run:
```sh
kubectl logs deployment/my-deployment
```
, we get something like:
```sh
...
===== CONFIGMAP VALUES =====
VERSION=3.1.4
MAIN_APP_NAME=myapp

===== SCRIPT FROM CONFIGMAP =====
Execute script:
abc
222

===== SECRET VALUES =====
API_KEY=my super secret APIKey !!!
USERNAME=my super secret username !!!
PASSWORD=my super secret password !!!
SSH_KEY=ACCDEFGHIJKLMNOPQRSTUVWXYZ

===== SECRET MOUNTED AS FILE =====
Contents of /etc/secret/api_key:
my super secret APIKey 2 !!!
Contents of /etc/secret/username:
my super secret username 2 !!!
Contents of /etc/secret/password:
my super secret password 2 !!!
Contents of /etc/secret/ssh_key:
DEFGHIJKLMNOPQRSTUVWXYZ
```
For the values of the `ConfigMap`, we notice that the environment variables are still the old ones, while the script, which was loaded as a volume has new content. It is even more evident for the secret, wehere all keys loaded via environment variables have old values, while all keys loaded via volume mount files have new values.

We now know what the problem is, and how does it look like in practice.

## Reloader in action

Since we have `Reloader` added to the cluster, let's use it for our deployment:
```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
  annotations:
    reloader.stakater.com/auto: "true"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-deployment-app
  template:
    metadata:
      labels:
        app: my-deployment-app
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            while true; do              
              echo "===== CONFIGMAP VALUES ====="
              echo "VERSION=$VERSION"
              echo "MAIN_APP_NAME=$MAIN_APP_NAME"
              echo ""
              echo "===== SCRIPT FROM CONFIGMAP ====="
              echo "Execute script:"
              sh /etc/config/startup.script
              echo ""
              echo "===== SECRET VALUES ====="
              echo "API_KEY=$API_KEY"
              echo "USERNAME=$USERNAME"
              echo "PASSWORD=$PASSWORD"
              echo "SSH_KEY=$SSH_KEY"
              echo ""
              echo "===== SECRET MOUNTED AS FILE ====="
              echo "Contents of /etc/secret/api_key:"
              cat /etc/secret/api_key
              echo ""
              echo "Contents of /etc/secret/username:"
              cat /etc/secret/username
              echo ""
              echo "Contents of /etc/secret/password:"
              cat /etc/secret/password
              echo ""
              echo "Contents of /etc/secret/ssh_key:"
              cat /etc/secret/ssh_key
              echo ""
              sleep 5
            done
        securityContext:
          readOnlyRootFilesystem: true
        env:
        # ConfigMap values as environment variables
        - name: VERSION
          valueFrom:
            configMapKeyRef:
              name: test-config
              key: version
        - name: MAIN_APP_NAME
          valueFrom:
            configMapKeyRef:
              name: test-config
              key: main_app_name
        
        # Secret values as environment variables
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: api_key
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
        - name: SSH_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: ssh_key
        
        volumeMounts:
        # ConfigMap mounted as volume
        - name: test-config-volume
          mountPath: /etc/config
          readOnly: true
        
        # Secret mounted as volume
        - name: secret-volume
          mountPath: /etc/secret
          readOnly: true
      
      volumes:
      # ConfigMap volume
      - name: test-config-volume
        configMap:
          name: test-config
      
      # Secret volume - this will create one file per key in the secret
      - name: secret-volume
        secret:
          secretName: my-secret
```
, so we just added the *reloader.stakater.com/auto: "true"* annotation.
Let's apply the deployment:
```sh
kubectl apply -f deployment.yaml
```
Since we now have a new deployment let's update our secret to:
```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
stringData:
  api_key: my super secret APIKey 3 !!!
  username: my super secret username 3 !!!
  password: my super secret password 3 !!!
data:
  ssh_key: BBBBREVGR0hJSktMTU5PUFFSU1RVVldYWVo=
```
, and our `ConfigMap` to:
```yaml
# config-map.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: test-config
data:
  version: "3.1.6"
  main_app_name: "myapp3"
  startup.script: |
    #!/bin/sh

    echo abc
    echo 333
```
Now we can apply them:
```sh
kubectl apply -f secret.yaml
kubectl apply -f config-map.yaml
```
After we apply the new `ConfigMap` and secret, we notice that the pod of our deployment is terminated, and a new one is created. This is exactly what `Reloader` does for us, it reloads workloads when secrets or `ConfigMaps` change. At this point we are sure that the new deployment will print the new values. For safety, let's call:
```sh
kubectl logs deployment/my-deployment
```
, which returns:
```sh
===== CONFIGMAP VALUES =====
VERSION=3.1.6
MAIN_APP_NAME=myapp3

===== SCRIPT FROM CONFIGMAP =====
Execute script:
abc
333

===== SECRET VALUES =====
API_KEY=my super secret APIKey 3 !!!
USERNAME=my super secret username 3 !!!
PASSWORD=my super secret password 3 !!!
SSH_KEY=ADEFGHIJKLMNOPQRSTUVWXYZ

===== SECRET MOUNTED AS FILE =====
Contents of /etc/secret/api_key:
my super secret APIKey 3 !!!
Contents of /etc/secret/username:
my super secret username 3 !!!
Contents of /etc/secret/password:
my super secret password 3 !!!
Contents of /etc/secret/ssh_key:
ADEFGHIJKLMNOPQRSTUVWXYZ
```
, so everything is up to date.

## Cleanup

If you followed along, run the command to clean everything up:
```sh
kubectl delete -f deployment.yaml
kubectl delete -f secret.yaml
kubectl delete -f config-map.yaml
helm uninstall reloader -n reloader
kubectl delete ns reloader
```
