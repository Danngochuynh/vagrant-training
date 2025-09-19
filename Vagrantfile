# -*- mode: ruby -*-
# vi: set ft=ruby :

# Vagrant configuration file
Vagrant.configure("2") do |config|
  # ------------------------------------------------------
  # 1. Box cấu hình
  # ------------------------------------------------------
  config.vm.box = "ubuntu/focal64"             # Ubuntu 20.04
  config.vm.box_version = "20240821.0.1"       # Phiên bản ổn định

  # ------------------------------------------------------
  # 2. Network
  # ------------------------------------------------------
  # Private network: truy cập qua IP nội bộ
  config.vm.network "private_network", ip: "192.168.33.10"

  # Public network: giống như máy thật trong LAN (có thể tắt nếu không cần)
  #config.vm.network "public_network"

  # ------------------------------------------------------
  # 3. Shared folders
  # ------------------------------------------------------
  # Thư mục sources ở host map vào /vagrant trong VM
  config.vm.synced_folder "./sources", "/vagrant"

  # Nếu muốn chạy PHP code từ repo php-training trong VM:
  # config.vm.synced_folder "../php-training", "/var/www/html"

  # ------------------------------------------------------
  # 4. Provider settings (VirtualBox)
  # ------------------------------------------------------
  config.vm.provider "virtualbox" do |vb|
    vb.gui = true          # Hiện GUI khi boot (có thể để false cho nhanh)
    vb.memory = "4096"     # RAM 4GB
    vb.cpus = 2            # CPU 2 core
  end

  # ------------------------------------------------------
  # 5. Provision script (cài đặt phần mềm trong VM)
  # ------------------------------------------------------
  config.vm.provision "shell", inline: <<-SHELL
    # Cập nhật package list
    sudo apt-get update -y

    # Cài Apache
    sudo apt-get install -y apache2

    # Cài Docker & Docker Compose
    sudo apt-get install -y docker.io docker-compose
    sudo usermod -aG docker vagrant

    # Cài Make
    sudo apt-get install -y make

    # Cài Git
    sudo apt-get install -y git

    # Cài net-tools (ifconfig, netstat...)
    sudo apt-get install -y net-tools

    echo "=== Provisioning completed ==="
  SHELL

  # ------------------------------------------------------
  # 6. Boot timeout
  # ------------------------------------------------------
  config.vm.boot_timeout = 600
end
