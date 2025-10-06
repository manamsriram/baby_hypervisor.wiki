# Baby Hypervisor

## Overview

Baby Hypervisor is a lightweight, educational hypervisor implementation designed to demonstrate core virtualization concepts. Built for learning and experimentation, it provides a simplified yet functional virtualization platform that showcases how modern hypervisors manage virtual machines.

This project serves as an excellent starting point for anyone interested in understanding virtualization technology, operating system internals, and low-level system programming.

## Features

### Multiple VM Support
- Run multiple virtual machines concurrently
- Independent memory spaces for each VM
- Isolated execution environments
- Efficient resource allocation and scheduling

### Snapshotting
- Save VM state at any point in time
- Restore VMs to previous states
- Useful for debugging and testing scenarios
- Minimal overhead snapshot implementation

### Instruction Set
- Custom instruction set for VM operations
- Support for basic arithmetic and logical operations
- Memory access instructions
- Control flow management
- I/O operations

### Roadmap: Live Migration
- **Planned Feature**: Live migration of running VMs between hosts
- Zero-downtime VM transfers
- Network-aware migration protocols
- State synchronization mechanisms

## How to Compile and Run

### Prerequisites
- GCC or compatible C compiler
- Make build system
- Linux-based operating system (recommended)

### Compilation

```bash
# Clone the repository
git clone https://github.com/manamsriram/baby_hypervisor.git
cd baby_hypervisor

# Build the project
make
```

### Running the Hypervisor

#### Cold Start
Start a new VM from scratch:

```bash
./baby_hypervisor --cold-start --vm-config vm1.conf
```

#### Warm Start
Restore a VM from a saved snapshot:

```bash
./baby_hypervisor --warm-start --snapshot vm1_snapshot.snap
```

#### Running Multiple VMs
Launch multiple virtual machines simultaneously:

```bash
# Terminal 1: Start first VM
./baby_hypervisor --cold-start --vm-config vm1.conf --vm-id 1

# Terminal 2: Start second VM
./baby_hypervisor --cold-start --vm-config vm2.conf --vm-id 2

# Terminal 3: Start third VM
./baby_hypervisor --cold-start --vm-config vm3.conf --vm-id 3
```

Or use the batch launcher:

```bash
./baby_hypervisor --batch --vm-configs vm1.conf,vm2.conf,vm3.conf
```

### Configuration Files

Example VM configuration (`vm1.conf`):

```ini
[vm]
name = VM1
memory_size = 512M
vcpus = 2
disk_image = vm1.img
network = nat

[snapshot]
enabled = true
interval = 300
```

## Example Usage

### Basic VM Creation and Execution

```bash
# Create a VM configuration
cat > example_vm.conf << EOF
[vm]
name = ExampleVM
memory_size = 256M
vcpus = 1
disk_image = example.img
EOF

# Run the VM
./baby_hypervisor --cold-start --vm-config example_vm.conf
```

### Taking Snapshots

```bash
# Run VM with snapshot support
./baby_hypervisor --cold-start --vm-config vm1.conf --enable-snapshots

# Take a snapshot (from hypervisor console)
snapshot create vm1_checkpoint1

# List snapshots
snapshot list

# Restore from snapshot
snapshot restore vm1_checkpoint1
```

### Monitoring VMs

```bash
# View running VMs
./baby_hypervisor --list-vms

# Monitor VM statistics
./baby_hypervisor --monitor --vm-id 1

# View VM console output
./baby_hypervisor --console --vm-id 1
```

## Roadmap

### Current Features (v0.1)
- ✅ Basic VM creation and execution
- ✅ Multiple VM support
- ✅ Snapshotting capability
- ✅ Custom instruction set
- ✅ Memory management

### Upcoming Features (v0.2)
- 🔄 Live migration support
- 🔄 Enhanced networking capabilities
- 🔄 Improved snapshot compression
- 🔄 Web-based management interface

### Future Enhancements (v1.0+)
- 📋 GPU passthrough
- 📋 Advanced scheduling algorithms
- 📋 Container integration
- 📋 Distributed hypervisor clustering
- 📋 Security hardening features

## Architecture

Baby Hypervisor follows a modular architecture:

- **Core Engine**: Manages VM lifecycle and resource allocation
- **Memory Manager**: Handles virtual memory and page tables
- **CPU Emulator**: Executes guest instructions
- **Snapshot Manager**: Handles VM state persistence
- **Network Stack**: Provides virtual networking capabilities

## Performance Considerations

- Lightweight design minimizes overhead
- Optimized context switching between VMs
- Efficient memory management with lazy allocation
- Direct hardware access where possible

## Troubleshooting

### Common Issues

**VM fails to start**
```bash
# Check configuration file syntax
./baby_hypervisor --validate-config vm1.conf
```

**Memory allocation errors**
```bash
# Reduce memory_size in configuration
# Ensure sufficient system memory available
free -h
```

**Snapshot restoration fails**
```bash
# Verify snapshot file integrity
./baby_hypervisor --verify-snapshot vm1_snapshot.snap
```

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Support

### Getting Help

- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/manamsriram/baby_hypervisor/issues)
- **Discussions**: Join conversations in [GitHub Discussions](https://github.com/manamsriram/baby_hypervisor/discussions)
- **Documentation**: Check the [Wiki](https://github.com/manamsriram/baby_hypervisor/wiki) for detailed guides

### Contact

For questions or support:
- Open an issue on GitHub
- Check existing documentation and wiki pages
- Review closed issues for similar problems

### Community

Join our community of developers and enthusiasts:
- Star the repository to show support
- Watch for updates and new releases
- Share your use cases and implementations

## License

This project is open source. Please see the LICENSE file in the repository for details.

## Acknowledgments

Thanks to all contributors and the open source community for making this project possible.

---

**Ready to get started?** Clone the repository and launch your first VM today!