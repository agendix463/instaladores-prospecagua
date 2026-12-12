# ProspecÁgua — Instaladores

Este repositório público é destinado exclusivamente à distribuição dos instaladores compilados do ProspecÁgua.

O código-fonte e o desenvolvimento permanecem no repositório privado `agendix463/ProspecAgua`.

## Download para Windows

Quando uma versão estiver publicada e validada, o instalador estará disponível neste endereço estável:

**[Baixar ProspecAgua-Setup.exe](https://github.com/agendix463/instaladores-prospecagua/releases/latest/download/ProspecAgua-Setup.exe)**

[Consultar versões e notas de lançamento](https://github.com/agendix463/instaladores-prospecagua/releases)

## Integridade do arquivo

Cada versão deve incluir o arquivo `SHA256SUMS.txt`, com o hash SHA-256 do instalador.

[Baixar o arquivo de verificação SHA256SUMS.txt](https://github.com/agendix463/instaladores-prospecagua/releases/latest/download/SHA256SUMS.txt)

No PowerShell, confira o arquivo baixado com:

```powershell
Get-FileHash .\\ProspecAgua-Setup.exe -Algorithm SHA256
```

Compare o resultado com a linha correspondente em `SHA256SUMS.txt` da mesma versão.

## Situação

Ainda não há instalador publicado neste repositório. O download só será disponibilizado após a geração do executável e a validação da instalação e da inicialização no Windows.

Este repositório não contém o código-fonte do aplicativo.
