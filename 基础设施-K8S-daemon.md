# 背景
了解k8s的概念的同时，必须动手了解其运行，参考 https://github.com/rootsongjc/kubernetes-vagrant-centos-cluster 的做法，先在本地跑一个daemon。

# 1.环境准备
Mac Pro机器

Virtual Box 5.1.16 + Kubernetes 1.11 + Vagrant 2.1.5

按照参考文章依次执行，发现最终结果并不符合预期。分两条路来解决，1是创建真正的独立虚拟机，从零开始搭建k8s；2是分析Vagrantfile，找到问题所在，修复之。

出于对新环境加深了解的目的，先走第一条路，准备出3个node.
1. 下载7.5版本的centos iso文件，用于搭建3个虚拟机
2. 参考kubernetes标准部署文档，将3个虚拟机搭建成一个k8s集群




