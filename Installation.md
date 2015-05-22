## Packer

Packer is responsible of the images and appliance generation.

> [Packer Installation page](https://www.packer.io/docs/installation.html)

If you want to generate Azure images, you also need to install an additional provisioner.

> [Azure provisioner for Packer (source code)](https://github.com/MSOpenTech/packer-azure)

## Virtualbox

> [Virtualbox download page](https://www.virtualbox.org/wiki/Downloads)

## VMWare Workstation

If you want to generate appliance for the , you must own a licence (i.e VMWare Workstation). VMWare Player does not allow to generate appliances.
> [VMWare Workstation product page](http://www.vmware.com/products/workstation)

vSphere products can work too if already have a licence.

If you do not have VMWare, Virtualbox can generate appliance compatible with VMWare. However, a warning will appear saying that the image is not fully compatible.

## Docker

> [Docker download page](https://docs.docker.com/installation/#installation)