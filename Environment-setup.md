Laravel platform uses Homestead and vagrant almost identically to uscca.

**prereqs**
-install/update composer
-install/update php or php version

**File mods**
.bashrc and/or .zshrc to include: export PATH=~/.composer/vendor/bin:$PATH

**Pointers/hosts**
modify ~/.homestead/Homestead.yaml: - map: funnel-config.local
                                      to: /home/vagrant/Sites/funnel-configurator/public

modify host (gasmask) to include: 192.168.10.10 funnel-config.local


