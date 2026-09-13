<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <a href="Home.sv">Svenska</a> ·
    <a href="Home.it">Italiano</a> ·
    <b>Português</b> ·
    <a href="Home.es">Español</a> ·
    <a href="Home.ar">العربية</a> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

Gerenciamento de hardware de código aberto, nativo de Linux, para laptops MSI. Desenvolvido usando o **MSI Katana 17 B13VGK** (placa MS-17L5, EC `17L5EMS1.115`) como dispositivo de referência. Núcleo em Rust, daemon D-Bus e cliente desktop Qt/QML.

Cada gravação em hardware é restrita por firmware, autorizada por Polkit, habilitada por opt-in para cada recurso, verificada por leitura de retorno e só é ativada após verificação física no laptop de referência. Consulte [Modelo de segurança](Safety-Model.pt) e [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) para ver as regras completas.

## Conteúdo da wiki

- **[Instalação](Installation.pt)** — etapas de compilação/instalação, requisitos e execução com a fixture
- **[Modelo de segurança](Safety-Model.pt)** — os seis mecanismos de proteção de gravação e os opt-ins padrão atuais
- **[Suporte de hardware](Hardware-Support.pt)** — dispositivos suportados e status das fases
- **[API D-Bus](D-Bus-API.pt)** — interfaces, métodos e comandos de gravação da CLI
- **[Contribuição](Contributing.pt)** — regras para adicionar gravações em hardware e convenções de commit
- **[FAQ e solução de problemas](FAQ-and-Troubleshooting.pt)** — perguntas e problemas comuns

## O que é

Um aplicativo Center para desktop e uma CLI que leem estado de shift/fan do EC, temperaturas, RPM e status da bateria — e, quando ativados por opt-in, aplicam um pequeno conjunto de gravações verificadas: limites de carga, modo de ventoinha, Cooler Boost, Super Battery, webcam/tecla Fn e RGB MysticLight.

## Recursos

- **Telemetria somente leitura** — modos de shift/fan do EC, temperaturas de CPU/GPU, temperatura/carga por núcleo, temperatura/carga por GPU, níveis das ventoinhas e RPM real, status da bateria e limites de carga, relatório de capacidades em tempo de execução
- **Gravações protegidas e verificadas** — limites de carga da bateria, modo de ventoinha, Cooler Boost, Super Battery, webcam/webcam-block e troca de teclas Fn/Win
- **RGB do teclado** — cor sólida e efeitos MysticLight MS-1565 (breathing, cycle, wave), não persistentes por padrão; gravação em flash atrás de um opt-in separado
- **Cenas** — conjuntos nomeados das gravações protegidas, com aplicar/importar/exportar via CLI e UI, exemplos iniciais (Quiet / Cool / Battery saver / Gaming lights), automação opcional na inicialização/ao alternar AC-bateria/no nível de bateria/por agendamento (tudo por opt-in, tudo controlado pela UI)
- **Bandeja do sistema** — dica com temperaturas/RPM em tempo real, ações rápidas e atalhos de teclado (Ctrl+Shift+C/B/L/P)
- **UI desktop** — sete páginas (Overview, Cooling, Power, Battery, Keyboard RGB, Scenes, Diagnostics)
- **Diagnóstico da comunidade** — `msicenter report` sem números de série para solicitações de suporte upstream
- **Fixture com sysroot falso** — desenvolvimento e testes sem hardware via `MSI_LINUX_CENTER_SYSROOT`

## Estrutura do repositório

Espaço de trabalho Rust (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`, `msi-dbus`, `msi-daemon`, `msicenter-cli`, além de um cliente desktop Qt 6 / QML em `crates/msicenter-ui` (CMake, não é membro do workspace Cargo). A IPC é D-Bus `org.msilinux.Center`; gravações privilegiadas existem apenas no daemon.

## Licença

Licenciamento duplo sob MIT ou Apache-2.0, à sua escolha.

## Aviso legal

Este software controla o hardware do laptop por meio do embedded controller (EC), das interfaces de carga da bateria e de um controlador RGB USB HID. Gravações incorretas nessas interfaces podem causar instabilidade, problemas térmicos, redução da vida útil da bateria, perda de dados ou danos ao hardware/firmware. É fornecido "como está", sem garantia de qualquer tipo. Consulte a [seção de aviso legal](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk) no README para o texto completo. **Você é o único responsável por quaisquer consequências do uso deste software.**
