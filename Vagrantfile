
Vagrant.configure("2") do |config|
   config.vm.box = "ubuntu/jammy64"
   config.vm.synced_folder "src/", "/app"
   config.vm.boot_timeout = 600
   config.vm.provider "virtualbox" do |vb|
         vb.gui = false
   end
   config.vm.provision "shell", inline: <<-SHELL
      apt-get update
      chmod +x /app/scripts/install_docker.sh
      bash /app/scripts/install_docker.sh
    SHELL

   config.vm.define "manager" do |manager|
      manager.vm.hostname="manager"
      manager.vm.network "private_network", ip: "192.168.56.10"
      manager.vm.provision "shell", inline: <<-SHELL
         docker swarm init --advertise-addr "192.168.56.10"
         docker swarm join-token worker > /vagrant/swarm_worker.txt
      SHELL
       manager.vm.provider "virtualbox" do |vb|
         vb.name = "manager"
      end

   end
   config.vm.define "worker" do |worker|
      worker.vm.hostname="worker"
      worker.vm.network "private_network", ip: "192.168.56.11"
      worker.vm.provision "shell", inline: <<-SHELL
         bash /vagrant/swarm_worker.txt
      SHELL
       worker.vm.provider "virtualbox" do |vb|
         vb.name = "worker"
      end

   end
   config.vm.define "worker1" do |worker1|
      worker1.vm.hostname="worker1"
      worker1.vm.network "private_network", ip: "192.168.56.12"
      worker1.vm.provision "shell", inline: <<-SHELL
         bash /vagrant/swarm_worker.txt
      SHELL
      worker1.vm.provider "virtualbox" do |vb|
         vb.name = "worker1"
      end
   end       

end