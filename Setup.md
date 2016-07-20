### Laravel platform uses Homestead and vagrant almost identically to uscca.

**prereqs**
-install/update composer
-install/update php or php version

**File mods**
.bashrc and/or .zshrc to include: **export PATH=~/.composer/vendor/bin:$PATH**

**Pointers/hosts**
modify ~/.homestead/Homestead.yaml: 
- map: funnel-config.local  
  to: /home/vagrant/Sites/funnel-configurator**/public** (laravel root runs from /public).

- modify host (gasmask) to include: **192.168.10.10 funnel-config.local** (or whatever you name it)

**Initialization**
* cd ~/Homestead > ```vagrant provision``` (filters in changed data to include laravel site).
* In browser: http://funnel-config.local (simple refresh to reflect changes).

**Note**
* If still unable to view pages, troubleshoot any routes/controllers. THEN you may need to update the composer.  
```composer update```


