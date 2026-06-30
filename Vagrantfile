# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Common SSH settings
  config.ssh.insert_key = true
  config.ssh.forward_agent = true
  config.vm.boot_timeout = 600

  # Define nodes with mixed OS - Ubuntu 22.04 and AlmaLinux 9
  nodes = {
    "node1" => { 
      ip: "192.168.56.10", 
      bridged_ip: "192.168.1.50", 
      cpu: 2, 
      mem: 2048,
      os: "ubuntu",
      role: "control"
    },
    "node2" => { 
      ip: "192.168.56.11", 
      bridged_ip: "192.168.1.51", 
      cpu: 1, 
      mem: 2048,
      os: "almalinux",  # Changed from rocky to almalinux
      role: "webserver"
    },
    "node3" => { 
      ip: "192.168.56.12", 
      bridged_ip: "192.168.1.52", 
      cpu: 1, 
      mem: 2048,
      os: "ubuntu",
      role: "webserver"
    },
    "node4" => { 
      ip: "192.168.56.13", 
      bridged_ip: "192.168.1.53", 
      cpu: 1, 
      mem: 2048,
      os: "almalinux",  # Changed from rocky to almalinux
      role: "database"
    },
    "node5" => { 
      ip: "192.168.56.14", 
      bridged_ip: "192.168.1.54", 
      cpu: 1, 
      mem: 2048,
      os: "ubuntu",
      role: "database"
    }
  }

  nodes.each do |name, cfg|
    config.vm.define name do |node|
      
      # === OS SELECTION ===
      if cfg[:os] == "ubuntu"
        node.vm.box = "ubuntu/jammy64"  # Ubuntu 22.04 LTS - Python 3.10 included!
        
        # Ubuntu-specific provisioning
        node.vm.provision "shell", inline: <<-SHELL
          # Update system
          sudo apt-get update
          sudo apt-get install -y apt-transport-https ca-certificates curl \
            software-properties-common gnupg2 jq vim net-tools telnet \
            dnsutils tree htop ncdu git wget python3 python3-pip python3-apt
            
          # Python 3.10 is already installed by default!
          python3 --version
          
          # SSH setup
          sudo sed -i 's/PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
          echo 'vagrant:vagrant' | sudo chpasswd
          sudo systemctl restart ssh
          
          # Create ansible user
          sudo useradd -m -s /bin/bash ansible 2>/dev/null || true
          echo 'ansible:ansible' | sudo chpasswd
          sudo usermod -aG sudo ansible
          echo 'ansible ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ansible
          
          # Setup SSH for ansible user
          sudo mkdir -p /home/ansible/.ssh
          sudo chmod 700 /home/ansible/.ssh
          sudo ssh-keygen -t rsa -b 4096 -f /home/ansible/.ssh/id_rsa -N "" -q
          sudo cat /home/ansible/.ssh/id_rsa.pub | sudo tee /home/ansible/.ssh/authorized_keys
          sudo chmod 600 /home/ansible/.ssh/authorized_keys
          sudo chown -R ansible:ansible /home/ansible/.ssh
          
          # Set hostname
          sudo hostnamectl set-hostname #{name}
          echo "127.0.1.1 #{name}" | sudo tee -a /etc/hosts
          
          # Role-specific packages
          if [ "#{cfg[:role]}" = "control" ]; then
            sudo apt-get install -y nginx docker.io docker-compose
            sudo systemctl enable docker
            sudo systemctl start docker
            sudo usermod -aG docker vagrant
            sudo usermod -aG docker ansible
          elif [ "#{cfg[:role]}" = "database" ]; then
            sudo apt-get install -y postgresql
            sudo systemctl enable postgresql
            sudo systemctl start postgresql
          elif [ "#{cfg[:role]}" = "webserver" ]; then
            sudo apt-get install -y nginx
            sudo systemctl enable nginx
            sudo systemctl start nginx
          fi
          
          # Chmod any scripts if they exist
          if ls /home/vagrant/*.sh 1> /dev/null 2>&1; then
            sudo chmod +x /home/vagrant/*.sh
          fi
        SHELL
        
      else  # AlmaLinux 9 (RHEL family)
        node.vm.box = "almalinux/9"  # AlmaLinux 9 - Python 3.9 included!
        
        # AlmaLinux-specific provisioning
        node.vm.provision "shell", inline: <<-SHELL
          # Update system
          sudo dnf update -y
          sudo dnf install -y epel-release
          sudo dnf install -y python3 python3-pip net-tools curl wget vim git \
            tree htop ncdu telnet dnsutils jq
          
          # Python 3.9 is already installed by default!
          python3 --version
          
          # Enable CRB (CodeReady Builder)
          sudo dnf config-manager --set-enabled crb 2>/dev/null || true
          
          # SSH setup
          sudo sed -i 's/^PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config
          sudo sed -i 's/^#PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config
          echo 'vagrant:vagrant' | sudo chpasswd
          sudo systemctl restart sshd
          
          # Create ansible user
          sudo useradd -m -s /bin/bash ansible 2>/dev/null || true
          echo 'ansible:ansible' | sudo chpasswd
          sudo usermod -aG wheel ansible
          echo 'ansible ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ansible
          
          # Setup SSH for ansible user
          sudo mkdir -p /home/ansible/.ssh
          sudo chmod 700 /home/ansible/.ssh
          sudo ssh-keygen -t rsa -b 4096 -f /home/ansible/.ssh/id_rsa -N "" -q
          sudo cat /home/ansible/.ssh/id_rsa.pub | sudo tee /home/ansible/.ssh/authorized_keys
          sudo chmod 600 /home/ansible/.ssh/authorized_keys
          sudo chown -R ansible:ansible /home/ansible/.ssh
          
          # Set hostname
          sudo hostnamectl set-hostname #{name}
          echo "127.0.1.1 #{name}" | sudo tee -a /etc/hosts
          
          # Disable firewall for testing
          sudo systemctl stop firewalld
          sudo systemctl disable firewalld
          
          # Role-specific packages
          if [ "#{cfg[:role]}" = "control" ]; then
            sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
            sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
            sudo systemctl enable docker
            sudo systemctl start docker
            sudo usermod -aG docker vagrant
            sudo usermod -aG docker ansible
          elif [ "#{cfg[:role]}" = "database" ]; then
            sudo dnf install -y postgresql-server postgresql-contrib
            sudo postgresql-setup --initdb || true
            sudo systemctl enable postgresql
            sudo systemctl start postgresql
          elif [ "#{cfg[:role]}" = "webserver" ]; then
            sudo dnf install -y nginx
            sudo systemctl enable nginx
            sudo systemctl start nginx
          fi
          
          # Chmod any scripts if they exist
          if ls /home/vagrant/*.sh 1> /dev/null 2>&1; then
            sudo chmod +x /home/vagrant/*.sh
          fi
        SHELL
      end

      # === NETWORKS ===
      # Host-only network
      node.vm.network "private_network",
        ip: cfg[:ip],
        virtualbox__promiscuous_mode: "allow-all"

      # Bridged network
      node.vm.network "public_network",
        ip: cfg[:bridged_ip],
        bridge: "wlp0s20f3"  # Change this to your interface if needed

      # === VIRTUALBOX SETTINGS ===
      node.vm.provider "virtualbox" do |vb|
        vb.memory = cfg[:mem]
        vb.cpus = cfg[:cpu]
        vb.name = name
        vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
        vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
        vb.customize ["modifyvm", :id, "--graphicscontroller", "vmsvga"]
        vb.customize ["modifyvm", :id, "--audio", "none"]
      end

      # === SYNCED FOLDER ===
      node.vm.synced_folder ".", "/vagrant", disabled: false
    end
  end

  # === FINAL PROVISIONING MESSAGE ===
  config.vm.provision "shell", inline: <<-SHELL
    echo "============================================================"
    echo "🚀 ANSIBLE LAB READY WITH MODERN OS!"
    echo "============================================================"
    echo ""
    echo "📦 OS Distribution:"
    echo "  Ubuntu 22.04 LTS (Python 3.10): node1, node3, node5"
    echo "  AlmaLinux 9 (Python 3.9): node2, node4"
    echo ""
    echo "🌐 IP Addresses:"
    echo "  node1: 192.168.56.10 (host-only) | 192.168.1.50 (bridged) - Control"
    echo "  node2: 192.168.56.11 (host-only) | 192.168.1.51 (bridged) - Web"
    echo "  node3: 192.168.56.12 (host-only) | 192.168.1.52 (bridged) - Web"
    echo "  node4: 192.168.56.13 (host-only) | 192.168.1.53 (bridged) - Database"
    echo "  node5: 192.168.56.14 (host-only) | 192.168.1.54 (bridged) - Database"
    echo ""
    echo "🔑 SSH Credentials:"
    echo "  User: vagrant / ansible"
    echo "  Pass: vagrant / ansible"
    echo ""
    echo "📝 Quick Commands:"
    echo "  vagrant ssh node1"
    echo "  ansible all -m ping"
    echo "============================================================"
  SHELL
end