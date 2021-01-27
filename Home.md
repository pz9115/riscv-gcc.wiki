Welcome to the riscv-gcc-zfinx wiki!

to compile gnu toolchains with zfinx, you should first set the configure in dir "riscv-gnu-toolchain" like:

```
for rv64:
./configure --prefix=/opt/rv64zfinx/ --with-arch=rv64gczfinx --with-abi=lp64 --with-multilib-generator="rv64gczfinx-lp64--"

for rv32:
./configure --prefix=/opt/rv32zfinx/ --with-arch=rv32gczfinx --with-abi=ilp32 --with-multilib-generator="rv32gczfinx-ilp32--"

for rv32e:
./configure --prefix=/opt/rv32emafdczfinx/ --with-arch=rv32eczfinx --with-abi=ilp32e --with-multilib-generator="rv32emafdczfinx-ilp32e--"
```

notice that zfinx only support with abi—— ilp32、ilp32e、lp64

this will set the cross compile with zfinx features,and then you can use make to generator the toolchain and use it.

