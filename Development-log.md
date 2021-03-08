
## [[Date:   Thu Jul 9 19:30:09 2020 +0800](https://github.com/RSPwFPGAs/virtio-fpga/commit/33fc5ae00d750905d00c144d10805803f1ca7ec7#diff-d72af9cd33d2fbadddb8340bc776f5b2R545)] Passed initialization of Virtio-PCI. Can be recognized as a Virtio-Net device.

## [[Date:   Thu Jul 16 22:31:31 2020 +0800](https://github.com/RSPwFPGAs/virtio-fpga/commit/ae9c9f6432552a9dfb7a19a32f46fa6ca7caaf93)] Passed initialization of Virtio-Net. Can be recognized as an Ethernet device.

![Dmesg and Ifconfig](https://github.com/RSPwFPGAs/virtio-fpga/blob/master/doc/pic/Qemu%20dmesg%20_%20initialization%20success.png)

![IO trace from Qemu. virtio_fpga and virtio-net-pci.](https://github.com/RSPwFPGAs/virtio-fpga/blob/master/doc/pic/Qemu%20IO%20trace%20_%20initialization%20success.png)

## [[Date:   Wed Jul 29 22:04:49 2020 +0800](https://github.com/RSPwFPGAs/virtio-fpga/commit/85e1d6045c641687f3e0297c41bb9583c479c16b)] Added 32bit DMA transaction to read VirtQueues. Passed ifconfig up/down, ping, ixy-pktgen.

## [[Date:   Mon Mar 8 23:06:36 2021 +0800](https://github.com/RSPwFPGAs/virtio-fpga/commit/73f729bf8046ec7d5f700de0c7138368c6940a74)] Updated processing of controlq, transmitq, receiveq. Get same number and same length of packets with L1 loopback.