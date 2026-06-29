# RawStor

<p align="center">
  <img src="../rawstor_logo.jpg" alt="RawStor Logo" width="200" height="200">
</p>

> **Constructor for horizontally scalable storages.**

## 🚦Project status
Active "Work In Progress" - we already validated the concept and are working on a prototype. Goals:
- [X] First OST prototype
- [X] libRawStor extensive logic
- [X] QEMU VM successful start and operation
- [X] FIO backend implemented

## 🚀 Our Roadmap
- [View our roadmap](https://github.com/orgs/rawstor/projects/3)

## 🔤 Naming Convention
(Some terms are borrowed from Lustre; an attentive reader may notice some similarities):
- **\*\*T (example - OST) - *T*arget (shard)**
- **\*\*S (example - OSS) - *S*erver (node) with shards of this role**

Components (roles):
- Object storage target (**OST**)
  - directly responsible for storing data (parts of objects)
  - per disk/partition
  - does not handle redundancy
- Metadata storage target (**MDT**)
  - stores mapping "part of object->OST"
  - in the case of block storage, it is largely static, used mainly for initial allocation
- Management server (**MGS**) (optional)
  - entry point with basic information about SDS (lists of MDS/OSS and so on)
- Client library
  - a library implementing a basic client for SDS
  - higher-level "facades" should be built on top of it, such as the QEMU driver, S3 gateway, and so on
  - what distinguishes rawstor from other solutions is that the responsibility for redundancy and data preparation lies expicitly **on the client**
  - if service operations in SDS (such as recovering redundancy when a server/disk fails) are needed, such logic should be based on the client library with one difference being that it can be run in another mode closer to the data
## 🏗️ Core Components
### [RawStor OST](https://github.com/rawstor/rawstor_ost)
- first and initial example of OST server implementation
### [RawStor client library](https://github.com/rawstor/librawstor)
- first and initial example of client library implementation
### [RawStor documentation](https://github.com/rawstor/rawstor_docs)
- [Principal architecture](https://github.com/rawstor/rawstor_docs/blob/main/Architecture.md)
- [Protocol design](https://github.com/rawstor/rawstor_docs/blob/main/Protocol.md)
### Patched external tools:
#### [QEMU](https://github.com/rawstor/qemu)
- see `rawstor` branch
#### [FIO](https://github.com/rawstor/fio)
- see `rawstor` branch
