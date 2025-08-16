
## AWS Bağlamında Virtualization

- AWS üzerinde sanallaştırma VM veya Docker ile sağlanabilir.
- VM hardware (donanım) düzeyinde sanallaştırmadır, Docker ise uygulama, işlem (process) düzeyinde sanallaştırmadır.


### AWS VM

- Infrastructure -> Host OS -> HyperVisor -> Multiple OS at the same time -> On every OS applications run.

### AWS Docker

- Infrastructure -> Host OS (EC2 Instance) -> Docker Deamon (Engine) -> Multiple containers at the same time -> Every application runs inside docker container


