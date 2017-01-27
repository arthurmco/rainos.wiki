Syscalls, in every OS, are a form of communication between the kernel and usermode.

They usually receive parameters that tell the kernel what to do.

# Prototype and description

The syscalls have the following prototype:

```c
int syscall_function(int syscall_num, int p1, int p2,
    uint64_t p3, uintptr_t ptr);

```

- **syscall_num**: The system call number. The maximum syscall allowed is 255, but this can be changed in compile-time
- **p1** and **p2**: The syscall integer parameters (the bit-size of the architecture). Can be used to pass file descriptors, for example.
- **p3**: The syscall 64-bit integer parameter. Can be used to pass lenghts.
- **ptr**: The syscall pointer parameter. Can be used to pass a pointer to more data, usually a string or a struct.

# Syscalls

The syscalls are described here. For now, none of them are implemented.

## write()
Writes data to a descriptor
 - syscall_num: 1
 - p1: The descriptor number to write
 - p2: The write size.
 - p3: The write offset.
 - ptr: Pointer containing data to write.

## read()
Reads data from a descriptor

 - syscall_num: 2
 - p1: The descriptor number to read from
 - p2: The read size
 - p3: The read offset.
 - p4: Pointer to the memory address you want to put the data you read.

## ioctl()
Set/get device parameters.
The ioctl function prototype in kernel is 
```c
int ioctl(struct device*, uint32_t op, uint64_t* ret,
        uint32_t data1,  uint64_t data2);
```
These parameter names will be used

 - syscall_num: 3
 - p1: ioctl device descriptor.
 - p2: operation code
 - p3: data1
 - ptr: Pointer to a structure like this:

```c

struct {
    uint64_t ret;
    uint32_t data2;
};
```






