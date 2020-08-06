# 用“芯”探核——基于龙芯的Linux内核探索解析

《用“芯”探核》是一本基于龙芯平台，结合源代码来探索和解析Linux内核的书。

用“芯”探核，英文名叫Using Loongson to Expolore Kernel，简称ULEK。此处尽量不做广告，想买书的可上京东、天猫搜索。

### 勘误表：
1，第103页，表2-4，xhci_hcd_init()的功能描述中，EHCI应为XHCI。  --感谢刘世伟

2，第340页，Δvruntime = (Δruntime * NICE_0_LOAD * Curr->load.weight) >> 32，应为Δvruntime = (Δruntime * NICE_0_LOAD * Curr->load.inv_weight) >> 32。  --感谢刘立超

3，第220页，图4-14，页表项长度为64，所以左上角的31应为63，同时图中的VPN应为PFN。
 
