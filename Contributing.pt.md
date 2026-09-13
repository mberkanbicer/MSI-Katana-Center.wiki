<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
    <a href="Contributing.sv">Svenska</a> ·
    <a href="Contributing.it">Italiano</a> ·
    <b>Português</b> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# Contribuição

Leia [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) por completo antes de contribuir — este é o conjunto principal de regras tanto para contribuidores humanos quanto para contribuidores de IA. Esta página resume as partes mais importantes para um primeiro PR; ela não substitui o documento completo.

## Princípio central

**Segurança e correção têm prioridade sobre velocidade de entrega de recursos.** Não infira comportamentos de hardware não documentados e não adicione gravações em hardware apenas porque um registrador ou protocolo aparece em um projeto externo (por exemplo, notas de engenharia reversa de uma ferramenta de outro fornecedor).

## Regras para qualquer caminho de gravação em hardware

Um caminho de gravação novo ou alterado deve, antes de poder ser mesclado:

1. Ser **semântico e específico por recurso** — nunca expor endereços EC brutos, caminhos sysfs arbitrários, métodos ACPI/WMI arbitrários ou relatórios HID arbitrários.
2. Ser **restrito por firmware** — executar apenas com uma string de firmware exata e verificada fisicamente.
3. Ser **opt-in** — ficar atrás de sua própria variável de ambiente dedicada `MSI_LINUX_CENTER_ENABLE_*_WRITES`, nunca agrupada em um opt-in existente.
4. Ser **protegido por Polkit** — mapeado para sua própria ação do Polkit.
5. Ter **verificação por leitura de retorno e reversão** sempre que a interface de hardware permitir ler o valor de volta (RGB, que não tem caminho de leitura de retorno, usa verificação visual em vez disso — documentada como exceção, não como atalho).
6. Ser **verificado fisicamente** no laptop de referência (ou claramente marcado como não verificado/experimental) antes de ser declarado como funcionando, com a verificação registrada em `docs/phase*-*-validation.md`.
7. Ter a **procedência** registrada no perfil do dispositivo (`msi-device-db`) — de onde veio o registrador/comportamento e como foi confirmado.

PRs que ignorarem qualquer um desses pontos não serão mesclados, independentemente de quão bem o recurso funcione no restante.

## Proibido sem consentimento prévio

- Código de **Phase 5 custom fan curve** — apenas design até que o experimento de reversão da tabela EC em AGENTS.md §35 seja satisfeito no firmware de referência.
- Habilitar opt-ins `MSI_LINUX_CENTER_ENABLE_*_WRITES` ou executar comandos de gravação em hardware real a partir de um contexto automatizado/de agente sem a confirmação explícita do usuário.
- Implementação de MUX switching (Phase 10 é apenas pesquisa).

## Compilação e testes

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

UI Qt:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

A CI (`.github/workflows/ci.yml`) executa `cargo test` e clippy em cada push/PR — mantenha ambos verdes.

## Convenções de commit

Prefixe os commits com a área que eles tocam:

- `feat:` — nova funcionalidade
- `fix:` — correções de bugs
- `docs:` — documentação (README, docs adjacentes à wiki, comentários)
- `ui:` — mudanças na UI Qt/QML
- `rgb:` — mudanças específicas de RGB/MysticLight
- `scripts:` — scripts de instalação/compilação/desenvolvimento
- `packaging:` — unidades systemd, política do Polkit, política D-Bus, metadados deb/rpm

## Onde adicionar suporte a novos dispositivos

Novos perfis de dispositivos vivem em `data/devices/` (`msi-device-db`). Cada perfil precisa de critérios de correspondência DMI, string(s) exata(s) de firmware verificado, um nível de suporte por recurso e notas de procedência. Consulte [Suporte de hardware](Hardware-Support.pt#adicionando-um-novo-dispositivo).

## Obtendo ajuda

Abra uma issue com a saída de `msicenter report` (sem números de série incluídos) para perguntas de suporte de hardware, ou inicie uma discussion para perguntas de design antes de escrever código para qualquer coisa que toque em um novo caminho de gravação.
