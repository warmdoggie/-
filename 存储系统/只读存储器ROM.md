
![Alt text](image-5.png)
![Alt text](image-6.png)

# 计算机内各种ROM

![Alt text](image-7.png)

- 主板上的**BIOS芯片（ROM）**中的**自举装入程序**，引导装入操作系统（开机）：
    
    主存（RAM）断电后丢失数据，重新开机要把**辅存中存储的操作系统中的数据传输到主存**，这个过程通过CPU执行自举装入程序，通过这个程序的指引，CPU完成开机

- **注意**：虽然BIOS集成在主板上，但**逻辑上看作主存的一部分**
- 主存：内存条RAM 和 BIOS（ROM）
- 二者统一编址 rom编址结束  1024 ram接着结束的地址继续编1025。。

![Alt text](image-8.png)