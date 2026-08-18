# DFIRStream

Ferramenta para desbloquear o compartilhamento de tela do Discord em regiões com restrição (Brasil).

Funciona a nível de rede — **zero injeção de DLL, zero hooks, zero modificação do Discord.**

## Como funciona

O DFIRStream redireciona o tráfego TCP do Discord através de um proxy seguro, permitindo que a API do Discord reconheça a conexão como vinda de uma região sem restrições. O tráfego UDP (voz/vídeo/stream) permanece direto para manter a latência baixa.

## Funcionalidades

- Bypass de restrição de screen sharing do Discord no Brasil
- Suporte a **Discord**, **Discord Canary** e **Discord PTB**
- Interface gráfica minimalista com system tray
- Instalador com atalho no Desktop, Menu Iniciar e iniciar com Windows
- Split routing: TCP via proxy (geo-bypass), UDP direto (baixa latência)
- Download automático do Tor na primeira execução (~22MB)
- Verificação de integridade embutida (anti-tamper + self-hash CRC32)

## Requisitos

- Windows 10/11 x64
- Executar como **Administrador** (necessário para interceptação de pacotes)

## Instalação

1. Baixe o instalador em [Releases](https://github.com/emv901/DFIRStream/releases)
2. Execute `DFIRStream-Setup.exe`
3. Pronto — o DFIRStream já estará no Desktop e Menu Iniciar

## Uso

1. Abra o **DFIRStream** (será solicitada permissão de administrador)
2. Clique em **Iniciar Stream**
3. O Discord será reiniciado automaticamente com o proxy configurado
4. Compartilhe sua tela normalmente

Para minimizar: feche ou minimize — o app vai para a bandeja do Windows.  
Para sair: clique-direito no ícone da bandeja → **Sair**

## Proxy customizado

Se você tem um VPS próprio, pode usar como proxy para latência menor:

```
DFIRStream.exe --proxy socks5://seu-vps:porta
```

## Verificação de integridade

Todos os binários oficiais possuem verificação de hash. Sempre compare o hash SHA-256 do arquivo que você baixou com os valores abaixo para garantir que não foi modificado.

### v1.0

| Arquivo | SHA-256 |
|---------|---------|
| `DFIRStream.exe` | `6600080C3C4C748380DED41E0A7EAA4F082FECD81A784935856A6B9A4F3D7BBC` |
| `DFIRStream-Setup.exe` | `0E252A4C6839973E2A5BAC9597B3D8EF34AE67BA3F30ED388AF09A2ECEF2CF53` |

**Como verificar (PowerShell):**
```powershell
Get-FileHash DFIRStream.exe -Algorithm SHA256
Get-FileHash DFIRStream-Setup.exe -Algorithm SHA256
```

O próprio executável também possui verificação de integridade interna — se alguém modificar qualquer byte do binário, ele se recusa a executar.

## Aviso Legal

Esta ferramenta é fornecida apenas para fins educacionais e de pesquisa. O uso é de responsabilidade do usuário. Não nos responsabilizamos por violações dos Termos de Serviço do Discord.

## Créditos

Desenvolvido por [DFIR](https://discord.gg/DFIR)
