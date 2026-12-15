# 快速入门

本文档介绍K-NET单进程加速在Redis上的应用，涵盖环境准备、软件安装与性能验证。在确保服务端与客户端完成Yum源配置及网卡驱动安装等前置准备后，用户将直观感受K-NET加速与内核态性能对比的加速效果。

## K-NET介绍

K-NET（Kunpeng Network Acceleration Kit，鲲鹏网络加速套件）是一款网络加速套件，提供统一的软件框架，发挥软硬协同优势，释放网卡硬件性能。

## 快速安装K-NET

本文提供在物理机上快速安装K-NET的操作，如果您需要详细或在虚拟机上安装的操作步骤请参见[环境准备](./installation/environment_setup.md)和[安装](./installation/installation.md)。单进程加速至少需要一个服务端和一个客户端，请注意操作平台。

### 环境要求

- 已完成服务端和客户端的Yum源配置。未配置请参见[配置物理机Yum源](./installation/environment_setup.md#可选配置物理机yum源)。
- 软硬件要求满足[版本配套关系](./release_note.md#版本配套关系)，本文以openEuler 22.03 LTS SP4为例，客户端与服务端需保持一致。
- 已在服务端和客户端安装SP670驱动和固件。安装方式请参见[《SP220&SP600 标准网卡 用户指南》](https://support.huawei.com/enterprise/zh/doc/EDOC1100309168/a7897085?idPath=23710424|251364417|9856629|253287505)中“软件安装”章节。网卡模板为“0”或者“3”。可执行以下命令检查：

    ```bash
    hinicadm3 cfg_template -i hinic0
    ```

    有以下回显示例：

    ![cfg_template命令回显截图：展示Current Info字段中Cfg template index的取值为0或3，用于确认网卡模板是否为NIC_2X100G或ROCE_2X100G](./figures/zh-cn_image_0000002487030394.png)

    “Current Info”字段中的“Cfg template index”显示为“0”或者“3”表示模板正确。若模板不对需要自行切换，这里以切换到“0”为例：

    ```bash
    hinicadm3 cfg_template -i hinic0 -s 0
    ```

    切换后执行**reboot**重启，重启操作请确认不影响服务器其他业务后谨慎执行。
- 服务端glibc版本为2.10以上，2.10以上版本会开启堆栈保护。
    可通过以下命令查看版本，若版本低于2.10请先升级或替换符合要求的版本：

    ```bash
    ldd --version
    ```

- 服务端已开启ASLR（Address Space Layout Randomization，内存地址随机化机制）。可执行以下命令检查：
    
    ```bash
    cat /proc/sys/kernel/randomize_va_space
    ```
    
    若结果不等于2，请执行以下命令开启ASLR：
    
    ```bash
    bash -c 'echo 2 >/proc/sys/kernel/randomize_va_space'
    ```

- 安装基础依赖。

    ```bash
    yum install -y git gcc tar gzip vim jq rpm-build python python3-devel cmake
    ```

### 安装DPDK驱动

请在服务端和客户端均执行以下操作，安装DPDK（Data Plane Development Kit，数据平面开发套件）21.11.7。

1. 安装编译依赖。
        
    ```bash
    yum install -y libatomic meson ninja-build python3-pyelftools libibverbs numactl numactl-devel zlib-devel
    ```

2. 下载DPDK软件包，以安装路径“/home/opt”为例。
    
    ```bash
    mkdir /home/opt
    cd /home/opt
    wget https://fast.dpdk.org/rel/dpdk-21.11.7.tar.xz
    ```

    > [!NOTE]说明
    > 若执行**wget**命令出现错误“ERROR: The certificate of ‘xxxxx’ is not trusted”，请在命令末尾增加“--no-check-certificate”参数。

3. 解压软件包。
    
    ```bash
    tar -xf dpdk-21.11.7.tar.xz
    ```

4. 获取hinic3 PMD（Poll Mode Driver，轮询模式驱动）源码。
    
    ```bash
    git clone https://atomgit.com/openeuler/dpdk.git -b hinic3_master dpdk-hinic3_master
    ```

    有以下回显示例：
    
    ```output
    Cloning into 'dpdk-hinic3_master'...
    remote: Enumerating objects: 3643, done.
    remote: Counting objects: 100% (1483/1483), done.
    remote: Compressing objects: 100% (338/338), done.
    remote: Total 3643 (delta 1381), reused 1145 (delta 1145), pack-reused 2160 (from 1)
    Receiving objects: 100% (3643/3643), 35.14 MiB | 1.36 MiB/s, done.
    Resolving deltas: 100% (2374/2374), done.
    ```

5. 获取配套版本的commitid。

    配套的dpdk-hinic3版本请参见[产品版本信息](./release_note.md#产品版本信息)，单击需要的版本跳转查看对应的commitid。
    commitid位置示意如下：

    ![hinic3版本tag页面](./figures/hinic3p2.png)

6. 切换到配套版本。
    
    > [!NOTE]说明
    > 命令中的\<commitid>请以实际获取值替换。

    ```bash
    cd dpdk-hinic3_master
    git checkout <commitid>
    ```

7. 将hinic3驱动代码安装至DPDK源码中。

    ```bash
    sh install.sh ../dpdk-stable-21.11.7 install
    ```

8. 安装DPDK驱动。
    
    ```bash
    cd ../dpdk-stable-21.11.7
    meson -Ddisable_drivers=net/cnxk -Dibverbs_link=dlopen -Dplatform=generic -Denable_kmods=false -Dprefix=/usr build
    ```

    有以下回显示例：

    ![meson构建结果](./figures/zh-cn_image_0000002503958012.png)
    
    ```bash
    ninja -C build
    ```

    有以下回显示例：
    
    ![ninja构建结果](./figures/zh-cn_image_0000002535517975.png)

    ```bash
    ninja install -C build
    ```

    有以下回显示例：

    ![ninja安装结果](./figures/zh-cn_image_0000002503798182.png)

9. 查看编译的so文件。

    ```bash
    ls -l /usr/lib64/librte_net_hinic3.so*
    ```

    > [!NOTE]说明
    > {,.22,.22.0}根据实际DPDK版本替换，以DPDK 21.11.7版本为例，此处DPDK的so版本为21 + 1，即为22。

    有以下回显示例：

    ```output
    /usr/lib64/librte_net_hinic3.so -> dpdk/pmds-22.0/librte_net_hinic3.so
    /usr/lib64/librte_net_hinic3.so.22 -> dpdk/pmds-22.0/librte_net_hinic3.so.22
    /usr/lib64/librte_net_hinic3.so.22.0 -> dpdk/pmds-22.0/librte_net_hinic3.so.22.0
    ```

### 安装K-NET软件包

请在服务端执行以下操作：

1. 安装系统依赖。
    
    ```bash
    yum install -y libcap-devel libboundscheck
    ```

2. 下载K-NET源码包，以安装路径“/home/knet-repo”为例。

    ```bash
    mkdir -p /home/knet-repo
    cd /home/knet-repo
    git clone https://atomgit.com/openeuler/knet.git
    ```

3. 切换到配套版本[tag](https://gitcode.com/openeuler/knet/tags)。
   此处使用的K-NET版本为[26.2.0]，跳转查看commitid为2d9892b0。
    
    ```bash
    cd knet
    git checkout 2d9892b0
    ```

4. 构建RPM包。
    
    DPDK来源由环境变量`KNET_DPDK_PATH`控制。可先执行`echo $KNET_DPDK_PATH`查看当前是否已设置该变量，再按实际环境二选一：

    - **设置`KNET_DPDK_PATH`**：build.py直接软链复用`KNET_DPDK_PATH`指向的已安装/已编译DPDK，跳过DPDK编译。建议先按[安装DPDK](./installation/installation.md#安装dpdk)章节完成DPDK的编译安装（含dpdk-hinic3驱动），随后通过`KNET_DPDK_PATH`复用该DPDK，避免重复编译。

        > [!NOTE]说明
        > DPDK版本兼容性由用户自行保证，K-NET不做版本校验。请确保`KNET_DPDK_PATH`指向的DPDK已打入dpdk-hinic3驱动patch，否则K-NET运行时将无法加载hinic3网卡驱动。
        >
        > `KNET_DPDK_PATH`指向的DPDK需包含`lib64/pkgconfig/libdpdk.pc`，且构建机已安装`pkg-config`，build.py依赖该文件生成`libdpdk.so`。按[安装DPDK](./installation/installation.md#安装dpdk)章节编译安装的DPDK已满足该条件；若为手工拷贝或裁剪安装，缺少`.pc`文件时build.py会报错退出。
        >
        > 请使用绝对路径。使用相对路径时，以执行`python3 build.py`时所在目录为基准，切换目录后该取值会随之变化。

        ```bash
        echo $KNET_DPDK_PATH              # 查看当前KNET_DPDK_PATH取值，为空表示未设置
        export KNET_DPDK_PATH=/usr        # 指向已安装DPDK的根目录
        python3 build.py rpm
        ```

    - **未设置 `KNET_DPDK_PATH`**：build.py从源码clone + meson/ninja编译DPDK（含dpdk-hinic3驱动patch）。无需任何前置条件，直接执行：

        ```bash
        python3 build.py rpm
        ```

5. 安装RPM（Red Hat Package Manager，一种Linux软件包格式）包。
   
    ```bash
    rpm -ivh build/rpmbuild/RPMS/knet-1.4.0.aarch64.rpm
    ```

    安装成功，有以下回显示例：

    ```output
    Verifying...                          ################################# [100%]
    Preparing...                          ################################# [100%]
    Updating / installing...
        1:knet-1.4.0-1                     ################################# [100%]
    ```

    查看K-NET的so文件：
    
    ```bash
    ls -l /usr/lib64/libknet_frame.so
    ```
    
    有以下回显示例，表示存在该文件：

    ```output
    lrwxrwxrwx 1 root root 18 Nov 26 16:36 /usr/lib64/libknet_frame.so -> libknet_frame.so.1
    ```

## 使用K-NET进行单进程加速

以验证Redis单进程加速任务为例，通过与内核态协议栈测试性能进行对比，展示使用K-NET后用户态协议栈（DPDK接管网卡）的性能提升效果。

### 业务配置

1. 安装Redis。
    请在服务端和客户端均安装Redis，若环境上已有Redis 6.0.20版本，可以跳过此步骤。以安装路径“/home/opt”为例。

    ```bash
    cd /home/opt
    yum install -y libatomic
    git clone https://github.com/redis/redis.git --branch 6.0.20
    cd redis
    make
    make install
    ```

    安装完成后，查看版本信息：

    ```bash
    redis-server -v
    ```
    
    有以下回显示例，需确认版本号为6.0.20：

    ```output
    Redis server v=6.0.20 sha=de0d9632:0 malloc=jemalloc-5.1.0 bits=64 build=be9cd4aae109acff
    ```

2. 查看网卡信息。
    获取服务端网卡相关信息，用于后续配置大页内存、填写配置文件和性能测试。
    1. 确定要用的网卡。
        
        ```bash
        hinicadm3 info
        ```

        有以下回显示例：

        ```output
        Card num:1
        Device Information:
            Card         PCIe Function
        |----hinic0(CAL_2X100G)
        |--------0000:04:00.0(NIC:enp4s0f0)
        |--------0000:04:00.1(NIC:enp4s0f1)
        ```

        通过回显获取BDF（Bus/Device/Function，总线/设备/功能）和网口信息，请根据实际情况选用网口，这里选择BDF号：0000:04:00.0，网口名：enp4s0f0。
    2. 查看网卡IP地址和MAC地址。
        
        ```bash
        ip a
        ```

        预期结果片段如下：

        ```output
        ...
        2: enp4s0f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
            link/ether ac:dc:ca:xx:xx:xx brd ff:ff:ff:ff:ff:ff
            inet 192.168.1.58/24 scope global enp4s0f0
                valid_lft forever preferred_lft forever
        ...
        ```

        > [!NOTE]说明
        > 若无IP地址，请用户手动添加，以给enp4s0f0网口配置IP地址192.168.1.58为例。
        >
        > ```bash
        > ip addr add 192.168.1.58/24 dev enp4s0f0
        > ```

        根据网口enp4s0f0获取的IP地址：192.168.1.58，MAC地址：ac:dc:ca:xx:xx:xx。
    3. 查看网卡所在的NUMA（Non-Uniform Memory Access，非统一内存访问）节点与CPU信息。
        查看NUMA信息，以BDF 0000:04:00.0为例：
        
        ```bash
        lspci -vvs 0000:04:00.0 | grep -i numa
        ```

        有以下回显示例，表示网卡所在NUMA节点为node 0：
        
        ```output
        NUMA node: 0
        ```

        查看NUMA对应CPU信息：
        
        ```bash
        lscpu | grep -i numa
        ```

        有以下回显示例，表示NUMA node0所用CPU为0-23：

        ```output
        NUMA node(s):                       4
        NUMA node0 CPU(s):                  0-23
        NUMA node1 CPU(s):                  24-47
        NUMA node2 CPU(s):                  48-71
        NUMA node3 CPU(s):                  72-95
        ```

3. 配置大页内存。
    请在服务端配置大页内存，具体node编号根据查询到的网卡所在NUMA进行更改，大页数量与单个大页大小根据实际情况配置，系统可用大页大小可使用tab补全或在/sys/devices/system/node/node0/hugepages路径下查看。此处为node 0分配2个大小为1048576KB（1GB）的大页。
    
    ```bash
    echo never > /sys/kernel/mm/transparent_hugepage/enabled # 关闭透明大页
    echo 2 > /sys/devices/system/node/node0/hugepages/hugepages-1048576kB/nr_hugepages # 为指定节点分配2个大小为1048576KB（1GB）的大页
    ```
    
    挂载大页

    ```bash
    mkdir -p /home/hugepages1G
    mount -t hugetlbfs -o pagesize=1G hugetlbfs /home/hugepages1G
    ```

    配置完成后查看大页：

    ```bash
    dpdk-hugepages.py -s
    ```

    有以下回显示例：

    ```output
    Node Pages Size Total
    0    2     1Gb    2Gb
        
    Hugepages mounted on /home/hugepages1G
    ```

### 单进程加速性能测试

通过测试客户端和服务端之间Redis业务set/get的性能数据，来对比使用K-NET进行单进程网络加速的性能提升。

#### 内核态性能测试

1. 测试网络连通性。在客户端ping服务端IP地址，确保网络是连通的，此处192.168.1.58为前述查询所得服务端地址。
    
    ```bash
    ping 192.168.1.58
    ```

    有以下回显示例，表示网络是连通的。

    ```output
    PING 192.168.1.58 (192.168.1.58) 56(84) bytes of data.
    64 bytes from 192.168.1.58: icmp_seq=1 ttl=64 time=0.197 ms
    64 bytes from 192.168.1.58: icmp_seq=2 ttl=64 time=0.041 ms
    ```

2. 服务端启动Redis业务。
    
    ```bash
    taskset -c 0-3 redis-server /home/opt/redis/redis.conf --port 6380 --bind 192.168.1.58
    ```

    > [!NOTE]说明
    >
    >- 0-3：绑定CPU到编号0-3的CPU核上运行，前述查询得到NUMA node0所用CPU核为0-23，需要保证在此范围。
    >- /home/opt/redis/redis.conf：Redis配置文件路径。
    >- 192.168.1.58：bind的IP地址，前面获取的服务端IP地址。

    预期结果输出，表示启动成功：

    ```output
     * Ready to accept connections
    ```

3. 客户端执行redis-benchmark测试性能。

    1. 测试set值。
    
        ```bash
        taskset -c 0-3 /home/opt/redis/src/redis-benchmark -h 192.168.1.58 -p 6380 -c 1000 -n 10000000 -r 100000 -t set --threads 15
        ```

        > [!NOTE]说明
        >
        >- 0-3：绑定CPU到编号0-3的CPU核上运行，前述查询得到NUMA node0所用CPU核为0-23，需要保证在此范围。
        >- /home/opt/redis/src/redis-benchmark：Redis测试工具路径。
        >- -h 192.168.1.58：bind的IP地址，前面获取的Redis服务端IP地址。
        >- -p 6380：Redis服务端的端口号。
        >- -c 1000：并发连接数，同时向Redis服务端发送请求的客户端数量。
        >- -n 10000000：总请求数，客户端向Redis服务端发送的总请求数。
        >- -r 100000：配置测试数据随机生成key的范围，此时范围为0 - 99999。
        > -t set：测试类型，set对应测试类型为set操作。
        >- --threads 15：线程数，每个客户端使用的线程数。同一客户端可使用多个线程发送请求，提高并发量和吞吐量。
    
        有以下回显示例：
        
        ```output
        ====== SET ======
        10000000 requests completed in 60.53 seconds
        1000 parallel clients
        3 bytes payload
        keep alive: 1
        host configuration "save": 900 1 300 10 60 10000
        host configuration "appendonly": no
        multi-thread: yes
        threads: 15

        0.00% <= 0.4 milliseconds
        0.00% <= 0.5 milliseconds
        0.00% <= 0.6 milliseconds
        0.00% <= 0.7 milliseconds
        ...
        165196.42 requests per second
        ```

        set性能为165196.42rps，表示每秒处理165196个set请求，实际性能以运行为准。

    2. 测试get值。
    
        ```bash
        taskset -c 0-3 /home/opt/redis/src/redis-benchmark -h 192.168.1.58 -p 6380 -c 1000 -n 10000000 -r 100000 -t get --threads 15
        ```

        有以下回显示例：
        
        ```output
        ====== GET ======
        10000000 requests completed in 52.22 seconds
        1000 parallel clients
        3 bytes payload
        keep alive: 1
        host configuration "save": 900 1 300 10 60 10000
        host configuration "appendonly": no
        multi-thread: yes
        threads: 15

        0.00% <= 0.4 milliseconds
        0.00% <= 0.5 milliseconds
        0.00% <= 0.6 milliseconds
        0.00% <= 0.7 milliseconds
        ...
        177866.94 requests per second
        ```
        
        get性能为177866.94rps，表示每秒处理177866个get请求，实际性能以运行为准。
4. 测试完成后在服务端按Ctrl+C结束Redis进程。

#### 用户态性能测试（使用K-NET进行加速）

1. 请在服务端修改K-NET配置文件。运行K-NET进行网络加速时，会根据配置文件读取运行模式、网卡信息等内容，请根据前述查询得到信息填写。
    
    ```bash
    vim /etc/knet/knet_comm.conf
    ```

    按“i”进入编辑模式，修改配置项，文件内容示例如下：

    ```json
    "common": {
        "mode": 0, #1. 运行模式，0表示单进程模式
        ...
    },
    "interface": {
        ...
        "bdf_nums": [
            "0000:04:00.0"
        ], # 2. 填写获取的BDF号
        "mac": "ac:dc:ca:xx:xx:xx", # 3. 填写绑定网卡的MAC地址 
        "ip": "192.168.1.58",        # 4. 填写绑定网卡的IP地址
        ...
    },
        ...
    "dpdk": {
        "core_list_global": "1",  # 5. 数据面绑核，表示使用1号核。
        ...
        "socket_mem": "--socket-mem=1024", # 6. 网卡所在numa_node编号为0，在0号socket上分配1024MB大页内存，用户需要根据实际查看的numa_node编号进行更改，给网卡所在numa_node分配大页内存
        ...
    }
    ```

    > [!NOTE]说明
    >- "mode": 运行模式，0表示单进程模式，1表示多进程模式。此处填0。
    >- "bdf_nums"：填写获取的BDF号，此处以0000:04:00.0为例。
    >- "mac"：填写绑定网卡的MAC地址，此处以ac:dc:ca:xx:xx:xx为例。
    >- "ip"：填写绑定网卡的IP地址，此处以192.168.1.58为例。
    >- "core_list_global"：数据面绑核。需要为网卡所在CPU的中间值，NUMA node0所用CPU为0-23，此处可以填写1，表示使用1号核。
    >- "socket_mem"：给网卡所在numa_node分配的大页内存。网卡所在NUMA node0，在0号socket上分配1024MB大页内存，用户需要根据实际查看的numa_node编号进行更改。如果网卡所在NUMA node1，在0号socket上预分配0MB大页内存，在1号socket上分配1024MB大页内存，请填写为“--socket-mem=0,1024”。

    按“Esc”键退出编辑模式，输入 **:wq!**，按“Enter”键保存并退出文件。
2. DPDK接管网卡。
    1. 关闭网口。
    
        ```bash
        ip link set dev enp4s0f0 down
        ```
    
        > [!NOTE]说明
        > enp4s0f0为K-NET配置文件中填写的网口名称，后续会由DPDK接管，可使用`ip link show enp4s0f0`查看网卡状态是否为DOWN。

    2. 加载VFIO（Virtual Function I/O，虚拟功能输入输出）驱动。
            
        > [!NOTE]说明
        >
        >- 若系统没有硬件IOMMU支持或处于虚拟化环境下，执行以下命令将强制加载VFIO模块开启“no-IOMMU”模式，让VFIO框架在缺乏IOMMU硬件隔离的情况下强制运行。
        >- 若系统支持并开启了IOMMU，可仅执行`modprobe vfio-pci`。

        ```bash
        modprobe vfio enable_unsafe_noiommu_mode=1
        modprobe vfio-pci
        ```

    3. DPDK接管网卡。
    
        ```bash
        dpdk-devbind.py -b vfio-pci 0000:04:00.0
        dpdk-devbind.py -s
        ```

        有以下回显示例，表示DPDK接管网卡成功：

        ```output
        Network devices using DPDK-compatible driver
        ============================================
        0000:04:00.0 'Device 0222' drv=vfio-pci unused=hisdk3
        ```

        > [!NOTE]说明
        > 0000:04:00.0：K-NET配置文件中填写的BDF。

3. 服务端启动Redis业务。
    
    ```bash
    taskset -c 0-3 env LD_PRELOAD=/usr/lib64/libknet_frame.so redis-server /home/opt/redis/redis.conf --port 6380 --bind 192.168.1.58
    ```

    > [!NOTE]说明
    >- 0-3：绑定CPU到编号0-3的CPU核上运行，前述查询得到NUMA node0所用CPU核为0-23，需要保证在此范围。
    >- LD_PRELOAD=/usr/lib64/libknet_frame.so：加载K-NET加速的so文件。
    >- /home/opt/redis/redis.conf：Redis配置文件路径。
    >- 192.168.1.58：bind的IP地址，请根据实际情况替换为K-NET配置文件中填写的IP地址。

    回显中有hinic3字样，并显示对应MAC地址，表示启动成功：

    ```output
    * Ready to accept connections
    ...
    ...
    hinic3: Set new MAC address xx:xx:xx:xx:xx
    hinic3: Disable promiscuous, nic_dev: dbdf-0000:04:00.0, port_id: 0, promisc: 0
    hinic3: Disable allmulticast succeed, nic_dev: dbdf-0000:04:00.0, port_id: 0
    ...
    ```

4. 客户端执行redis-benchmark测试性能。
    1. 测试set值。
    
        ```bash
        taskset -c 0-3 /home/opt/redis/src/redis-benchmark -h 192.168.1.58 -p 6380 -c 1000 -n 10000000 -r 100000 -t set --threads 15
        ```

        > [!NOTE]说明
        > 此处测试命令需和测试内核态时的参数保持一致，以保证结果的可对比性。
        
        有以下回显示例：
        
        ```output
        ====== SET ======
        10000000 requests completed in 30.68 seconds
        1000 parallel clients
        3 bytes payload
        keep alive: 1
        host configuration "save": 900 1 300 10 60 10000
        host configuration "appendonly": no
        multi-thread: yes
        threads: 15

        0.00% <= 0.2 milliseconds
        0.00% <= 0.3 milliseconds
        20.77% <= 0.4 milliseconds
        92.43% <= 0.5 milliseconds
        ...
        325913.38 requests per second
        ```

        则set性能为325913.38rps，表示每秒处理325913个set请求，实际性能以运行为准。
    2. 测试get值。
        
        ```bash
        taskset -c 0-3 /home/opt/redis/src/redis-benchmark -h 192.168.1.58 -p 6380 -c 1000 -n 10000000 -r 100000 -t get --threads 15
        ```

        > [!NOTE]说明
        > 此处测试命令需和测试内核态时的参数保持一致，以保证结果的可对比性。

        有以下回显示例：
        
        ```output
        ====== GET ======
        10000000 requests completed in 30.59 seconds
        1000 parallel clients
        3 bytes payload
        keep alive: 1
        host configuration "save": 900 1 300 10 60 10000
        host configuration "appendonly": no
        multi-thread: yes
        threads: 15

        0.00% <= 0.2 milliseconds
        0.00% <= 0.3 milliseconds
        35.39% <= 0.4 milliseconds
        93.07% <= 0.5 milliseconds

        ...
        332677.97 requests per second
        ```

        则get性能为332677.97rps，表示每秒处理332677个get请求，实际性能以运行为准。

    |  项目       |    set性能  |    get性能 |  
    |------------|-------------|-----------|
    |   内核态        |    165196.42rps      |    177866.94rps  |
    |   用户态（K-NET加速）  |    325913.38rps      |   332677.97rps   |

    通过对比可以看到使用K-NET进行网络加速后，Redis的set和get性能均有两倍左右的提升。

5. 测试完成后在服务端按Ctrl+C结束Redis进程。
6. （可选）测试完成后，若需要恢复到内核态，请在服务端取消DPDK接管网卡。
    
    ```bash
    dpdk-devbind.py -b "hisdk3" 0000:04:00.0
    ```

    > [!NOTE]说明
    > 取消接管网卡后，可使用命令`ip a`查看，若有对应网卡信息表示已取消接管。

## 更多功能

关于K-NET更多特性详细使用方式请参见[特性支持](./feature_guide/feature_overview.md)。

## 修订记录

|发布版本| 发布日期   | 修订说明  |
|------|------|-------|
|  01    | 2026-10-30  | 第一次正式发布。|
