Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.hostname = "nextops-vm"
  config.vm.network "private_network", ip: "192.168.56.10"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end

  # Set VM_PASSWORD on your machine before the first "vagrant up"
  config.vm.provision "shell", env: { "VM_PASSWORD" => ENV["VM_PASSWORD"].to_s }, inline: <<-'SHELL'
    set -e
    : "${VM_PASSWORD:?Set VM_PASSWORD before running vagrant up}"
    apt-get update
    apt-get install -y nginx
    id azureuser >/dev/null 2>&1 || useradd -m -s /bin/bash azureuser
    echo "azureuser:$VM_PASSWORD" | chpasswd
    usermod -aG sudo azureuser
    echo 'PasswordAuthentication yes' > /etc/ssh/sshd_config.d/00-password.conf
    systemctl restart ssh
    chown -R azureuser:www-data /var/www/html
    chmod -R 775 /var/www/html
    chmod g+s /var/www/html
    sed -i 's|try_files $uri $uri/ =404;|try_files $uri $uri/ /index.html;|' /etc/nginx/sites-available/default
    nginx -t
    systemctl reload nginx
  SHELL
end
