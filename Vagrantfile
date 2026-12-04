
    Vagrant.configure("2") do |config|
            
        # Web server 1

        config.vm.define "web1" do |web|

            web.vm.box = "ubuntu/jammy64"

            web.vm.hostname = "web1"

            web.vm.network "private_network", ip: "192.168.56.10"

            web.vm.provider "virtualbox" do |vb|
                    
                vb.memory = "1024"

                vb.cpus = 1
            end

        end

        # Web server 2

        config.vm.define "web2" do |web|

            web.vm.box = "ubuntu/jammy64"

            web.vm.hostname = "web2"

            web.vm.network "private_network", ip: "192.168.56.11"

            web.vm.provider "virtualbox" do |vb|

                vb.memory = "1024"

                vb.cpus = 1
            
            end
            
        end


    # Load balancer

    config.vm.define "lb" do |lb|

        lb.vm.box = "ubuntu/jammy64"

        lb.vm.hostname = "loadbalancer"

        lb.vm.network "private_network", ip: "192.168.56.20"

        lb.vm.network "forwarded_port", guest: 80, host: 8080

        lb.vm.provider "virtualbox" do |vb|

            vb.memory = "512"

            vb.cpus = 1
                
        end

    end

end

