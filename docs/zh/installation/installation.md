# 安装

本文档介绍K-NET安装部署。涵盖安全检查、DPDK（Data Plane Development Kit，数据平面开发套件）编译、dpdk-hinic3驱动、K-NET RPM安装流程（安装步骤适用于所有需要部署运行K-NET的物理机或虚拟机）。

## 安装要求

安装前请确认对应的软硬件配套关系，详情可参见[版本配套关系](../release_note.md#版本配套关系)。

## 安全检查

### 检查Glibc版本

```bash
ldd --version
```

Glibc 2.10及以上版本会开启堆栈保护，若查询出来的版本低于2.10，建议升级至2.10以上。

### 检查ASLR是否开启

ASLR（Address Space Layout Randomization，地址空间布局随机化）是一种针对缓冲区溢出的安全保护技术，通过地址布局的随机化，增加攻击者预测目的地址的难度。

```bash
cat /proc/sys/kernel/randomize_va_space
```

若结果不等于2，请执行以下命令开启ASLR。

```bash
bash -c 'echo 2 >/proc/sys/kernel/randomize_va_space'
```

## 安装依赖包

1. 安装系统依赖。

    ```bash
    yum install -y libcap-devel tar gzip vim rpm-build iputils
    ```

2. 安装部署工具依赖。

    ```bash
    yum install -y jq
    ```

3. 安装libboundscheck依赖。
    - openEuler操作系统下：

    ```bash
    yum install -y libboundscheck
    ```

    - CTyunOS操作系统下请参考：[https://atomgit.com/openeuler/libboundscheck/blob/v1.1.16/README.md](https://atomgit.com/openeuler/libboundscheck/blob/v1.1.16/README.md)。

## 安装DPDK

参考[版本配套关系](../release_note.md#版本配套关系)确认需要安装的DPDK版本。

> [!NOTE]说明
> 无论系统是否已安装DPDK，均需按以下完整流程重新编译安装，以确保dpdk-hinic3驱动patch已打入DPDK源码后再编译，不可跳过。可先通过pkg-config查询当前DPDK版本作为参考：

```bash
pkg-config --modversion libdpdk 2>/dev/null || echo "未找到DPDK或pkg-config未配置"
```

如果回显未显示DPDK版本，建议检查是否安装了DPDK或重新安装DPDK。

在安装DPDK时应避免直接使用Yum源，因为Yum源安装的版本存在不可控风险。

1. 安装DPDK需要的依赖。

    ```bash
    yum install -y gcc meson ninja-build numactl-devel python3-pyelftools libnl3 libnl3-devel
    ```

2. 下载DPDK软件包，以安装路径“/home/opt”、DPDK版本21.11.7为例。

    ```bash
    mkdir /home/opt
    cd /home/opt
    wget https://fast.dpdk.org/rel/dpdk-21.11.7.tar.xz
    ```

    > [!NOTE]说明
    > 若执行**wget**命令出现错误“ERROR: The certificate of ‘xxxxx’ is not trusted”，请在命令末尾增加“--no-check-certificate”参数。

3. 解压DPDK软件包。
    
    ```bash
    tar -xf dpdk-21.11.7.tar.xz
    ```

4. 获取dpdk-hinic3 PMD（Poll Mode Driver，轮询模式驱动）源码。

    ```bash
    # 拉取dpdk仓库代码并切换到hinic3_master分支
    git clone https://atomgit.com/openeuler/dpdk.git -b hinic3_master dpdk-hinic3_master
    ```

5. 获取配套版本的tag。

    配套的dpdk-hinic3版本请参见[版本配套表](../release_note.md)，跳转查看对应的commitid。

    以下为commitid位置示例：

    ![hinic3版本tag页面](../figures/hinic3p2.png)

6. 切换至配套版本tag。

    > [!NOTE]说明
    > 命令中的\<commitid>请以实际获取值替换。

    ```bash
    cd dpdk-hinic3_master
    git checkout <commitid>
    git log --oneline -n 1
    ```

    以下为`git log --oneline -n 1`回显示例：

    ```bash
    0d6bdb7 (HEAD, tag: hinic3-26.1.rc1-0630.r1) !430 [fix] scatter rx enable default
    ```

7. 将dpdk-hinic3驱动代码打进到DPDK源码中。

    ```bash
    sh install.sh ../dpdk-stable-21.11.7 install
    ```

8. 编译并安装DPDK，包含dpdk-hinic3驱动。

    ```bash
    cd ../dpdk-stable-21.11.7
    meson -Ddisable_drivers=net/cnxk -Dibverbs_link=dlopen -Dplatform=generic -Denable_kmods=false -Dprefix=/usr build
    ```

    回显示例：

    ![DPDK meson配置build命令回显截图：展示DPDK源码编译配置成功的关键日志字段](../figures/zh-cn_image_0000002503958012.png)

    ```bash
    ninja -C build
    ```

    回显示例：

    ![DPDK ninja build编译回显截图：展示编译完成后的产物路径](../figures/zh-cn_image_0000002535517975.png)

    ```bash
    ninja install -C build
    ```

    回显示例：

    ![DPDK ninja install安装回显截图：展示DPDK编译产物安装至/usr/local的安装完成日志](../figures/zh-cn_image_0000002503798182.png)

9. 检查dpdk-hinic3驱动。

    ```bash
    ls -l /usr/lib64/librte_net_hinic3.so*
    ```

    以下为`ls -l /usr/lib64/librte_net_hinic3.so*`回显示例：

    ```output
    -rw-r--r--. 1 root root       23 Sep 1 10:30 /usr/lib64/librte_net_hinic3.so -> dpdk/pmds-22.0/librte_net_hinic3.so.22
    -rw-r--r--. 1 root root       25 Sep 1 10:30 /usr/lib64/librte_net_hinic3.so.22 -> dpdk/pmds-22.0/librte_net_hinic3.so.22
    -rw-r--r--. 1 root root   371976 Sep 1 10:30 /usr/lib64/librte_net_hinic3.so.22.0 -> dpdk/pmds-22.0/librte_net_hinic3.so.22.0
    ```

    > [!NOTE]说明
    > 以DPDK 21.11.7版本为例，此处DPDK的so版本为21 + 1，即为22。

## （可选）安装抓包工具

> [!NOTE]说明
>
>- 启用K-NET抓包功能才需要参考以下步骤安装，无需抓包可直接跳过以下步骤。
>- 以下提到的“dpdk-stable-21.11.7”为DPDK解压所得目录，其他版本DPDK需自行适配。

1. 安装抓包工具依赖。

    ```bash
    yum install -y libpcap-devel libpcap make
    ```

2. 确保“dpdk-stable-21.11.7/app/dumpcap”目录下只有DPDK示例程序main.c和meson.build。若该目录下有其他文件，建议用户迁移至其他路径。
3. 请参见[dumpcap.patch的Gitee](https://gitee.com/openeuler/dpdk/blob/575def3e5f5be8da8662d442c6ecd46e9ec82acf/patch/dpdk-21.11.7-dumpcap.patch)获取dpdk-21.11.7-dumpcap.patch并上传至“dpdk-stable-21.11.7/app”目录。
4. 进入“dpdk-stable-21.11.7/app”目录，应用patch。

    ```bash
    patch -p1 -d dumpcap/ < dpdk-21.11.7-dumpcap.patch
    ```

5. 进入dumpcap目录，执行make得到适配K-NET的dumpcap。

    > [!NOTE]说明
    > 如果编译失败，是由于缺少头文件或动态库，请检查Makefile中DPDK头文件路径INCLUDEDIR、DPDK动态库路径LDDIR、libpcap动态库路径LIBPCAPDIR下是否存在相应库或头文件，若不存在，安装后修改路径确保该路径下有对应文件。

    ```bash
    cd dumpcap
    make
    ```

6. 授予驱动和编译抓包程序执行权限。

    > [!NOTE]说明
    >
    >- 若为root用户可跳过此步骤。
    >- CAP_SYS_RAWIO：允许进程直接访问硬件端口和内存，DPDK初始化时访问/dev/vfio/noiommu-0所需，VFIO（Virtual Function I/O，虚拟功能输入输出）的No-IOMMU模式所需。
    >- CAP_DAC_READ_SEARCH：忽略文件读权限检查，忽略目录搜索权限，用于绕过文件访问控制权限，访问/proc/self/pagemaps。
    >- CAP_SYS_ADMIN：允许执行系统管理任务，加载或卸载文件系统，设置磁盘等，用于DPDK初始化时读取/proc/self/pagemaps。
    >- +ep：添加的权限，e表示Effective（执行时生效），p表示Permitted（允许权限）。

    ```bash
    chmod a+s /usr/lib64/librte_net_hinic3.so
    setcap cap_sys_rawio,cap_dac_read_search,cap_sys_admin+ep dumpcap
    ```

7. （可选）若需要编译DPDK应用于其他业务时，请消除dpdk-21.11.7-dumpcap.patch的影响，操作顺序如下：
    1. 请先确保在“dpdk-stable-21.11.7”目录下。

        ```bash
        cd ./app/dumpcap
        ```

    2. 删除文件使得最后保留main.c Makefile meson.build三个文件。

        ```bash
        make clean 
        rm *.pcap
        ```

    3. 回退到“dpdk-stable-21.11.7/app”目录。

        ```bash
        cd ../
        ```

    4. 撤销patch变更。

        ```bash
        patch -p1 -Rd dumpcap/ < dpdk-21.11.7-dumpcap.patch
        ```

    5. 撤销后“dpdk-stable-21.11.7/app/dumpcap”恢复到源码刚解压后的状态，即只包含main.c和meson.build。

        ```bash
        ls dumpcap
        ```

        回显示例：

        ```output
        main.c meson.build
        ```

## 安装K-NET

单服务器快捷部署时，请参考命令行安装方式。多个服务器批量部署时，请参考Computing ToolKit批量安装。请用户根据实际安装规模选择。

### 命令行安装

1. 下载<term>K-NET</term>源码并编译。
    此处以/home/knet-repo目录为例。
    
    ```bash
    mkdir -p /home/knet-repo
    cd /home/knet-repo
    git clone https://atomgit.com/openeuler/knet.git
    ```

2. 切换到配套版本tag。
    如果需切换的K-NET版本为[26.2.0](https://gitcode.com/openeuler/knet/tags)，则commitid为2d9892b0。

    > [!NOTE]说明
    > 命令中的\<commitid>请以实际获取值替换。
    
    ```bash
    cd knet
    git checkout <commitid>
    ```

3. 编译构建RPM包。

    DPDK来源由环境变量`KNET_DPDK_PATH`控制。可先执行`echo $KNET_DPDK_PATH`查看当前是否已设置该变量，再按实际环境二选一：

    - **设置`KNET_DPDK_PATH`**：build.py直接软链复用`KNET_DPDK_PATH`指向的已安装/已编译DPDK，跳过DPDK编译。建议先按[安装DPDK](#安装dpdk)章节完成DPDK的编译安装（含dpdk-hinic3驱动），随后通过`KNET_DPDK_PATH`复用该DPDK，避免重复编译。

        > [!NOTE]说明
        > DPDK版本兼容性由用户自行保证，K-NET不做版本校验。请确保 `KNET_DPDK_PATH` 指向的 DPDK 为兼容性版本，否则可能导致K-NET运行异常。
        >
        > `KNET_DPDK_PATH`指向的DPDK需包含`lib64/pkgconfig/libdpdk.pc`，且构建机已安装`pkg-config`，build.py依赖该文件生成`libdpdk.so`。按[安装DPDK](#安装dpdk)章节编译安装的DPDK已满足该条件；若为手工拷贝或裁剪安装，缺少`.pc`文件时build.py会报错退出。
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

4. 安装K-NET。

    若首次安装，执行以下命令：
    - 鲲鹏架构：

        ```bash
        rpm -ivh build/rpmbuild/RPMS/knet-1.4.0.aarch64.rpm
        ```

    - x86架构：

        ```bash
        rpm -ivh build/rpmbuild/RPMS/knet-1.4.0.x86_64.rpm
        ```
    
    成功回显如下：
        
    ```output
    Verifying...          ###################################[100%]
    Preparing...          ###################################[100%]
    Updating/installing...
         1:knet-1.4.0-1       ###################################[100%]
    ```

    若安装过K-NET，执行以下命令直接升级：
    - 鲲鹏架构：

        ```bash
        rpm -Uvh build/rpmbuild/RPMS/knet-1.4.0.aarch64.rpm --force --nodeps
        ```

    - x86架构：

        ```bash
        rpm -Uvh build/rpmbuild/RPMS/knet-1.4.0.x86_64.rpm --force --nodeps
        ```

    成功回显如下：

    ```output
    Verifying...          ###################################[100%]
    Preparing...          ###################################[100%]
    Updating/installing...
        1:knet-1.4.0-1       ###################################[50%]
    Cleaning up/removing...
        2:knet-1.4.0-1       ###################################[100%]
    ```        

### Computing ToolKit批量安装

对于Computing ToolKit方式的安装部署方法，请参见[批量运维](../reference/common_operations/batch_om.md)，将安装命令替换为如下，以鲲鹏环境初次安装K-NET为例：

```bash
cd /path; rpm -ivh knet-1.4.0.aarch64.rpm
```

> [!NOTE]说明
>“/path”为用户传输K-NET的RPM包路径，请根据实际填写。
