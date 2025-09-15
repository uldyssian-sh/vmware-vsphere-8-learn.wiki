# VMware vSphere 8 Learning Resources

Comprehensive learning materials and automation scripts for VMware vSphere 8.

## 🎓 Learning Path

### Foundation Level
1. **vSphere Architecture** - Core components and concepts
2. **ESXi Installation** - Hypervisor deployment
3. **vCenter Server** - Centralized management
4. **Virtual Machines** - Creation and management

### Intermediate Level
1. **Resource Management** - CPU, Memory, Storage allocation
2. **Networking** - vSwitches, port groups, VLANs
3. **Storage** - VMFS, NFS, vSAN basics
4. **High Availability** - HA, DRS, vMotion

### Advanced Level
1. **vSAN Configuration** - Hyper-converged infrastructure
2. **NSX Integration** - Software-defined networking
3. **Automation** - PowerCLI, REST APIs
4. **Troubleshooting** - Performance optimization

## 🛠️ Hands-on Labs

### Lab Environment Setup
```powershell
# Install PowerCLI
Install-Module -Name VMware.PowerCLI -Force

# Connect to vCenter
Connect-VIServer -Server vcenter.domain.com
```

### Practice Scenarios
- VM deployment automation
- Resource pool configuration
- Backup and recovery procedures
- Performance monitoring

## 📚 Official Documentation

### VMware vSphere 8 Documentation
- [vSphere 8.0 Documentation](https://docs.vmware.com/en/VMware-vSphere/8.0/)
- [ESXi Installation Guide](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-esxi-installation/)
- [vCenter Server Installation](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-vcenter-installation/)

### Administration Guides
- [vSphere Virtual Machine Administration](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-vm-administration/)
- [vSphere Resource Management](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-resource-management/)
- [vSphere Networking Guide](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-networking/)

### PowerCLI Resources
- [PowerCLI Documentation](https://developer.vmware.com/powercli)
- [PowerCLI Cmdlet Reference](https://developer.vmware.com/docs/powercli/latest/)
- [PowerCLI Community](https://communities.vmware.com/t5/VMware-PowerCLI/bd-p/2006)

## 🔧 Automation Scripts

### VM Management
```powershell
# Create new VM
New-VM -Name "TestVM" -ResourcePool "Production" -Datastore "DataStore1"

# Configure VM resources
Set-VM -VM "TestVM" -MemoryGB 8 -NumCpu 4
```

### Monitoring & Reporting
```powershell
# Get cluster resource usage
Get-Cluster | Get-Stat -Stat "cpu.usage.average"

# Generate VM inventory report
Get-VM | Select Name, PowerState, MemoryGB, NumCpu | Export-Csv "vm-inventory.csv"
```

## 🎯 Certification Paths

### VCP-DCV (vSphere 8)
- **Exam**: 2V0-21.23
- **Prerequisites**: VMware training course
- **Topics**: Installation, configuration, administration

### VCAP-DCV Design
- **Exam**: 3V0-21.23
- **Focus**: Advanced design and implementation
- **Lab-based**: Hands-on scenarios

## 🔗 Additional Resources

### Training Platforms
- [VMware Learning Platform](https://www.vmware.com/learning.html)
- [VMware Hands-on Labs](https://labs.hol.vmware.com/)
- [vSphere Central](https://vspherecentral.vmware.com/)

### Community Resources
- [VMware Technology Network](https://communities.vmware.com/)
- [vExpert Program](https://vexpert.vmware.com/)
- [VMware Code](https://code.vmware.com/)

## 🤝 Contributing

Share your learning experiences, scripts, and best practices:
1. Fork this repository
2. Add your contributions
3. Submit pull request

## 📄 License

Educational use - see LICENSE file for details.
