# A Case for Redundant Arrays of Inexpensive Disks (RAID)

# Abstract 摘要

>Increasing performance of CPUs and memories will be squandered if not matched by a similar performance increase in I/O. While the capacity of Single Large Expensive Disks (SLED) has grown rapidly, the performance improvement of SLED has been modest. Redundant Arrays of Inexpensive Disks (RAID), based on the magnetic disk technology developed for personal computers, offers an attractive alternative to SLED, promising improvements of an order of magnitude in performance, reliability, power consumption, and scalability. This paper introduces five levels of RAIDs, giving their relative cost/performance, and compares RAID to an IBM 3380 and a Fujitsu Super Eagle.

如果 I/O 性能不能以类似的速度提升，那么 CPU 和内存性能的增长就会被白白浪费掉。虽然“单个大型昂贵磁盘”（SLED）的容量增长很快，但它的性能提升却比较有限。基于个人计算机磁盘技术发展起来的“廉价磁盘冗余阵列”（RAID），为 SLED 提供了一种很有吸引力的替代方案。RAID 有希望在性能、可靠性、功耗以及可扩展性方面带来一个数量级的改进。本文提出了五种 RAID 级别，分析了它们各自的成本/性能关系，并把 RAID 与 IBM 3380 和 Fujitsu Super Eagle 两种磁盘系统进行了比较。

# Background: Rising CPU and Memory Performance CPU 与内存性能持续上升

>The users of computers are currently enjoying unprecedented growth in the speed of computers. Gordon Bell said that between 1974 and 1984, single chip computers improved in performance by 40% per year, about twice the rate of minicomputers. In the following year Bill Joy predicted an even faster growth:
>
>MIPS = 2^(Year-1984)
>
>Mainframe and supercomputer manufacturers, having difficulty keeping pace with the rapid growth predicted by "Joy's Law," cope by offering multiprocessors as their top-of-the-line product. But a fast CPU does not a fast system make. Gene Amdahl related CPU speed to main memory size using this rule:
>
>Each CPU instruction per second requires one byte of main memory;
>
>If computer system costs are not to be dominated by the cost of memory, then Amdahl's constant suggests that memory chip capacity should grow at the same rate. Gordon Moore predicted that growth rate over 20 years ago:
>
>transistors/chip = 2^(Year-1964)
>
>As predicted by Moore's Law, RAMs have quadrupled in capacity every two to three years. Recently the ratio of megabytes of main memory to MIPS has been defined as alpha, with Amdahl's constant meaning alpha = 1. In part because of the rapid drop of memory prices, main memory sizes have grown faster than CPU speeds and many machines are shipped today with alphas of 3 or higher.
>
>To maintain the balance of costs in computer systems, secondary storage must match the advances in other parts of the system. A key measure of magnetic disk technology is the growth in the maximum number of bits that can be stored per square inch... Magnetic disk technology has doubled capacity and halved price every three years...
>
>Capacity is not the only memory characteristic that must grow rapidly to maintain system balance, since the speed with which instructions and data are delivered to a CPU also determines its ultimate performance. The speed of main memory has kept pace for two reasons:
> (1) the invention of caches...
> (2) SRAM technology...
>
>In contrast to primary memory technologies, the performance of single large expensive magnetic disks (SLED) has improved at a modest rate. These mechanical devices are dominated by the seek and the rotation delays... the raw seek time only improved at a rate of 7% per year.
>
>To maintain balance, computer systems have been using even larger main memories or solid state disks to buffer some of the I/O activity. This may be a fine solution for applications whose I/O activity has locality of reference... but applications dominated by a high rate of random requests for small pieces of data... or by a low number of requests for massive amounts of data... are facing a serious performance limitation. 

计算机用户正在经历前所未有的性能增长。Gordon Bell 指出，在 1974 到 1984 年间，单芯片计算机的性能每年大约提升 40%，大约是小型机提升速度的两倍。随后一年，Bill Joy 又预测了更快的增长速度：

**MIPS = 2^(年份 - 1984)**

大型机和超级计算机制造商很难跟上这种由 “Joy 定律” 预测的快速增长，于是它们开始把多处理器系统作为高端产品推出。但是，**CPU 快并不等于整个系统都快**。Gene Amdahl 用下面这条规则把 CPU 速度和主存大小联系起来：

**每秒 1 条 CPU 指令，需要 1 字节主存。**

如果不希望系统成本被内存完全主导，那么按照 Amdahl 这个常数，内存芯片容量也必须以相近速度增长。20 多年前，Gordon Moore 已经预测了这种增长趋势：

**每个芯片上的晶体管数 = 2^(年份 - 1964)**

正如摩尔定律所预测的那样，RAM 的容量大约每 2 到 3 年增长 4 倍。后来，人们把“主存容量（MB）与处理器速度（MIPS）的比值”定义为 alpha；按 Amdahl 的观点，alpha = 1。由于内存价格迅速下降，主存容量的增长速度实际上比 CPU 更快，很多机器今天的 alpha 已经达到 3 甚至更高。

为了让整个计算机系统在成本上保持平衡，**二级存储（也就是磁盘这一层）** 也必须跟上系统其他部分的进步。衡量磁盘技术的一项关键指标，是每平方英寸能够存储多少位数据。磁盘技术在容量上确实进步很快：大约每三年容量翻倍、价格减半，与半导体存储器的增长率相一致。实际上在1967年至1979年间，IBM数据处理系统的平均磁盘容量与其主存储器的发展速度相当。

但是，要维持系统平衡，光有容量增长还不够。把指令和数据送到 CPU 的速度，同样会决定系统的最终性能。主存之所以能跟上 CPU，主要有两个原因：
 （1）缓存（cache）的发明，使得一个较小的缓冲区可以自动保存大量常用数据；
 （2）构建缓存所用的 SRAM 技术，其速度也在快速提升。

相比之下，**单个大型昂贵磁盘（SLED）的性能提升却很有限**。这是因为磁盘属于机械设备，它的主要延迟来自**寻道时间**和**旋转延迟**。从 1971 到 1981 年，高端 IBM 磁盘的原始寻道时间只提升了大约 2 倍，而旋转时间几乎没有变化；当密度更大时，传输速率也会更高信息被找到，且额外的磁头可以减少平均寻道时间，但寻道时间的改进速度只有每年大约 7%。短期内也看不出会有更快的提升。

为了维持系统平衡，计算机系统开始使用更大的主存，或者使用固态磁盘来缓冲部分 I/O 活动。对那些具有**局部性**的应用来说，这可能是个不错的方法；但对于两类应用，这种办法并不能真正解决问题：
 一类是需要频繁随机读取小数据块的应用（例如事务处理系统）；
 另一类是请求次数不多、但每次都要传输海量数据的应用（例如超级计算机中的大型模拟程序）。
 这些应用正在面临严重的性能限制。

```cpp
mips 是  Millions of Instructions Per Second（每秒百万条指令），用于衡量CPU执行指令的速度。一个值越高，代表CPU在1秒内能处理的指令越多，通常性能就越强。
    
 CPU、内存都在加速，尽管磁盘容量进步很多，但是磁盘访问速度没有同步提升。它受2个东西限制,寻道时间（seek time）：磁头移动到正确磁道需要时间
旋转延迟（rotation delay）:盘片转到目标扇区要花时间

系统平衡被打破I/O crisis：
CPU等数据
内存也可能装着更多数据，但是外部数据进不来
整机性能被最慢的一环拖住
    
靠缓存和更大内存并不能解决一切，两类场景：
A.事务处理，例如银行转账、订单系统、数据库随机查询
特点是请求很多，每次读写的数据很小，位置是随机的。
很受磁盘寻道和旋转延迟影响。
B.超级计算。
特点是请求次数不一定多，但是传输数据量很大。需要很高的总带宽
因此“小而随机”的I/O，大而连续的I/O，单个磁盘都不够用    

这一节的核心逻辑链：
CPU/内存越来越快
->系统需要更快的I/O
->但单个大磁盘是机械设备，受寻道和旋转延迟限制，性能提升太慢
->I/O成为瓶颈
->必须寻找新的磁盘组织方式（RAID后面为什么会出现）
```

# The Pending I/O CrisisI/O 危机

>What is the impact of improving the performance of some pieces of a problem while leaving others the same? Amdahl's answer is now known as Amdahl's Law:
>
>S = 1 / ((1 - f) + f/k)
>
>where:
>S = the effective speedup;
>f = fraction of work in faster mode; and
>k = speedup while in faster mode.
>
>Suppose that some current applications spend 10% of their time in I/O. Then when computers are 10X faster—according to Bill Joy in just over three years—then Amdahl's Law predicts effective speedup will be only 5X. When we have computers 100X faster—via evolution of uniprocessors or by multiprocessors—this application will be less than 10X faster, wasting 90% of the potential speedup.
>
>While we can imagine improvements in software file systems via  buffering for near term I/O demands, we need innovation to avoid an I/O  crisis.

如果我们只提升系统中某一部分的性能，而让其他部分保持不变，会发生什么？Amdahl 给出了答案，这就是著名的 **Amdahl 定律**：

![image-20260405133237249](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405133237249.png)

其中：

- S：整体系统的加速比
- f：被加速部分在总工作中的占比
- k：这部分被加速的倍数

假设当前某些应用程序有 **10% 的时间花在 I/O 上**。那么，当计算机性能提升 **10 倍**（根据 Bill Joy 的预测，这只需要三年多时间），根据 Amdahl （阿姆达尔）定律，系统整体的加速只有 **5 倍**。

当计算机性能提升到 **100 倍**（无论是单核进化还是多处理器系统实现），该应用的整体速度仍然不到 **10 倍**，也就是说 **90% 的潜在性能提升被浪费掉了**。

虽然我们可以设想通过缓冲来改善软件文件系统以满足近期的I/O需求，但为了避免I/O危机，我们仍需进行创新。

```cpp
I/O占10% -> CPU占90%（被加速的f）
注意这里“计算机性能提升”指的是CPU/处理器部分的性能提升，I/O部分速度不变。提升10倍（k=10）
当k趋向于无穷大，整体系统加速最多10倍（受限于10%的I/O）

花了很多钱升级CPU，但大部分性能根本用不上
```

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405140416265.png" alt="image-20260405140416265" style="zoom:67%;" />

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405140432770.png" alt="image-20260405140432770" style="zoom:67%;" />

# A Solution: Arrays of Inexpensive Disks 解决方案：廉价磁盘阵列

>Rapid improvements in capacity of large disks have not been the only target of disk designers, since personal computers have created a market for inexpensive magnetic disks. These lower cost disks have lower performance as well as less capacity. Table I below compares the top-of-the-line IBM 3380 model AK4 mainframe disk, Fujitsu M2361A "Super Eagle" minicomputer disk, and the Conner Peripherals CP 3100 personal computer disk.
>
>One surprising fact is that the number of I/Os per second per actuator in an inexpensive disk is within a factor of two of the large disks. In several of the remaining metrics, including price per megabyte, the inexpensive disk is superior or equal to the large disks.
>
>The small size and low power are even more impressive since disks  such as the CP3100 contain full track buffers and most functions of the  traditional mainframe controller. Small disk manufacturers can provide  such functions in high volume disks because of the efforts of standards  committees in defining higher level peripheral interfaces, such as the ANSI  X3.131-1986 Small Computer System Interface (SCSI). Such standards  have encouraged companies like Adeptec to offer SCSI interfaces as single  chips, in turn allowing disk companies to embed mainframe controller  functions at low cost. Figure 1 compares the traditional mainframe disk  approach and the small computer disk approach. The same SCSI interface  chip embedded as a controller in every disk can also be used as the direct  memory access (DMA) device at the other end of the SCSI bus.
>
>Such characteristics lead to our proposal for building I/O systems as arrays of inexpensive disks, either interleaved for the large transfers of supercomputers or independent for the many small transfers of transaction processing. Using the information in Table I, 75 inexpensive disks potentially have 12 times the I/O bandwidth of the IBM 3380 and the same capacity, with lower power consumption and cost.

磁盘设计的目标不仅仅是提升大型磁盘的容量。随着个人计算机的发展，市场上出现了大量**廉价磁盘**。这些磁盘的单个性能较低，容量也较小，但价格更便宜。论文中的表 1 对比了三种磁盘：IBM 3380（大型机磁盘）、Fujitsu Super Eagle（小型机磁盘）以及 Conner CP3100（个人电脑磁盘）。

CP3100等磁盘虽然体积小、功耗低，但令人印象深刻的是，它们包含了完整的磁道缓冲区和传统大型机控制器的大部分功能。由于标准委员会在定义更高级的外围设备接口（如ANSI X3.131-1986小型计算机系统接口（SCSI））方面所做的努力，小型磁盘制造商得以在大容量磁盘中提供这些功能。这些标准促使Adeptec等公司以单芯片形式提供SCSI接口，从而使磁盘公司能够以低成本嵌入大型机控制器功能。图1比较了传统大型机磁盘方案和小型计算机磁盘方案。每个磁盘中作为控制器嵌入的相同SCSI接口芯片，也可用作SCSI总线另一端的直接内存访问（DMA）设备。

一个令人惊讶的事实是：**廉价磁盘在每个执行器（磁头）上的 I/O 次数，与大型磁盘只相差不到 2 倍**。在其他一些指标上（例如每 MB 成本），廉价磁盘甚至优于或不逊于大型磁盘。

基于这些特点，作者提出一种新的 I/O 系统设计思路：**用多个廉价磁盘组成阵列**。这种阵列可以：

- 对于超级计算机：把数据分布（交错）到多个磁盘上，提高大规模传输性能
- 对于事务处理系统：让多个磁盘独立工作，提高小请求并发能力

根据表 1 的数据，**75 个廉价磁盘可以提供约 12 倍于 IBM 3380 的 I/O 带宽，同时具有相同的容量，而且成本更低、功耗更小。**

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405142824787.png" alt="image-20260405142824787" style="zoom: 67%;" />

```cpp
IBM3380大型机 VS ConnersCP3100pc机
单盘功耗：3380有4个执行器（Actuators），所以单盘功耗是6600W / 4 = 1650W
假设目标容量是7500MB，所需要CP3100数量 = 7500MB / （100MB/盘）= 75块，即75块pc磁盘的总容量与1台IBM3380完全相同。

性能：IO/请求/秒 IOPS：IBM3380整机最大IOPS=200，75块CP3100整机最大75*30=2250，性能约是2250/200=11.25倍。
传输速度 MB/s IBM3380出书速率3MB/s,75块CP3100总传输速率=75*1=75MB/s,带宽倍数是25倍。注意文章强调I/O带宽时，主要指的是IOPS（小请求并发能力），而不是连续传输带宽。对事务处理系统。IOPS更重要。

成本：1台IBM3380需要7500MB * 10/18 = 75000/135000，75块CP3100需要7500MB * 7/10 = 52500/75000。75块PC磁盘成本更低。
功耗：1台IBM3380需要6600W，而75块CP3100需要10W*75=750W，功耗仅为大型机磁盘的11%（750 / 6600 = 0.114）    
```

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405151431221.png" alt="image-20260405151431221" style="zoom:67%;" />

# Caveats + And Now The Bad News: Reliability 注意事项 + 坏消息：可靠性问题

>We cannot explore all issues associated with such arrays in the space  available for this paper, so we concentrate on fundamental estimates of price-performance and reliability. Our reasoning is that if there are no  advantages in price-performance or terrible disadvantages in reliability, then  there is no need to explore further. We characterize a transaction-processing  workload to evaluate performance of a collection of inexpensive disks, but  remember that such a collection is just one hardware component of a  complete tranaction-processing system. While designing a complete TPS  based on these ideas is enticing, we will resist that temptation in this  paper. Cabling and packaging, certainly an issue in the cost and reliability  of an array of many inexpensive disks, is also beyond this paper's scope.

由于本文篇幅有限，我们无法探讨与此类阵列相关的所有问题，因此我们重点关注性价比和可靠性的基本估计。我们的推理是，如果性价比没有优势，或者在可靠性方面有严重劣势，那么就没有必要进一步探讨。我们定义了一个事务处理工作负载来评估一组廉价磁盘的性能，但请记住，这样的磁盘组只是完整事务处理系统中的一个硬件组件。虽然基于这些想法设计一个完整的TPS（事务处理系统）颇具吸引力，但本文将避免这种诱惑。布线和封装无疑是许多廉价磁盘阵列在成本和可靠性方面的一个问题，但也不在本文的讨论范围内。

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405162549707.png" alt="image-20260405162549707" style="zoom:67%;" />

```cpp
这一节核心意思是：虽然用廉价磁盘阵列RAID在理论上很美好，但真正把它们接入计算机系统并管理起来，会遇到两个现实世界的麻烦——接口差异和可靠性计算。
注意事项一：接口与控制器的成本差异
大型机需要专用的、复杂的通道channel和控制器controller。这些设备非常贵，而且通常一个控制器只连接少数几个大磁盘。对于RAID，隐含问题就是如果用75个廉价磁盘替换1个大型机磁盘，不能简单只买75个裸盘，需要1套能连接这么多磁盘的大型接口和控制器系统。这套成本可能非常高，抵消磁盘本身价格优势。
小型机使用SCSI接口，图中的DMA和SCSI芯片是单芯片解决方案，成本低。且一个SCSI总线本身就设计用来连接多个磁盘。所以正是因为接口和控制器成本极低，对于廉价磁盘来说，控制器成本可以忽略不计。
结论是论文提醒读者，RAID方案之所以可行，前提是存在低成本、高集成度的接口技术（如SCSI）。如果没有这种技术，连接大量磁盘的控制器成本就会让整个方案失去意义。
```

>The unreliability of disks forces computer systems managers to make  backup versions of information quite frequendy in case of failure. What  would be the impact on reliability of having a hundredfold increase in  disks? Assuming a constant failure rate-that is, an exponentially  distributed time to failure-and that failures are independent-both  assumptions made by disk manufacturers when calculating the Mean Time  To Failure (MTTF)—the reliability of an array of disks is: Using the information in Table I, the MTTF of 100 CP 3100 disks is  30,000/100 = 300 hours, or less than 2 weeks. Compared to the 30,000  hour (> 3 years) MTTF of the IBM 3380, this is dismal. If we consider  scaling the array to 1000 disks, then the MTTF is 30 hours or about one  day, requiring an adjective worse than dismal. Without fault tolerance, large arrays of inexpensive disks are too  unreliable to be useful.

磁盘的不可靠性迫使计算机系统管理人员不得不经常备份信息，以防系统出现故障。如果磁盘数量增加一百倍，会对系统可靠性产生什么影响？假设磁盘的失效率是恒定的（也就是故障时间服从指数分布），并且各个磁盘的故障是相互独立的，那么磁盘阵列的可靠性可以表示为：

**磁盘阵列的平均无故障时间（MTTF） = 单个磁盘的 MTTF / 磁盘数量**

根据表 1 的数据，如果一个磁盘的 MTTF 是 30,000 小时，那么：

- 使用 100 个磁盘时：
   MTTF = 30,000 / 100 = 300 小时（不到 2 周）

相比之下，单个磁盘的 MTTF 是 30,000 小时（超过 3 年）。

如果扩展到 1000 个磁盘，那么：

- MTTF = 30 小时（大约一天）

可以说情况“非常糟糕”。

因此，如果没有容错机制，大规模的廉价磁盘阵列**在可靠性上完全不可用**。

```cpp
注意事项二：可靠性的工程实现
大型机单个磁盘的MTTF（Mean Time To Failure 平均无故障时间）很高，且通过专用通道/控制器连接，故障域小。
小型机单个廉价磁盘的MTTF虽然标称和大型机一样（3W小时），但是把75个磁盘接在一条共享的SCSI总线上，情况变得复杂：
木桶效应：阵列的整体可靠性 = 单个磁盘MTTF / 磁盘数量。因此75个磁盘，整体MTTF只有400小时（约16天），意味着每隔几周就会坏。所以必须设计一个机制管理频繁的故障。比如利用冗余解决可靠性（如镜像或者校验）。
```

# A Better Solution: RAID 一个更好的解决方案：RAID

>To overcome the reliability challenge, we must make use of extra disks containing redundant information to recover the original information when a disk fails. Our acronym for these Redundant Arrays of Inexpensive Disks is RAID. To simplify the explanation of our final proposal and to avoid confusion with previous work, we give a taxonomy of five different organizations of disk arrays, beginning with mirrored disks and progressing through a variety of alternatives with differing performance and reliability. We refer to each organization as a RAID level.
>
>The reader should be forewarned that we describe all levels as if implemented in hardware solely to simplify the presentation, for RAID ideas are applicable to software implementations as well as hardware.

为了克服可靠性方面的挑战，我们必须使用一些额外的磁盘，在这些磁盘中存放**冗余信息**；这样当某个磁盘发生故障时，就能够利用这些冗余信息恢复原始数据。我们把这种“**廉价磁盘冗余阵列**（Redundant Arrays of Inexpensive Disks）”简称为 **RAID**。为了便于解释我们的最终方案，也为了避免和以往工作混淆，我们给出了一个由五种不同磁盘阵列组织方式构成的分类体系：从**镜像磁盘**开始，逐步过渡到若干种在**性能**和**可靠性**上各不相同的替代方案。我们把每一种组织方式称为一个 **RAID 级别（RAID level）**。

读者需要预先注意：为了简化叙述，我们把所有 RAID 级别都当作是**用硬件实现**的来描述；但实际上，RAID 的思想同样适用于**软件实现**，并不局限于硬件。

```cpp
硬raid:有一个独立的专用硬件（RAID卡）来负责所有RAID计算和管理。RAID卡上有自己的处理器（I/O处理器）、缓存、电池备份单元。操作系统看到的是一个逻辑磁盘，不直接接触每块物理盘。数据分拆、奇偶校验计算（比如 RAID 5/6）都由 RAID 卡完成。
软raid:没有专用RAID硬件，完全由操作系统（或软件层）用CPU和内存来实现RAID逻辑。  操作系统可以直接看到所有物理盘。通过驱动程序或者软件模块（如 Linux 的 mdadm、Windows 的跨区卷/镜像卷、ZFS、存储空间等）来组合成 RAID。  CPU 负责所有条带计算、奇偶校验等。
```

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405172414727.png" alt="image-20260405172414727" style="zoom:67%;" />

>Reliability. Our basic approach will be to break the arrays into reliability groups, with each group having extra "check" disks containing redundant information. When a disk fails we assume that within a short time the failed disk will be replaced and the information will be reconstructed on to the new disk using the redundant information. This  time is called the mean time to repair (MTTR). The MTTR can be reduced  if the system includes extra disks to act as "hot" standby spares; when a  disk fails, a replacement disk is switched in electronically. Periodically a  human operator replaces all failed disks. 
>
>Here are other terms that we use: 
>
>D = total number of disks with data (not including extra check disks);
>
>G = number of data disks in a group (not including extra check disks);
>
>C = number of check disks in a group; 
>
>n₍G₎ = D / G = number of groups;

我们的基本方法是：把整个磁盘阵列划分成若干个**可靠性分组**（reliability groups），每个分组中都增加若干个保存冗余信息的“**校验盘**”（check disks）。当某个磁盘失效时，我们假设它会在较短时间内被更换，然后利用冗余信息把丢失的数据**重建**到新磁盘上。这个修复所需的时间称为 **平均修复时间（MTTR, Mean Time To Repair）**。如果系统中还配有额外磁盘作为“**热备盘**”（hot standby spares），那么 MTTR 还可以进一步缩短；因为一旦某块磁盘故障，就可以立即通过电子切换，把备盘顶上来。之后再由人工定期把所有失效磁盘统一更换掉。

下面是文中要用到的几个符号：

**D** = 存放数据的磁盘总数（**不包括**额外的校验盘）；

**G** = 每个分组中数据盘的数量（**不包括**校验盘）；

**C** = 每个分组中校验盘的数量；

**n₍G₎ = D / G** = 分组总数。

```cpp
组：一组在逻辑上绑定在一起、共享校验盘的磁盘集合(不是strip或者stripe的概念).
比如一个RAID系统，总数据盘D=12,每个组放G=3块数据盘，每个组配C=1块校验盘。
分组数n(G)=12/3=4个组
每个组物理盘数=G+C=3+1=4块
全系统总物理盘数=（G+c）*n（G)=4*4=16块
校验盘总数=C*n(G)=4块
这些组在物理上是独立的：组1的校验盘只保护组1的数据，与组2无关。
```

>As mentioned above we make the same assumptions that disk  manufacturers make-that failures are exponential and independent. (An  earthquake or power surge is a situation where an array of disks might not  fail independently.) Since these reliability predictions will be very high,  we want to emphasize that the reliability is only of the the disk-head  assemblies with this failure model, and not the whole software and  electronic system. In addition, in our view the pace of technology means  extremely high MTTF are "overkill"-for, independent of expected lifetime,  users will replace obsolete disks. After all, how many people are still  using 20 year old disks?

如前所述，我们沿用了磁盘厂商常用的两个假设：1.磁盘失效服从**指数分布 **2.各个磁盘失效彼此**独立**。（例如地震、电源浪涌这类情况，就可能导致阵列中的多个磁盘**并非独立**地一起失效。）由于后面算出来的可靠性数字会很高，所以作者特别强调：这里讨论的可靠性只针对**磁盘-磁头组件**本身，在这种失效模型下成立；它**不代表整个软件系统和电子系统**的整体可靠性。此外，作者认为，技术更新速度很快，因此极其高的 MTTF 在某种意义上是“**过度设计**”；因为无论磁盘理论寿命多长，用户往往会在它真正坏掉之前，就因为设备过时而把它换掉。毕竟，还有多少人真的在继续使用 20 年前的磁盘呢？

```cpp
磁盘失效服从指数分布：磁盘在任意时刻t之后的下一个单位内失效的概率是恒定的，与它已经用了多久无关（即“无记忆性memoryless property”）。比如一块用了5年的磁盘，未来一年内失效的概率=1块新磁盘未来一年内失效的概率。
这便于数学分析RAID可靠性，但现实磁盘在早期和晚期都会偏离这个设定。
```



>对于“能修复一次单盘故障”的 RAID，其一般 MTTF 计算分两步进行。第一步，先计算**单个分组**的 MTTF：
>
>![image-20260405181653881](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405181653881.png)
>
>![image-20260405181707125](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405181707125.png)
>
>附录中给出了更正式的推导：在第一块坏盘修复完成之前，又发生第二次故障的概率为：
>
>![image-20260405182449203](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405182449203.png)
>
>![image-20260405182456843](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405182456843.png)
>
>附录中的正式推导，直觉上就是：假设已经发生了 X 次“第一次单盘故障”，那么在这些故障对应的修复时间窗口里，平均还会再发生多少次“第二块盘故障”。
>
>因为我们假设磁盘故障以均匀速率发生，所以对于 XXX 次第一故障，在其修复时间内发生第二故障的平均次数是：
>
>![image-20260405203241966](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405203241966.png)
>
>那么，对单次第一故障而言，平均第二故障次数就是：
>
>![image-20260405203300130](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405203300130.png)
>
>而“组内剩余磁盘的 MTTF”其实就是“单盘 MTTF 除以该组剩余正常磁盘数量”，于是就得到了上面的公式。
>
>把这些式子合在一起，可以得到：
>
>![image-20260405203400800](A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405203400800.png)
>

推导过程：

**计算能修复单盘故障的 RAID（如 RAID 5）的整体 MTTF（平均无故障时间）**

能修复单盘故障的 RAID，只有在**修复第一块坏盘的过程中，又坏了第二块盘**时，才会真正丢失数据。

所以整个推导就是回答一个问题：第一块盘坏了之后，在它被修好之前，同组里另一块盘坏掉的概率有多大？

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405221506802.png" alt="image-20260405221506802" style="zoom:67%;" />

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405221734753.png" alt="image-20260405221734753" style="zoom:67%;" />

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405221838786.png" alt="image-20260405221838786" style="zoom:67%;" />

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405221905945.png" alt="image-20260405221905945" style="zoom:67%;" />

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405221951682.png" alt="image-20260405221951682" style="zoom:67%;" />

结论：

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405222027299.png" alt="image-20260405222027299" style="zoom:67%;" />

>Since the formula is the same for each level, we make the abstract  numbers concrete using these parameters as appropriate: D=100 total data  disks, G=10 data disks per group, MTTFGlsk = 30,000 hours, MTTR = 1  hour, with the check disks per group C determined by the RAID level.

由于这个公式对各个 RAID 级别都适用，作者接下来用一组具体参数把抽象公式代入数值：

**D = 100**：总共有 100 块数据盘

**G = 10**：每组有 10 块数据盘

**MTTFDisk = 30,000 小时**：单块磁盘平均无故障时间

**MTTR = 1 小时**：平均修复时间

**C**：每组校验盘数量，由不同 RAID 级别决定。

例子：

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405222607852.png" alt="image-20260405222607852" style="zoom:67%;" />

>Reliability Overhead Cost. This is simply the extra check  disks, expressed as a percentage of the number of data disks D. As we shall  see below, the cost varies with RAID level from 100% down to 4%.

可靠性开销成本。所谓可靠性开销成本，就是为了容错额外增加的校验盘数量，相对于数据盘数D的百分比。后文会看到，这个开销会随着 RAID 级别不同而变化，从**100%** 一直到 **4%**。

>Useable Storage Capacity Percentage. Another way to  express this reliability overhead is in terms of the percentage of the total  capacity of data disks and check disks that can be used to store data.  Depending on the organization, this varies from a low of 50% to a high of  96%. 

可用存储容量百分比。表达这种可靠性开销的另一种方式，是看“数据盘 + 校验盘”的总容量中，有多少比例真正能用来存储用户数据。根据不同组织方式，这个比例最低可能只有 **50%**，最高则可达到 **96%**。

>Performance. Since supercomputer applications and  transaction-processing systems have different access patterns and rates, we  need different metrics to evaluate both. For supercomputers we count the  number of reads and writes per second for large blocks of data, with large  defined as getting at least one sector from each data disk in a group. During  large transfers all the disks in a group act as a single unit, each reading or  writing a portion of the large data block in parallel

性能。由于**超级计算机应用**和**事务处理系统**的访问模式与访问速率不同，我们需要使用不同的性能指标来评价它们。对于超级计算机应用，我们关心的是：对**大块数据**进行读写时，每秒能完成多少次读、写操作。这里“大块”被定义为：一次传输至少会从组内每个数据盘取到一个扇区。在大传输过程中，同一个分组里的所有磁盘会像一个整体那样工作，每块盘并行地读写这块大数据中的一部分。

>A better measure for transaction-processing systems is the number of  individual reads or writes per second. Since transaction-processing  systems (e.g., debits/credits) use a read-modify-write sequence of disk  accesses, we include that metric as well. Ideally during small transfers each  disk in a group can act independently, either reading or writing independent  information. In summary supercomputer applications need a high data rate  while transaction-processing need a high I/O rate.

而对于事务处理系统，更合适的指标是：每秒能够完成多少次**独立的小读写请求**。由于事务处理系统（例如借记/贷记操作）通常会执行一种“**读—修改—写**”的磁盘访问序列，所以作者也把 **read-modify-write（R-M-W）** 作为一个单独指标统计。理想情况下，在进行小数据传输时，同一组中的每块磁盘都应该可以**彼此独立地工作**，分别去读或写不同的数据。总之，超级计算机应用需要的是**高数据吞吐率**，而事务处理系统需要的是**高 I/O 次数率**。

```cpp
R-M-W序列：比如一个借记操作。从余额中扣100元，在磁盘层面会这样做：
Read:读取当前余额500元所在的磁盘块
Modify:在内存中将500改为400
write:将更新后的400写回磁盘

如果只想改一个小块数据，但这个小块数据关联校验信息。通常不能直接只写这个小块。而是要1.读出原数据2.根据新旧数据重新计算3.把更新后的数据和校验一起写回去。作者单独把read-modify-write拿出来，是因为它比单纯读/写更能反映事务处理负载。
```

>For both the large and small transfer calculations we assume the  minimum user request is a sector, that a sector is small relative to a track,  and that there is enough work to keep every device busy. Thus sector size  affects both disk storage efficiency and transfer size. Figure 2 shows the  ideal operation of large and small disk accesses in a RAID.
>
>(a) Single Large or "Grouped" Read (1 read spread over G disks)
>
>(b) Several Small or Individual Reads and Writes (G reads and/or writes spread over G disks)

在对大传输和小传输做性能计算时，作者统一做了三个假设：

1. 用户最小请求单位是一个**扇区**；
2. 一个扇区相对一个**磁道**来说很小；
3. 系统中有足够多的请求，可以让每个设备都始终处于忙碌状态。

因此，扇区大小既会影响磁盘的存储效率，也会影响一次传输的数据规模。图 2 展示了 RAID 中**大访问**和**小访问**的理想工作方式。

<img src="A Case for Redundant Arrays of Inexpensive Disks (RAID).assets/image-20260405231754874.png" alt="image-20260405231754874" style="zoom:67%;" />

在一个包含 **G 块磁盘** 的分组中，大传输与小传输的对比。

（a）单次大的、或称“分组式”的读取： 一次读请求被分散到 **G 块磁盘** 上共同完成。

（b）多个小的、或称“独立式”的读写： 共有 **G 个读写请求**，分别分布到 **G 块磁盘** 上并行执行。

```cpp
RAID 要同时面对两类负载
大块顺序传输：看吞吐量
小块随机访问：看IO次数次数
```

>The she performance metrics are then the number of reads, writes, and  read-modify-writes per second for both large (grouped) or small (individual)  transfers. Rather than give absolute numbers for each metric, we calculate  efficiency: the number of events per second for a RAID relative to the  corresponding events per second for a single disk. (This is Boral's I/O  bandwidth per gigabyte [Bora] 83] scaled to gigabytes per disk.) In this  paper we are after fundamental differences so we use simple, deterministic  throughput measures for our performance metric rather than latency.

因此，作者最终定义了**六个性能指标**：大读/大写/大的读改写/小读/小写/小的读改写。它们都以“每秒完成次数”来衡量。作者并没有直接给出这些指标的绝对值，而是计算一种**效率（efficiency）**：
 也就是“某种 RAID 每秒完成事件数”相对于“单块磁盘每秒完成同类事件数”的比值。本文关注的是不同 RAID 方案之间最根本的差异，所以性能指标采用了简单、确定的**吞吐率模型**，而不是延迟模型。

>Effective Performance Per Disk. The cost of disks can be a  large portion of the cost of a database system, so the I/O performance per  disk-factoring in the overhead of the check disks-suggests the  cost/performance of a system. This is the bottom line for a RAID.

在数据库系统中，磁盘成本往往占很大比例，因此，把校验盘带来的额外开销也考虑进去之后，**每块磁盘能提供多少 I/O 性能**，就能很好反映整个系统的**性价比**。这才是衡量 RAID 的**最终落脚点**。

```cpp
总结公式：
1.单盘越可靠，整个RAID越可靠（分子是MTTFdisk）
2.盘越多，RAID越不可靠（分母有总盘数相关项D+CnG）
3.组越大，风险越高（分母有G+C-1,组越大，在第一快盘坏掉的危险窗口，剩余盘越多，第二次故障机会越大）。
4.修的越快越安全（分母有MTTR。这就是为什么热备盘很重要，因为可以显著降低修复时间）。
```

