go也是建立在os的基础库之上的

```
[root@hostname bin]# ldd vastflow
	linux-vdso.so.1 =>  (0x00007ffd4519f000)
	libsc-secrypto.so => /usr/local/seccomponent/lib/libsc-secrypto.so (0x00007fcd062f2000)
	libpthread.so.0 => /lib64/libpthread.so.0 (0x00007fcd060d6000)
	libc.so.6 => /lib64/libc.so.6 (0x00007fcd05d16000)
	libdl.so.2 => /lib64/libdl.so.2 (0x00007fcd05b12000)
	libcrypto.so.1.1.1m.sc => /usr/local/seccomponent/lib/libcrypto.so.1.1.1m.sc (0x00007fcd05610000)
	libsc-kmc.so => /usr/local/seccomponent/lib/libsc-kmc.so (0x00007fcd053d6000)
	libsc-sdp.so => /usr/local/seccomponent/lib/libsc-sdp.so (0x00007fcd051bc000)
	libsc-securec.so => /usr/local/seccomponent/lib/libsc-securec.so (0x00007fcd04fa9000)
	libsc-common.so => /usr/local/seccomponent/lib/libsc-common.so (0x00007fcd04d9a000)
	libsc-kmsCallback.so => /usr/local/seccomponent/lib/libsc-kmsCallback.so (0x00007fcd04ac2000)
	/lib64/ld-linux-x86-64.so.2 (0x00007fcd07c57000)
	libm.so.6 => /lib64/libm.so.6 (0x00007fcd047c0000)
	libz.so.1 => /lib64/libz.so.1 (0x00007fcd045aa000)
	libssl.so.1.1.1m.sc => /usr/local/seccomponent/lib/libssl.so.1.1.1m.sc (0x00007fcd0430f000)
```
