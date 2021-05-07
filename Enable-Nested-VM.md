This script will checks VM for nesting comatability and configures if not properly setup.

## Steps
* Copy this [script](https://github.com/MicrosoftDocs/Virtualization-Documentation/blob/master/hyperv-tools/Nested/Enable-NestedVm.ps1) and save as Enable-NestedVm.ps1 on your computer or download this [script](Enable-Nested-VM_files/Enable-NestedVm.ps1)
* Run PowerShell as Administrator
* Change the directory to the ps file located
* Run the commands below
```PowerShell
> Set-ExecutionPolicy Bypass
> .\Enable-NestedVm.ps1 <VM name>
```  
## Reference
* [RUN A NESTED VM ON KVM / QEMU VM IN HYPER-V](https://timothygruber.com/hyper-v-2/run-a-nested-vm-on-kvm-qemu-vm-in-hyper-v/)
