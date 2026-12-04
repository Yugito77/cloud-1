Vagrant.configure("2") do |config|
    config.vm.box      = "bento/ubuntu-22.04"     # Ubuntu 22.04, comme sur Azure
    config.vm.hostname = "cloud1-test"
    config.vm.network "private_network", ip: "192.168.56.10"   # IP fixe pour Ansible
  
    config.vm.provider "virtualbox" do |vb|
      vb.memory = 1024      # 1 Go, comme une petite VM Azure
      vb.cpus   = 1
      vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]   # utilise le DNS de ton PC
    end
  
    # Ajoute ta clé SSH publique, comme le fait Azure à la création d'une VM
    config.vm.provision "file",  source: "~/.ssh/id_ed25519.pub", destination: "/tmp/host_key.pub"
    config.vm.provision "shell", inline: "cat /tmp/host_key.pub >> /home/vagrant/.ssh/authorized_keys"
    config.vm.provision "shell", inline: "rm -f /etc/resolv.conf && echo 'nameserver 10.0.2.3' > /etc/resolv.conf"
  end
