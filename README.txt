Program 8 - Kubernetes Pod with YAML and ConfigMap Volume Mount

1. Clone and open folder
   git clone https://github.com/haricharanv/p8.git
   cd p8

2. Start Minikube
   minikube start --driver=docker

3. Apply ConfigMap and Pod YAML files
   kubectl apply -f nodejs-configmap.yaml
   kubectl apply -f nodejs-pod.yaml

4. Wait until Pod is Ready
   kubectl wait --for=condition=Ready pod/nodejs-app-pod --timeout=300s

5. Verify resources
   kubectl get configmaps
   kubectl get pods -o wide
   kubectl describe pod nodejs-app-pod

6. Forward local port to Pod
   kubectl port-forward pod/nodejs-app-pod 3008:3000

7. Test in a second terminal or browser
   curl http://localhost:3008
   or open http://localhost:3008 in browser

8. Cleanup
   kubectl delete -f nodejs-pod.yaml
   kubectl delete -f nodejs-configmap.yaml
