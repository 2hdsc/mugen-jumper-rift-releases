# Mugen Jumper Rift

Jogo de luta feito no motor Ikemen GO. Este repositório só publica o launcher nas [Releases](https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest); o launcher instala o jogo e os personagens.

## Linux

1. Baixe e instale:

   ```bash
   mkdir -p ~/.local/bin
   curl -L -o ~/.local/bin/mugen-jumper-rift https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest/download/mugen-jumper-rift-linux-amd64
   chmod +x ~/.local/bin/mugen-jumper-rift
   ~/.local/bin/mugen-jumper-rift install --all
   ```

2. Jogue pelo atalho **Mugen Jumper Rift**, na área de trabalho ou no menu de aplicativos.

3. Se o atalho não aparecer, abra pelo terminal:

   ```bash
   ~/.local/bin/mugen-jumper-rift
   ```

## Mac (Apple Silicon: M1, M2, M3, M4)

1. Baixe e instale:

   ```bash
   mkdir -p ~/.local/bin
   curl -L -o ~/.local/bin/mugen-jumper-rift https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest/download/mugen-jumper-rift-darwin-arm64
   chmod +x ~/.local/bin/mugen-jumper-rift
   ~/.local/bin/mugen-jumper-rift install --all
   ```

2. Jogue pelo app **Mugen Jumper Rift**, no Launchpad, em Aplicativos ou no atalho da Mesa.

3. Se o app não aparecer, abra pelo terminal:

   ```bash
   ~/.local/bin/mugen-jumper-rift
   ```

Se o macOS bloquear, vá em Ajustes do Sistema → Privacidade e Segurança → "Abrir mesmo assim". Mac Intel não é suportado.

## Windows

1. Baixe o arquivo `mugen-jumper-rift-windows-amd64.exe` da [última Release](https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest) e dê dois cliques nele.

2. Na primeira vez, ele pergunta se pode instalar o jogo em `%LOCALAPPDATA%\mugen-jumper-rift` e baixa tudo. Depois disso, abre o jogo.

3. Para jogar de novo, dê dois cliques no mesmo `.exe`. No Windows ainda não há atalho na área de trabalho: é o próprio `.exe` que abre o jogo.

Se o Windows bloquear o arquivo (SmartScreen), clique em "Mais informações" → "Executar mesmo assim".

## Atualizar

```bash
~/.local/bin/mugen-jumper-rift self-update
~/.local/bin/mugen-jumper-rift update --all
```

No Windows, use o mesmo `.exe` no lugar de `~/.local/bin/mugen-jumper-rift`, no PowerShell, dentro da pasta onde ele está.

## Desinstalar

No Linux, clique com o botão direito no atalho do menu e escolha **Desinstalar o Mugen Jumper Rift**. No Linux e no Mac também dá pelo terminal (apaga o jogo e os atalhos):

```bash
~/.local/bin/mugen-jumper-rift uninstall
```

No Windows, abra o PowerShell na pasta do `.exe` e rode `.\mugen-jumper-rift-windows-amd64.exe uninstall`. Ele apaga a pasta do jogo em `%LOCALAPPDATA%\mugen-jumper-rift` (pergunta antes e mantém `save/`, a menos que você use `--purge`).

---

Vindo do Mugen Hogwarts? O launcher novo move a instalação antiga para `~/mugen-jumper-rift` sozinho. Se o seu launcher for da v0.4.0 ou mais antiga, rode `self-update` uma vez antes do `update`.
