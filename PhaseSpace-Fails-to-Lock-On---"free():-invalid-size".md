## Question:
**I need to set up a new Raspberry Pi, but after following your instructions, some experiments result in the PhaseSpace system not locking on. Further investigation has shown the .elf is error-ing out with the warning "free(): invalid size".**

## Answer:
_* Upon initial setup, Raspberry Pi OS creates two partitions. These partitions are small and do not have enough space to run large diagrams. The solution is to open the command line and type:_

<img width="330" alt="image" src="https://user-images.githubusercontent.com/68435427/173256470-d28ed95c-7f8c-4c41-a534-2459ef7057b0.png">

_Select "Advanced Options":_

<img width="331" alt="image" src="https://user-images.githubusercontent.com/68435427/173256483-3f9f7969-fafc-4b8b-b455-766137735562.png">

_then "Expand Filesystem":_

<img width="331" alt="image" src="https://user-images.githubusercontent.com/68435427/173256495-61b5f4c6-062d-4aa1-a9a9-7eaa4a3719fd.png">

_Reboot the Pi, and the problem should be resolved._