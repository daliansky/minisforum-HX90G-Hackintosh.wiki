# Docker for Ryzentosh

打开终端，输入命令：

```bzsh
$ brew install virtualbox
$ brew install minikube docker
```

重启系统

继续输入命令：

```bash
$ minikube start --image-mirror-country='cn' --driver=virtualbox --keep-context --kubernetes-version=v1.23.1	# 请耐心等待命令执行完毕，有可能需要配Proxy

😄  minikube v1.26.1 on Darwin 12.5.1
✨  Using the virtualbox driver based on user configuration
✅  Using image repository registry.cn-hangzhou.aliyuncs.com/google_containers
👍  Starting control plane node minikube in cluster minikube
🔥  Creating virtualbox VM (CPUs=2, Memory=6000MB, Disk=20000MB) ...
    > kubeadm.sha256:  64 B / 64 B [-------------------------] 100.00% ? p/s 0s
    > kubectl.sha256:  64 B / 64 B [-------------------------] 100.00% ? p/s 0s
    > kubelet.sha256:  64 B / 64 B [-------------------------] 100.00% ? p/s 0s
    > kubectl:  44.43 MiB / 44.43 MiB [-------------] 100.00% 4.88 MiB p/s 9.3s
    > kubeadm:  43.12 MiB / 43.12 MiB [--------------] 100.00% 3.70 MiB p/s 12s
    > kubelet:  118.75 MiB / 118.75 MiB [------------] 100.00% 3.94 MiB p/s 30s

    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
🔎  Verifying Kubernetes components...
    ▪ Using image registry.cn-hangzhou.aliyuncs.com/google_containers/storage-provisioner:v5
🌟  Enabled addons: storage-provisioner, default-storageclass
💗  To connect to this cluster, use:  --context=minikube

$ brew install docker-compose
$ hash && rehash
$ docker-compose version
Docker Compose version 2.10.0
```

参考：https://gist.github.com/slykar/e92732be9bf81a71e08068245656d70e?permalink_comment_id=4105556#gistcomment-4105556

