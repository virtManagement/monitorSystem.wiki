###libvirt功能
@(知识采撷)[学术,马克飞象]

[TOC]

#### 一. Libvirt 基本介绍
　　Libvirt是管理虚拟机和其他虚拟化功能，比如存储管理，网络管理的软件集合。它包括一个API库，一个守护程序（libvirtd）和一个命令行工具（virsh）；libvirt本身构建于一种抽象的概念之上。它为受支持的虚拟机监控程序实现的常用功能提供通用的API。

#### 二. Libvirt 主要支持的功能
**虚拟机管理：**包括不同的领域生命周期操作，比如：启动、停止、暂停、保存、恢复和迁移。支持多种设备类型的热插拔操作，包括：磁盘、网卡、内存和CPU。
**远程机器支持：**只要机器上运行了libvirt daemon，包括远程机器，所有的libvirt功能就都可以访问和使用。支持多种网络远程传输，使用最简单的SSH，不需要额外配置工作。
**存储管理：**任何运行了libvirt daemon的主机都可以用来管理不同类型的存储：创建不同格式的文件镜像（qcow2、vmdk、raw等）、挂接NFS共享、列出现有的LVM卷组、创建新的LVM卷组和逻辑卷、对未处理过的磁盘设备分区、挂接iSCSI共享，等等等等。因为libvirt可以远程工作，所有这些都可以通过远程主机使用。
**网络接口管理：**任何运行了libvirt daemon的主机都可以用来管理物理和逻辑的网络接口。
**虚拟NAT和基于路由的网络：**任何运行了libvirt daemon的主机都可以用来管理和创建虚拟网络。

#### 三. Libvirt 语言绑定
　　libvirt库用C（支持 C++）实现，且包含对Python的直接支持。不过它还支持大量语言绑定。目前已经对Ruby、Java语言，Perl和 OCaml实施了绑定。libvirt支持最流行的系统编程语言（C和C++）、多种脚本语言。

#### 四. LibVirt 支持的虚拟机
目前支持的虚拟化技术包括:
![虚拟化技术](http://cefmw.img46.wal8.com/img46/530994_20151025141448/144654988317.png)

####  五. Libvirt API介绍
高级libvirt API可划分为5个API部分：虚拟机监控程序连接API、域API、网络API、存储卷API、存储池API。
1. 连接API:
	* 连接函数
	   libvirt库提供三种不同的连接函数,调用连接函数是为了获得连接句柄,这个句柄在接下来的一些列操作中将被用到。  
> `virConnectPtr` virConnectOpen(<font>const char *name</font>)
> `virConnectPtr` virConnectOpenReadOnly(<font>const char *name</font>)
> `virConnectPtr` virConnectOpenAuth(<font>const char *name, virConnectAuthPtr auth, int flags</font>)

	* 关闭连接
	`virConnectClose`    当不再需要连接的时候，必须调用virConnectClose来断开连接
2. 域API:
域API用于虚拟机管理，包括创建，启动，停用，迁移，动态修改配置等。域可以指任何正在运行的虚拟机或者是可以用来启动虚拟机的配置。
	* 有三个获取现有域的API，即
> virDomainLookupByID(conn, domainID)
> virDomainLookupByName(conn, domainName) 
> virDomainLookupByUUID(conn, domainUUID)

	* 域对象使用完毕后要释放，通过API
	>virDomainFree(dom)

<font style="color:red;">注：更多libvirt信息的获取可以访问[libvirt官网](libvirt.org/index.html)</font>


