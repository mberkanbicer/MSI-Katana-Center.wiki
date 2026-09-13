<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <b>Português</b> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Modelo de segurança

O MSI Katana Center controla o hardware por meio do embedded controller (EC), das interfaces Linux `power_supply` da bateria e de um controlador RGB USB HID. Todo caminho de gravação passa por seis camadas de proteção antes de tocar no hardware.

1. **Proteção por firmware** — as gravações só são executadas quando o firmware EC do dispositivo corresponde exatamente a uma string de firmware verificada fisicamente (`17L5EMS1.115` no dispositivo de referência).
2. **Proteção por opt-in** — cada família de gravação fica atrás da sua própria variável de ambiente do daemon, por recurso. A unidade systemd fornecida habilita por padrão battery, fan-mode, cooler-boost, RGB, webcam, webcam-block e fn-key (Super Battery e RGB flash-save permanecem desativados). Consulte [Instalação](Installation.pt#padrões-de-opt-in-de-gravação) para saber como alterar isso.
3. **Proteção por Polkit** — cada método de gravação D-Bus é mapeado para sua própria ação do Polkit; o daemon exige autorização antes de gravar.
4. **Verificação por leitura de retorno** — gravações de EC e bateria são lidas novamente após serem aplicadas e comparadas com o valor solicitado; gravações com falha ou divergentes revertem ao estado anterior.
5. **Verificação física** — um caminho de gravação só é distribuído depois de ter sido exercitado no laptop de referência e de o resultado ter sido registrado em `docs/phase4-*-validation.md` e nos documentos de design relacionados.
6. **Sem adivinhação** — registradores não documentados nunca são gravados; a procedência de cada recurso de hardware é registrada no perfil do dispositivo (`msi-device-db`).

## Limite de confiança

- A UI Qt/QML e a CLI (`msicenter`) são **sempre sem privilégios**. Nunca as execute com `sudo`.
- `msi-daemon` é executado como root (os arquivos de limite do kernel pertencem ao root), mas sua unidade systemd remove todas as capacidades Linux de que não precisa.
- As proteções por firmware, a validação de limites, a leitura de retorno e as verificações de reversão vivem todas no daemon — nunca na UI ou na CLI — para que o limite de confiança não possa ser contornado por um cliente comprometido ou com bug.
- A política D-Bus concede propriedade de `org.msilinux.Center` apenas ao root; clientes sem privilégios podem chamá-lo, enquanto o Polkit protege cada método de gravação individualmente.

## Padrão de reversão

Toda função de gravação protegida em `msi-hardware` segue o mesmo padrão:

1. Ler o valor anterior.
2. Gravar o novo valor. Em falha de I/O, tentar reverter para o valor anterior e retornar um erro (distinguindo uma reversão limpa de uma reversão com falha).
3. Ler de volta o valor aplicado.
4. Comparar com o valor solicitado. Em caso de divergência, tentar a reversão e retornar um erro de verificação.

Isso se aplica a gravações de limites da bateria, modo de ventoinha, Cooler Boost, Super Battery, webcam, webcam-block e teclas Fn/Win. As gravações RGB usam em vez disso um modelo de verificação visual (não existe leitura de retorno no dispositivo USB HID), com **sem flash-save** a menos que o opt-in separado e de maior risco de gravação em flash RGB esteja habilitado.

## Trabalho adiado / proibido

- **Phase 5 custom fan curves**: o código é **proibido** até que um experimento de reversão da tabela EC com consentimento seja registrado (consulte `docs/phase5-fan-curve-design.md` e AGENTS.md §35). Apenas design — sem implementação.
- **RGB flash-save**: implementado, mas protegido por seu próprio opt-in (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) e ação do Polkit (`org.msilinux.Center.set-rgb-save`); a verificação física ainda está pendente.
- **MUX switching (Phase 10)**: apenas pesquisa, sem implementação. Consulte `docs/deferred-features-research.md`.

## Aviso legal

Este software controla o hardware do laptop por meio do embedded controller (EC), das interfaces de carga da bateria e de um controlador RGB USB HID. Gravações incorretas nessas interfaces podem causar instabilidade, problemas térmicos, redução da vida útil da bateria, perda de dados ou danos ao hardware/firmware.

Este projeto é fornecido "como está", sem garantia de qualquer tipo, expressa ou implícita. Os autores e contribuidores não aceitam qualquer responsabilidade por danos, perda de dados ou mau funcionamento decorrentes do uso deste software — incluindo danos ao seu laptop, bateria, teclado ou qualquer outro hardware.

As mitigações acima (proteção por firmware, opt-ins por recurso, autorização do Polkit, verificação por leitura de retorno, verificação física no dispositivo de referência) reduzem o risco, mas não o eliminam. São medidas de engenharia de melhor esforço, não garantias.

- O comportamento é verificado fisicamente apenas no **MSI Katana 17 B13VGK** (EC `17L5EMS1.115`); outros modelos são protegidos, mas não verificados.
- Não use este software em um laptop que você não possa se dar ao luxo de danificar e nunca habilite opt-ins de gravação em hardware crítico.
- Se tiver dúvidas, use apenas os recursos de telemetria somente leitura.

**Tenha cuidado. Você é o único responsável por quaisquer consequências do uso deste software.**
