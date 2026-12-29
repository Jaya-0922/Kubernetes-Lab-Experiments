# EXPERIMENT 7 – WEBSITE OPERATOR: STATUS AND FINALIZER

## 1. Setup

Open Ubuntu Terminal and execute the following commands:

```bash
cd ~/website-operator
kubectl config use-context kind-klu
make install
```

## 2. Generate Manifests and Start Operator

```bash
make manifests
make run
```

Keep the operator running in Window 1.

## 3. Create Website and Verify Status

Open another terminal (Window 2) and execute:

```bash
kubectl apply -f config/samples/web_v1alpha1_website.yaml

kubectl get websites

kubectl wait website/home --for=condition=Available --timeout=120s

kubectl get websites

kubectl get website home -o jsonpath='{.status.url}'; echo

kubectl get website home -o jsonpath='{.status.conditions[0]}'; echo
```

## 4. Scale Website and Test Status

```bash
kubectl patch website home --type=merge -p '{"spec":{"replicas":4}}'

kubectl get websites

kubectl get website home -o jsonpath='{.metadata.generation} {.status.conditions[0].observedGeneration}'; echo

kubectl get website home -o jsonpath='{.status.conditions[0].message}'; echo

kubectl patch website home --type=merge -p '{"status":{"readyReplicas