* [yaml generator](https://k8syaml.com/)

* [Kubernetes imperative vs declarative](https://medium.com/payscale-tech/imperative-vs-declarative-a-kubernetes-tutorial-4be66c5d8914)

* [k3s - minimal kubernetes distribution](https://github.com/rancher/k3s/blob/master/README.md)

  * [k3sup - a tool to set it up](https://github.com/alexellis/k3sup)

* [Kubernetes 101](https://www.stavros.io/posts/kubernetes-101/)

### Kubernetes networking

* [CNI plugin interface](https://cotigao.medium.com/container-networking-interface-aka-cni-bdfe23f865cf)

* [How Calico works](https://www.tigera.io/blog/kubernetes-networking-with-calico/)

* [Domesticating kubernetes](https://blog.quickbird.uk/domesticating-kubernetes-d49c178ebc41)

* [The kubernetes networking model](https://sookocheff.com/post/kubernetes/understanding-kubernetes-networking-model/)

* [Networking](https://kubernetes.io/blog/2019/03/29/kube-proxy-subtleties-debugging-an-intermittent-connection-reset/) and [alibaba tips](https://www.alibabacloud.com/blog/how-to-inspect-kubernetes-networking_594236) and example of load balanced service and iptables rules [here](https://prefetch.net/blog/2018/02/09/understanding-the-network-plumbing-that-makes-kubernetes-pods-and-services-work/).

  * [More kubernetes networking](https://leebriggs.co.uk/blog/2017/02/15/kubernetes-networking-part1.html)

  * [Kubernetes networking based on BPF](https://linuxplumbersconf.org/event/4/contributions/458/attachments/277/464/Making_the_Kubernetes_Service_Abstraction_Scale_using_BPF.pdf)

  * [Example of networking](https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2018/pdf/BRKDCN-2390.pdf)

  * [IPtables for Kubernetes](https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2019/pdf/LTRCLD-2629.pdf)

  * [Kubernetes services by example - redhat](https://blog.openshift.com/kubernetes-services-by-example/)
 
  * [Kubernetes networking deep dive](https://www.dasblinkenlichten.com/kubernetes-networking-101-services/)

  * [Understanding kube-proxy](https://supergiant.io/blog/understanding-kubernetes-kube-proxy/)

* [Cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
* [Kubernetes cluster using Ansible](https://kubernetes.io/blog/2019/03/15/kubernetes-setup-using-ansible-and-vagrant/)

* [Kubernetes the hard way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

* [Kubernetes by example](http://kubernetesbyexample.com/)

* [Instant kubernetes cluster](https://blog.alexellis.io/your-instant-kubernetes-cluster/)

* [Security best practices](https://www.cncf.io/blog/2019/01/14/9-kubernetes-security-best-practices-everyone-must-follow/) and [HN discussion and further links](https://news.ycombinator.com/item?id=18906788)


* [90 days of EKS](https://kubedex.com/90-days-of-aws-eks-in-production/) and [here](https://kubedex.com/90-days-of-aws-eks-in-production/)

* [Video - hardening Kubernetes](https://www.youtube.com/watch?v=MTHj0_NdeeM)

### Useful commands

* Port forwarding: 

    kubectl port-forward mongos 27017:27017 --address 0.0.0.0
    kubectl port-forward kafka-0 9092:9092 --address 0.0.0.0


### Concepts

* [Nodeport vs ClusterIP, proxy and load balancer](https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0)


### Best practices

* [Mapping external services](https://cloud.google.com/blog/products/gcp/kubernetes-best-practices-mapping-external-services)

### Tools

* [kubebox](https://github.com/astefanutti/kubebox)

* [kubespy](https://github.com/pulumi/kubespy)


