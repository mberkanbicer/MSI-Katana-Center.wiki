<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <b>Português</b> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Suporte de hardware

## Dispositivos suportados

| Dispositivo | Status |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | dispositivo de referência verificado |
| Outros laptops MSI com `msi-ec` | telemetria somente leitura; gravações protegidas por correspondência exata do firmware |
| Modelos sem correspondência | somente leitura + relatório de diagnóstico; suporte da comunidade via `msicenter report` |

Os níveis de suporte relatados em tempo de execução (`RuntimeCapabilities` na interface D-Bus `Device`) são: `unknown`, `documented`, `experimental`, `verified`. A procedência de cada recurso semântico é registrada por dispositivo em `msi-device-db`, e nenhum registrador não documentado é gravado.

## Status das fases

| Fase | Escopo | Status |
|---|---|---|
| 0 | reconhecimento de hardware somente leitura | concluído |
| 1–2 | núcleo somente leitura, banco de dados de dispositivos, capacidades em tempo de execução, fixture | concluído |
| 3 | daemon D-Bus, unidade systemd, política D-Bus, ações do Polkit | concluído |
| 4 | gravações semânticas protegidas (limites de bateria, modo de ventoinha, Cooler Boost, Super Battery) | concluído — verificado fisicamente em 2026-09-05 |
| 5 | curvas de ventoinha personalizadas | apenas estudo de design — sem gravações até o experimento de reversão da tabela EC (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | UI desktop Qt/QML | concluído |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` verificado fisicamente; modos de efeito implementados; flash-save implementado, teste físico pendente |
| 8 | cenas | concluído — CLI + UI validadas |
| 9 | diagnóstico da comunidade | concluído |
| 10 | MUX | apenas pesquisa — sem implementação |

## Adicionando um novo dispositivo

O suporte a dispositivos é orientado por dados por meio de `msi-device-db` (perfis JSON em `data/devices/`). Cada perfil registra:

- critérios de correspondência DMI (nome da placa etc.)
- string(s) exata(s) de firmware EC consideradas verificadas
- nível de suporte por recurso e notas de procedência
- (para RGB) o USB VID/PID e o layout do controlador

Novos perfis de dispositivos devem seguir as regras de procedência em [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) — nenhum registrador ou protocolo pode ser adicionado apenas porque aparece em outro projeto; ele deve ser documentado ou verificado fisicamente. Consulte [Contribuição](Contributing.pt) para o processo.

## Diagnóstico

`msicenter report` produz um despejo de diagnóstico redigido — versão do kernel, módulos carregados e estado do dispositivo — **sem números de série nem UUIDs**, destinado à abertura de solicitações de suporte upstream para dispositivos não correspondidos ou parcialmente suportados. Consulte `docs/phase9-diagnostics.md`.
