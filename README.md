# mugen-jumper-rift-releases

Releases públicas do **launcher** do Mugen Jumper Rift (antes, Mugen Hogwarts). Este repositório só tem binários, publicados nas [GitHub Releases](https://github.com/2hdsc/mugen-jumper-rift-releases/releases). Não tem código-fonte aqui.

## Instalar e jogar

1. Baixe o launcher do seu sistema na [última Release](https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest):
   - Linux (x86_64): `mugen-jumper-rift-linux-amd64`
   - Mac Apple Silicon (M1, M2, M3, M4): `mugen-jumper-rift-darwin-arm64`
   - Windows: `mugen-jumper-rift-windows-amd64.exe`

2. Instale e jogue. O jogo vai para `~/mugen-jumper-rift` (Linux e Mac) ou `%LOCALAPPDATA%\mugen-jumper-rift` (Windows).

   **Linux**
   ```bash
   curl -LO https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest/download/mugen-jumper-rift-linux-amd64
   chmod +x mugen-jumper-rift-linux-amd64
   ./mugen-jumper-rift-linux-amd64 install --all     # base (Wezaemon) + Meliodas + Naruto; sem --all vem só a base
   ./mugen-jumper-rift-linux-amd64 online --start    # online: Host/Join no menu Network
   cd ~/mugen-jumper-rift && ./jumper-rift-linux     # offline (precisa estar dentro da pasta do jogo)
   ```
   No Ubuntu 22.04 ou mais novo, se faltar alguma biblioteca:
   `sudo apt install libgl1 libgtk-3-0 libasound2 libpulse0 libxss1`
   (no 24.04 os nomes são `libgtk-3-0t64` e `libasound2t64`).

   **Mac (Apple Silicon)**
   ```bash
   curl -LO https://github.com/2hdsc/mugen-jumper-rift-releases/releases/latest/download/mugen-jumper-rift-darwin-arm64
   chmod +x mugen-jumper-rift-darwin-arm64
   xattr -d com.apple.quarantine mugen-jumper-rift-darwin-arm64   # só precisa se baixou pelo navegador
   ./mugen-jumper-rift-darwin-arm64 install --all
   ./mugen-jumper-rift-darwin-arm64 online --start   # online
   cd ~/mugen-jumper-rift && ./jumper-rift-mac       # offline (ou dois cliques em jumper-rift-mac no Finder)
   ```
   Se o macOS ainda bloquear o jogo: Ajustes do Sistema → Privacidade e Segurança → "Abrir mesmo assim". O `install` já tira a quarentena da pasta do jogo. Mac Intel não é suportado: o Ikemen GO não publica motor para Intel (o `mugen-jumper-rift-darwin-amd64` existe, mas o `install` não tem motor para baixar).

   **Windows**: abra o `mugen-jumper-rift-windows-amd64.exe` com dois cliques. Sem argumentos ele faz o mesmo que `online --start`: pergunta se pode instalar e depois abre o jogo. Para jogar offline, abra `jumper-rift-windows.exe` na pasta do jogo com dois cliques no Explorer. Pelo terminal (cmd/PowerShell), entre antes na pasta: `cd %LOCALAPPDATA%\mugen-jumper-rift` e depois `.\jumper-rift-windows.exe`.

3. **Como chamar o launcher.** Daqui em diante os comandos aparecem como `mugen-jumper-rift <comando>`. Troque pelo jeito que você o chama; os dois valem:
   - direto, na pasta onde baixou: `./mugen-jumper-rift-linux-amd64 <comando>` (Mac: `./mugen-jumper-rift-darwin-arm64`; Windows/PowerShell: `.\mugen-jumper-rift-windows-amd64.exe`);
   - ou no PATH com o nome curto (opcional):
     ```bash
     mkdir -p ~/.local/bin
     mv mugen-jumper-rift-linux-amd64 ~/.local/bin/mugen-jumper-rift   # no Mac: mugen-jumper-rift-darwin-arm64
     mugen-jumper-rift <comando>
     ```
     No Ubuntu, `~/.local/bin` entra no PATH no próximo login (ou abra outro terminal). No Mac, antes rode `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc` e abra outro terminal.

   O nome do arquivo não muda nada. `mugen-jumper-rift help` lista tudo.

4. **Atualizar o jogo:** `mugen-jumper-rift update`. `--all` traz todos os packs opcionais (Meliodas e Naruto); `--pack naruto` traz só o Naruto (IDs: `meliodas`, `naruto`). Ele só baixa o que mudou, e suas configurações em `save/` são mantidas.

5. **Atualizar o launcher:** `mugen-jumper-rift self-update` baixa a versão nova, confere com o `SHA256SUMS` e troca o próprio arquivo (seja qual for o nome). `self-update --check` só consulta. Até a v0.3.2 o `self-update` só mostrava o link: nessas versões, baixe a nova uma vez à mão.

6. **Desinstalar:** `mugen-jumper-rift uninstall` mostra o que vai apagar e pergunta antes (`--yes` pula a pergunta).
   - Por padrão mantém `save/` (suas configurações e replays), o mesmo que `--keep-save`. `--purge` apaga a pasta inteira.
   - Só apaga uma pasta criada pelo `install` (com `save/installed-client.json`). Para outra pasta do jogo: `--game-dir DIR --force`.
   - O launcher não se apaga sozinho: no fim ele mostra o caminho do arquivo para você apagar.

Outros comandos: `mugen-jumper-rift` sem nada é o mesmo que `online --start` (oferece instalar se faltar o jogo); `mugen-jumper-rift host` cria a sala e mostra o código (`JR-XXXX`); `mugen-jumper-rift join JR-XXXX` entra nela; `mugen-jumper-rift hash` mostra o hash do build (os dois jogadores precisam do mesmo). Para uma pasta fora do padrão, acrescente `--game-dir DIR`.

Na pasta do jogo, o executável se chama `jumper-rift-linux`, `jumper-rift-mac` (abre o `JumperRift.app`) ou `jumper-rift-windows.exe`. É o motor oficial do Ikemen GO com outro nome. **O motor procura os arquivos a partir da pasta atual**: rode-o sempre de dentro da pasta do jogo (`cd` antes). Chamá-lo pelo caminho a partir de outra pasta (ex.: `~/mugen-jumper-rift/jumper-rift-linux` a partir do seu home) falha com `open external/script/main.lua: no such file or directory`.

## Compatibilidade / vindo do Mugen Hogwarts

- **Arquivos da Release:** cada Release traz `mugen-jumper-rift-<sistema>-<arquitetura>` e cópias com o nome antigo `mugen-hogwarts-<sistema>-<arquitetura>`, para o `self-update` de launchers antigos. Até a v0.2.0 os binários se chamavam `hogwarts-<sistema>-<arquitetura>`.
- **Pasta da instalação:** o padrão agora é `~/mugen-jumper-rift` (Windows: `%LOCALAPPDATA%\mugen-jumper-rift`). Na primeira vez que o launcher novo roda sem `--game-dir`, ele renomeia a instalação antiga (`~/mugen-hogwarts`, ou `~/Hogwarts` de launchers até a v0.3.1) para a pasta nova e deixa no caminho antigo um link (symlink; junction no Windows) para ela, então atalhos antigos continuam funcionando. Ele só faz isso com o jogo fechado e nunca sobrescreve: se a pasta nova já tiver conteúdo, nada é movido.
- **Executável do jogo:** instalações antigas ainda têm `hogwarts-linux`, `hogwarts-mac`, `Hogwarts.app`, `hogwarts-windows.exe`, `Ikemen_GO_Linux`, `I.K.E.M.E.N-Go.app` ou `Ikemen_GO.exe`: o `update` troca para os nomes novos e apaga os antigos.
- **Salas:** os códigos agora são `JR-XXXX`. Códigos `HOG-XXXX` continuam aceitos na entrada.
- **Variáveis:** `JUMPER_RIFT_*` valem primeiro; `HOGWARTS_*` continua aceito.
- **Launchers até a v0.4.0:** leem o bucket antigo do R2, que foi apagado. O `install` e o `update` deles não baixam mais o conteúdo. Rode `self-update` (ele continua funcionando, porque as Releases seguem aqui) para passar para a v0.4.1 ou mais nova, que lê o bucket novo.

## O que vem de onde

- O launcher sai neste repositório (ver o passo 5 para atualizá-lo).
- O motor [Ikemen GO v1.0.0](https://github.com/ikemen-engine/Ikemen-GO) (MIT), os arquivos do jogo, os packs de personagens e cenários e o manifest ficam no bucket `mugen-jumper-rift-packs` do **Cloudflare R2** (leitura pública; o antigo `mugen-hogwarts-packs` foi apagado). O `install` baixa tudo de lá e confere o sha256 de cada arquivo.
- O código-fonte do jogo e do launcher é privado, em [2hdsc/mugen-jumper-rift](https://github.com/2hdsc/mugen-jumper-rift).
