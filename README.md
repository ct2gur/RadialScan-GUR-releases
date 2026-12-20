# RadialScan-GUR — releases

Instaladores do **RadialScan-GUR** (RadialScan + PosAzEl-Proxy-GUR). O código não está aqui: este
repositório só tem as versões publicadas.

- **Releases `vX.Y.Z`:** o instalador `RadialScan-GUR_vX.Y.Z_Setup.exe` (Windows, sem pedir
  administrador).

O RadialScan (desde a 2.3.14) procura versões novas no botão **Check for Updates** e, por omissão,
ao arrancar. Lê o [`updates.json`](updates.json), descarrega só destas releases e confirma o tamanho
e o SHA-256 do instalador antes de o correr.
