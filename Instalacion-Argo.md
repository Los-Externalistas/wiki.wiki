# Instalación
# Cómo desplegar ArgoCD
## Instalación através del fichero yaml;

El proyecto ArgoCD ofrece un fichero YAML que incluye todos los elementos necesarios para realizar el despliegue de la aplicación en Argocd.

El fichero de instalación espera que la aplicación se despliegue en el namespace argocd; si quieres instalar ArgoCD en otro Namespace, debes modificar modificar el valor especificado en los ClusterRoleBinding del fichero:
    
install.yaml


    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
      labels:
        app.kubernetes.io/component: application-controller
        app.kubernetes.io/name: argocd-application-controller
        app.kubernetes.io/part-of: argocd
      name: argocd-application-controller
    roleRef:
      apiGroup: rbac.authorization.k8s.io
      kind: ClusterRole
      name: argocd-application-controller
     subjects:
     - kind: ServiceAccount
       name: argocd-application-controller
       namespace: argocd  # <--- argocd NAMESPACE
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
       labels:
        app.kubernetes.io/component: server
        app.kubernetes.io/name: argocd-server
        app.kubernetes.io/part-of: argocd
      name: argocd-server
    roleRef:
       apiGroup: rbac.authorization.k8s.io
       kind: ClusterRole
      name: argocd-server
    subjects:
    - kind: ServiceAccount
      name: argocd-server
      namespace: argocd # <--- argocd NAMESPACE

## Acceso a la consola de ArgoCD

Para acceder a la consola de ArgoCD, usa el usuario admin; como contraseña, inicialmente se establece usando el nombre del pod generado por el Deployment argocd-server.

    NAME                             READY   STATUS    RESTARTS         AGE
    argocd-server-7765664bc6-wfm9l   1/1     Running   16 (4h52m ago)   5h38m

Para comprobar que todo está funcionando correctamente puedes acceder a la interfaz a través de port forwarding:

    Get the password (user: admin)
    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
    Access ArgoCD UI
    kubectl port-forward svc/argocd-server -n argocd 8080:443

