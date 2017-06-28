## Software necesario

* [PHP 5.5](http://windows.php.net/downloads/releases/php-5.5.38-Win32-VC11-x86.zip) (programar)
* [Python 2.7+](https://www.python.org/downloads) (empaquetar)


## Software recomendado

* [Netbeans HTML5 & PHP](https://netbeans.org/downloads/) (se utiliza en el proyecto)
* [Virtualbox](https://www.virtualbox.org/wiki/Downloads) (si no se dispone de un Synology)
* * [Máquina Virtual de Synology DSM 5.2 Update 1 de Virtualbox](https://mega.nz/#!4EcBXLzY!82izN7hwhcFh-EpklB_O-6CqFiIBWRy4bMBis2cVPsI) o la [lista de release](http://ukdl.synology.com/download/DSM/release/)
* * * usuario/contraseña: admin


## Documentación de Synology

* [Guía del módulo de búsqueda](https://global.download.synology.com/download/Document/DeveloperGuide/DLM_Guide.pdf)
* [Guía del módulo de alojamiento](https://global.download.synology.com/download/Document/DeveloperGuide/Developer_Guide_to_File_Hosting_Module.pdf)


## Empaquetar el módulo de búsqueda/alojamiento

* Para empaquetar los addons ir utils, ejecutando empaquetar_modulo.py de la siguiente manera:
* * Empaquetar el dlm y host de todos los addons: _empaquetar_modulo.py_
* * Empaquetar el dlm y host de un addon: _empaquetar_modulo.py <addon>_
* * Empaquetar el dlm de un addon: _empaquetar_modulo.py <addon> dlm_
* * Empaquetar el host de un addon: _empaquetar_modulo.py <addon> host_


## Empaquetar el lanzamiento

* Empaqueta en un zip (<nombre> <versión>.zip) cada módulo dlm y/o host junto a su léeme.txt: _empaquetar_lanzamiento.py_