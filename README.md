### 背景说明
在 centos7 编译源码时，遇到报错：
```
/lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found`
```

### 解决方法
升级 libstdc++.so.6
```commandline
rm -rf /usr/lib64/libstdc++.so.6
ln -s /usr/lib64/libstdc++.so.6.0.25 /usr/lib64/libstdc++.so.6
```
备注：centos7 已停止维护，yum 源中的 libstdc++.so.6 也比较旧，无法通过 yum 升级

### libstdc++.so.6 文件说明
本仓库中同时有 x86_64 和 aarch64 两个版本的 libstdc++.so.6 文件，可直接下载使用（亲测可用）。

使用 file 命令可以查看 .so 文件的架构，如下所示：
```commandline
file x86_64/libstdc++.so.6.0.26 
x86_64/libstdc++.so.6.0.26: ELF 64-bit LSB shared object, x86-64, version 1 (GNU/Linux), dynamically linked, with debug_info, not stripped

file aarch64/libstdc++.so.6.0.25 
aarch64/libstdc++.so.6.0.25: ELF 64-bit LSB shared object, ARM aarch64, version 1 (GNU/Linux), dynamically linked, with debug_info, not stripped
```
