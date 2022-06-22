### Statically linked tools
* Ubuntu includes `busybox-static` which can be copied from `/bin/ls`. Running `busybox sh` gives a shell.

* [statically linked binaries (tcpdump, etc.) - yunchin](https://github.com/yunchih/static-binaries) and [here - andrew-d](https://github.com/andrew-d/static-binaries/tree/master/binaries/linux/x86_64)

* [statically linked vim](https://github.com/dtschan/vim-static/releases)

* [statically linked curl](https://github.com/dtschan/curl-static/releases)

* [statically linked kafkacat](https://github.com/jjlin/kafkacat/releases) and [kafkacat here](https://github.com/jcaesar/kafkacat-static/releases) - may also look into [kafcat](https://github.com/qiujiangkun/kafcat) which is a rust implementation.

* [statically linked python27, nmap, ncat](https://github.com/andrew-d/static-binaries/tree/master/binaries/linux/x86_64)
### Internals

* [Dynamic linking implementation](https://blog.stephenmarz.com/2020/06/22/dynamic-linking/)

* [iptables tutorial](http://homes.di.unimi.it/sisop/qemu/iptables-tutorial.pdf) -- very long

* [Darch development environments based on docker images](https://godarch.com/)

* [Linux kernel insides](https://github.com/0xAX/linux-insides) or [here](https://0xax.gitbooks.io/linux-insides/content/index.html)

* [Linux Kernel Teaching](https://linux-kernel-labs.github.io/refs/heads/master/index.html)

* [futex](https://eli.thegreenplace.net/2018/basics-of-futexes/)

* [The EFI boot process](http://jdebp.eu./FGA/efi-boot-process.html)

* [Implement an OS over KVM](https://david942j.blogspot.com/2018/10/note-learning-kvm-implement-your-own.html)

* [[LVM]]

### Monitoring network traffic

    strace -p $PID -f -e trace=network -s 10000


Or [create a whole separate network for the process](https://askubuntu.com/questions/11709/how-can-i-capture-network-traffic-of-a-single-process)

(A C implementation is [here](https://github.com/jonasdn/nsntrace) and another option is [Tracedump](http://mutrics.iitis.pl/tracedump))

* Create test network

    ip netns add test

* Create a pair of virtual network interfaces `veth-a` and `veth-b`

    ip link add veth-a type veth peer name veth-b

* Change active namespace of `veth-a` interface

    ip link set veth-a netns test


* Configure the IP address of the virtual interfaces

    ip netns exec test ifconfig veth-a up 192.168.163.1 netmask 255.255.255.0
    ifconfig veth-b up 192.168.163.254 netmask 255.255.255.0

* configure the routing in the test namespace:

    ip netns exec test route add default gw 192.168.163.254 dev veth-a

* activate `ip_forward` and establish a NAT rule to forward the traffic coming in from the namespace you created (you have to adjust the network interface and SNAT ip address):

    echo 1 > /proc/sys/net/ipv4/ip_forward
    iptables -t nat -A POSTROUTING -s 192.168.163.0/24 -o <your internet interface, e.g. eth0> -j SNAT --to-source <your ip address>

  (You can also use the MASQUERADE rule if you prefer)
  finally, you can run the process you want to analyze in the new namespace, and wireshark too:

    ip netns exec test thebinarytotest
    ip netns exec test wireshark

  You'll have to monitor the veth-a interface.

### Enable USB for all users

    sudo chmod -R a+w /dev/bus/usb/

* [How to create UDEV rules for USB devices](http://weininger.net/how-to-write-udev-rules-for-usb-devices.html). Added the following to /etc/udev/rules.d/51-android.rules in order to support Tensera's Nexus 5x:

    # adb rules for Tensera's Nexus5x
    SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", ATTR{idProduct}=="4ee7", MODE="0600", OWNER="nimrody"


### Performance monitoring

* [perf tools](https://github.com/brendangregg/perf-tools)

* [eBPF tools](http://www.brendangregg.com/ebpf.html)

* [ebpftrace](https://www.joyfulbikeshedding.com/blog/2019-01-31-full-system-dynamic-tracing-on-linux-using-ebpf-and-bpftrace.html)

* [Sysdig - the art of writing ebpf programs](https://sysdig.com/blog/the-art-of-writing-ebpf-programs-a-primer/)

* [LWN article about ebpf](https://lwn.net/Articles/740157/)

* [Ply for tracing instead of writing ebpf](https://github.com/wkz/ply)

### Supervisor tools

* [runit rpm build](https://github.com/imeyer/runit-rpm/blob/master/runsvdir-start.service)
and [here](http://smarden.org/runit/)

* [s6 rpm build](https://github.com/droyo/rpmbuild/tree/master/SPECS)
and [here](http://skarnet.org/software/s6/why.html)


### Useful Linux software

* [Ranger terminal file manager](http://ranger.nongnu.org/)

* Show which process is using the port: `sudo netstat -tupln`


* [Linux insides book](https://0xax.gitbooks.io/linux-insides/content/index.html)

* Show list of "zombie" files (opened but not linked to any directory. will be removed when the process exists)

    lsof -a +L1 /dev/dir  |grep deleted


* reredirect - can be used to redirect the output and stderr of a running process (`https://github.com/jerome-pouiller/reredirect/`)

    ../temp/reredirect  -N -m nohup.out   21205

  The `-N` switch means do not keep the previous file descriptors alive (otherwise keeps old files open)
  The `-m` means point both stderr and stdout to this file


* [[SSH]]

* [[SystemD]]


* [How to make a rootkit](https://d0hnuts.com/2016/12/21/basics-of-making-a-rootkit-from-syscall-to-hook/) and [here](https://github.com/mncoppola/suterusu) and [here](https://github.com/matthewaveryusa/whitekit/)


* [[BPF]]

* [Stefan Hajnoczi  - Kernel development using QEMU](https://vmsplice.net/~stefan/stefanha-kernel-recipes-2015.pdf)

### Applications

* [flameshot - screenshot capture and edit](https://github.com/flameshot-org/flameshot/)