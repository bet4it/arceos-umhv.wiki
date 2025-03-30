[axvisor](https://github.com/arceos-hypervisor/axvisor)
- [总体改动](https://github.com/arceos-hypervisor/axvisor/compare/master...bet4it:arceos-umhv:dev)
- [支持指定paging_handler](https://github.com/arceos-hypervisor/axvisor/commit/533d5ad906b9de29ed52fc81b35e76961bde631e)

[axvm](https://github.com/arceos-hypervisor/axvm)
- [总体改动](https://github.com/arceos-hypervisor/axvm/compare/master...bet4it:axvm:dev)

[page_table_multiarch](https://github.com/bet4it/page_table_multiarch)
- [支持从指定页表地址生成`PageTable64`](https://github.com/bet4it/page_table_multiarch/commit/7126dbdaeb577a7755b796f8341154397f29f17c)

[axaddrspace](https://github.com/bet4it/axaddrspace)
- [支持从指定页表地址生成`AddrSpace`](https://github.com/bet4it/axaddrspace/commit/d9c7aa23ca65e49d2ff8af7b714c55757ebfc23f)

[axvcpu](https://github.com/bet4it/axvcpu)
- [添加`get_gpr`、`get_pc`、`set_pc`接口](https://github.com/bet4it/axvcpu/commit/6015ee6412b25567529a706114197265eb61f357)
- [添加获取页表地址的函数](https://github.com/bet4it/axvcpu/commit/9265e6e3c4d17158df7fb79167625691a00b4d05)

[x86_vcpu](https://github.com/bet4it/x86_vcpu)
- [添加`get_gpr`、`get_pc`、`set_pc`接口](https://github.com/bet4it/x86_vcpu/commit/773febf525878628fc0ba930722aa15abfd217d1)

[arm_vcpu](https://github.com/bet4it/arm_vcpu)
- [添加`get_gpr`、`get_pc`、`set_pc`接口](https://github.com/bet4it/arm_vcpu/commit/6437184d1a0a2bbb5733534a2747cd79aecb6863)

[riscv_vcpu](https://github.com/bet4it/riscv_vcpu)
- [添加`get_gpr`、`get_pc`、`set_pc`接口](https://github.com/bet4it/riscv_vcpu/commit/e79349d11c62f7c7eeed9770dcbb7568d3fa3a7c)
- [断点导致的中断传递给hypervisor](https://github.com/bet4it/riscv_vcpu/commit/b6f4fc38bb430d56bd363898d56cb868e9841915)
- [支持获取页表](https://github.com/bet4it/riscv_vcpu/commit/5885cde48c4a03c193f014c2a455d6f152601dbd)

[axvmconfig](https://github.com/arceos-hypervisor/axvmconfig)
- [添加`gdb_port`字段](https://github.com/arceos-hypervisor/axvmconfig/commit/d1650ee81873ee6b98874251b8b3582e014e36af)
