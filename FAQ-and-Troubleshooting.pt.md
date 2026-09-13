<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <b>Português</b> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ e solução de problemas

## É seguro usar isto no meu laptop?

Ele foi construído com camadas de proteção de segurança (consulte [Modelo de segurança](Safety-Model.pt)), mas gravações em hardware sempre carregam algum risco, e o software é **verificado fisicamente** apenas no MSI Katana 17 B13VGK (EC `17L5EMS1.115`). Em outros modelos, as gravações são restringidas por firmware (elas simplesmente se recusam a executar) a menos que a sua string exata de firmware EC também tenha sido verificada. A telemetria somente leitura funciona de forma bem mais ampla. Consulte o [Aviso legal](Home.pt#aviso-legal).

## Por que os comandos de gravação falham com `NotSupported`?

Uma das proteções exigidas não foi satisfeita. Verifique, em ordem:

1. O opt-in correspondente está habilitado no daemon?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
     "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. `msicenter capabilities` informa o recurso como suportado para o dispositivo/firmware detectado?
   As gravações só são executadas com uma correspondência exata e verificada fisicamente de firmware.
3. O prompt do Polkit apareceu e foi aprovado?

## Preciso executar a CLI com `sudo`?

**Não — nunca.** `msicenter` e a UI Qt são sempre sem privilégios. Eles se comunicam com `msi-daemon` (que realmente é executado como root, com as capacidades removidas) via D-Bus, e o próprio daemon aplica a autorização do Polkit para qualquer gravação. Executar a CLI com `sudo` é desnecessário e não é suportado.

## Os opt-ins de gravação agora vêm ativados por padrão — como posso desativá-los?

Edite [`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service) antes de executar `install`, definindo como `0` as linhas `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` que você deseja desativar. Consulte [Instalação](Installation.pt#padrões-de-opt-in-de-gravação). Desativar um opt-in apenas interrompe as gravações desse recurso; a telemetria somente leitura não é afetada.

## Posso usar isto sem nenhum hardware, por exemplo, para desenvolver ou testar?

Sim — `./scripts/run-fixture.sh` roda inteiramente contra um sysroot falso (`MSI_LINUX_CENTER_SYSROOT`), portanto nenhum hardware MSI real é necessário.

## Meu dispositivo não está na lista de suportados — o que acontece?

Você ainda obtém telemetria somente leitura onde quer que `msi-ec` exponha dados; os métodos de gravação são recusados porque sua string de firmware não corresponderá a nenhum perfil verificado. Execute `msicenter report` (redige números de série/UUIDs) e abra uma issue/discussion para ajudar a ampliar o suporte — consulte [Contribuição](Contributing.pt#onde-adicionar-suporte-a-novos-dispositivos).

## Por que RGB flash-save é um opt-in separado de cor/efeitos RGB?

`SetRgbColor` / `SetRgbPresetEffect` não são persistentes — entram em efeito imediatamente, mas são perdidos em reinicialização/falta de energia e têm baixo risco. `SaveRgbState()` grava na memória flash do controlador, o que é de maior risco e mais difícil de reverter se algo der errado durante a gravação, por isso AGENTS.md §24 exige que ele tenha seu próprio opt-in (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) e ação do Polkit. A verificação física dele também ainda está pendente. Consulte [API D-Bus](D-Bus-API.pt).

## O daemon não inicia / a compilação falha em `hidapi`

Se você estiver compilando em uma distro cujo `hidapi`/`libhidapi-libusb` empacotado não exporta símbolos que o crate espera (observado em algumas versões do Ubuntu), o workspace vincula `hidapi` estaticamente contra `libusb-1.0` em vez da biblioteca compartilhada da distro — nenhum pacote de runtime `libhidapi-*` é necessário. Certifique-se de que `libusb-1.0-0-dev` (ou o equivalente da sua distro) e CMake estejam instalados e então recompile com `cargo build --release`.

## Onde devo relatar bugs ou fazer perguntas?

Abra uma issue no [repositório GitHub](https://github.com/mberkanbicer/MSI-Katana-Center/issues). Inclua a saída de `msicenter report` para problemas relacionados a hardware.
