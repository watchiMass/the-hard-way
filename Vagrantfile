Vagrant.configure("2") do |config|
  config.vm.box = "generic/ubuntu2204"

  machines = {
    "server" => "192.168.56.10",
    "node-0" => "192.168.56.11",
    "node-1" => "192.168.56.12"
  }

  machines.each do |name, ip|
    config.vm.define name do |machine|
      machine.vm.hostname = name
      machine.vm.network "private_network", ip: ip

      machine.vm.provider "libvirt" do |libvirt|
        libvirt.cpus = 1
        libvirt.memory = 2048
        libvirt.machine_virtual_size = 20
      end
    end
  end
end
