# TecraOS

Imagen ISO arrancable de TecraOS. La lista de paquetes incluida indica una base Ubuntu 18.04.

**[Descargar TecraOS 1.0](https://github.com/robegm2006-cell/TecraOS/releases/download/v1.0/TecraOS.iso)** · [Notas de la versión](https://github.com/robegm2006-cell/TecraOS/releases/tag/v1.0)

## Probar la imagen

1. Descarga `TecraOS.iso`.
2. Comprueba su suma SHA-256.
3. Abre la ISO como unidad óptica en una máquina virtual y arráncala.

En Windows puedes verificarla con PowerShell

```powershell
Get-FileHash .\TecraOS.iso -Algorithm SHA256
```

En Linux

```bash
sha256sum TecraOS.iso
```

SHA-256

```text
e4d0c5b2dd846c464ff7444d97ed4d31297952bdaa99346a74c47804d0ec0dff
```

¿La probaste? Comparte tus resultados o problemas en [Issues](https://github.com/robegm2006-cell/TecraOS/issues).

## English

TecraOS is a bootable ISO image. Its included package manifest indicates an Ubuntu 18.04 base.

[Download TecraOS 1.0](https://github.com/robegm2006-cell/TecraOS/releases/download/v1.0/TecraOS.iso) and verify the SHA-256 above. For an initial test, attach the ISO as an optical drive in a virtual machine and boot it.

Share feedback or report issues in [Issues](https://github.com/robegm2006-cell/TecraOS/issues).
