# Roadmap e TODOs: HomeMinerProxy

## 1. [LANÇADO NA v0.7.0] Rota de Telemetria Remota para Workers (Temperatura da BTV 13 e outros)
> Implementado por Modanez em `POST /api/worker/<nome>/telemetry` (ver `CHANGELOG.md` / `v0.7.0`). Falta apenas ativar o loop na BTV 13 quando desejar.
- **Objetivo**: Permitir que dispositivos sem API HTTP nativa (como TV Box BTV 13 rodando Termux, smartphones ou Raspberry Pi) enviem telemetria de temperatura e status para o HomeMinerProxy, exibindo etiquetas de temperatura no painel web igual ao Bitaxe.
- **Implementação Proposta**:
  - Endpoint HTTP no proxy ou painel (ex: `POST /api/worker/:name/telemetry` ou `POST /api/worker/telemetry`).
  - Payload JSON: `{"worker": "btv13", "tempC": 58.5, "cpuPct": 75}`.
  - Armazenamento em memória no `proxy-stats` / `health` do worker.
  - Script cliente no Termux (BTV 13):
    ```bash
    while true; do
      temp=$(cat /sys/class/thermal/thermal_zone0/temp 2>/dev/null)
      tempC=$(awk "BEGIN {print $temp/1000}")
      curl -s -X POST http://192.168.68.88:3002/api/worker/btv13/telemetry -H "Content-Type: application/json" -d "{\"tempC\": $tempC}" >/dev/null
      sleep 30
    done
    ```
  - Interface do Painel: no card de cada worker no painel web (`painel.js`), ler `w.tempC` e renderizar badge de temperatura `<span class="temp">58 °C</span>`.

## 2. [LANÇADO NA v0.7.0] Dificuldade Local Interceptada (Proxy Vardiff / Virtual Difficulty)
> Implementado por Modanez via `PROXY_LOCAL_DIFF` (ver `CHANGELOG.md` / `v0.7.0`).
- **Objetivo**: Permitir que mineradores lentos (CPU, TV Box, smartphones, ESP32) minerem em pools solo de alta dificuldade fixa (como `solo.ckpool.org`, diff 10.000) com feedback constante de shares e hashrate real em tempo real, sem sofrer rejeição da pool remota.
- **Conceito Técnico**:
  - No Stratum v1 pass-through atual, a pool envia `{"method": "mining.set_difficulty", "params": [10000]}` e o proxy repassa direto ao minerador.
  - Com Dificuldade Local Interceptada:
    1. O proxy intercepta a mensagem `mining.set_difficulty` da pool upstream e NÃO repassa 10.000 ao worker lento.
    2. O proxy envia para o worker uma dificuldade local adaptada ao hashrate dele (ex: diff 1 ou 0.1): `mining.set_difficulty [1]`.
    3. O minerador acha shares de diff >= 1 a cada 10-30 segundos e envia `mining.submit`.
    4. O proxy intercepta o `mining.submit`:
       - Calcula a dificuldade real do share (`stratum.shareDifficulty`).
       - Se `diff_share >= diff_pool` (>= 10.000): repassa o share para a pool upstream (e se for diff da rede BTC, ganha o bloco!).
       - Se `1 <= diff_share < diff_pool`: o proxy responde localmente `{"id": id, "result": true, "error": null}`, contabiliza o share internamente, atualiza a média móvel de hashrate do worker e NÃO envia para a pool upstream (evitando erro de diff baixa ou ban).
- **Impacto**:
  - Elimina a necessidade de gambiarras como `EXPECTED` nominal ou 0 H/s.
  - Workers de 1 MH/s a 5 MH/s mineram contra ckpool com estatísticas ao vivo precisas e chances intactas de achar blocos.

## 3. [LANÇADO NA v0.7.0] Compatibilidade Stratum: Injeção de User-Agent padrão em `mining.subscribe` (Suporte a CPU Miners na Bitronics)
> Implementado por Modanez em `src/proxy.js` como `HomeMinerProxy/<versão>` (ver `CHANGELOG.md` / `v0.7.0`).
- **Problema**: Mineradores CPU em C/C++ (como `cpuminer` / `minerd`) enviam o handshake `mining.subscribe` com parâmetros vazios: `{"id": 1, "method": "mining.subscribe", "params": []}` sem passar o User-Agent. A pool `pool.bitronics.store` possui validação rígida de segurança e derruba a conexão retornando `{"result": "Empty useragent not allowed", "id": 1, "error": null}`.
- **Solução no `src/proxy.js`**:
  No leitor de mensagens do minerador para a pool (`down.on('data')`), ao interceptar `mining.subscribe`:
  ```javascript
  if (m.method === 'mining.subscribe') {
    s.subscribeIds.add(m.id);
    if (!Array.isArray(m.params) || !m.params.length || !m.params[0]) {
      m.params = ['HomeMinerProxy'];
      line = JSON.stringify(m);
    }
  }
  ```
  Dessa forma, caso o minerador cliente não envie um User-Agent, o proxy injeta transparentemente `HomeMinerProxy` como User-Agent antes de encaminhar à pool upstream.
- **Testes Unitários**:
  Adicionar caso de teste no `tests/proxy.test.js` garantindo que um cliente enviando `params: []` tenha a mensagem reescrita com `params: ['HomeMinerProxy']` para a pool de teste.
- **Benefício**: Permite que qualquer CPU miner (minerd, cpuminer-opt, xmrig) minere com shares ultrabaixos diretamente na Bitronics (porta 3340).

## 4. Inicialização Automática (Autostart no Boot) para BTV 13 / Termux
> Nota: O `README` atualizado já inclui uma seção "TV Box e celular Android (Termux)" com instruções de `Termux:Boot`; falta configurar na sua BTV 13.
- **Objetivo**: Fazer com que a BTV 13 (ou qualquer TV Box Android rodando minerador no Termux) inicie a mineração automaticamente em segundo plano assim que for ligada na tomada, sem necessidade de ligar a TV, abrir o aplicativo do Termux ou digitar comandos no terminal.
- **Alternativas Técnicas Avaliadas**:
  1. **Termux:Boot (Solução Oficial mais Limpa)**:
     - Instalar o APK complementar `Termux:Boot` (F-Droid / GitHub do Termux).
     - Criar o diretório `~/.termux/boot/` no Termux da BTV 13.
     - Criar o script de boot executável `~/.termux/boot/01-start-miner.sh`:
       ```bash
       #!/data/data/com.termux/files/usr/bin/sh
       termux-wake-lock
       nohup minerd -a sha256d -o stratum+tcp://192.168.68.88:3334 -u bc1q4c83udktg8jpaq6ew5z73fltzkfasf4wzwv0wm.btv13 -p x -t 4 >/dev/null 2>&1 &
       ```
     - Configurar permissão de inicialização em segundo plano no Android TV. Ao ligar a BTV, o `Termux:Boot` recebe o evento `BOOT_COMPLETED` e sobe o minerador silenciosamente.
  2. **Inicialização Remota via SSH / ADB (Acionada pelo HomeLab)**:
     - O Acer Server (`acerserver`) pode monitorar periodicamente se o IP da BTV 13 respondeu na rede local (ex: via ping ou script leve de cron).
     - Assim que a BTV liga e pega IP na rede local, o Acer Server executa um comando remoto via ADB (`adb connect 192.168.68.X && adb shell am start ...`) ou SSH para disparar o minerador no Termux.
  3. **App Autostart Android genérico**:
     - Aplicativo como *Autostart and Stay* ou *MacroDroid* configurado na inicialização da BTV para disparar o Intent do Termux.

## 5. Teste prático de recebimento de satoshis na Binance com a Bitaxe Gamma 602 (Binance Pool / Braiins Lightning)
- **Objetivo**: Validar o recebimento real de satoshis (centavos de dólar, ~55–65 sats/dia a `~1,23 TH/s` com a fonte nova — ver item 6) diretamente na conta da Binance em 24 horas, sem esbarrar no saque mínimo on-chain das pools comuns.
- **Opção 1 — Binance Pool (mais simples, transferência interna sem taxa):**
  1. Criar uma *Mining Account* no app/site da Binance (**Mais → Binance Pool**).
  2. Apontar a Bitaxe (`192.168.68.92`) temporariamente por 24 h para `sha256.poolbinance.com` porta `8888` com usuário `SuaContaPool.bitaxe` e senha `x`.
  3. Conferir o pagamento diário na **Carteira de Fundos** da Binance após ~24 h.
  4. Após validar, retornar a Bitaxe para `192.168.68.88:3338` (AtlasPool solo via HomeMinerProxy, usuário `bc1q4c83udktg8jpaq6ew5z73fltzkfasf4wzwv0wm.bitaxe`).
- **Opção 2 — Braiins Pool + Lightning Network:**
  - Minerar na Braiins Pool e sacar valores pequenos via fatura **Lightning Network** direto para depósito Lightning da Binance.

## 6. Bitaxe Gamma 602 com a fonte nova (5 V / 6 A / 30 W) — observação e ajuste fino
- **Estado (2026-12-20):** rodando 24/7 em `600 MHz / 1175 mV` (`temptarget 60 °C`, `minFanSpeed 20%`): `~1,23 TH/s` (esp. `1224 GH/s`), `22,6 W`, entrada `5,12 V`, erro ASIC `0,36%`, chip `60 °C` / VR `69 °C`, fan `~32%`, 4/4 domínios, sem alertas. Ganho de `~+70%` sobre a config antiga (`350 MHz / 1100 mV`, `~714 GH/s`, `14,7 W`).
- [ ] Observar por algumas horas: nenhum domínio em `0 H/s`, sem alerta `lowvolt`/`domain`, erro ASIC `< 2%`.
- [ ] Se houver folga térmica, tentar subir um degrau por vez (~2–3 min cada, depois validar 10+ min): `625 / 1175` → `625 / 1200` → `650 / 1200`.
- **Requisito: tem que ficar silenciosa.** Só aceitar um degrau se o fan ficar em `~35%` (`~3.800 rpm`) no máximo; não compensar temperatura subindo `minFanSpeed` ou baixando `temptarget`.
- **Rollback para `600 / 1175`** se: fan acima do limite, VR `> 80 °C`, erro ASIC `>= 2%`, entrada `< 4,85 V`, domínio zerado, potência `> ~25 W` ou piora de J/TH que não compense.

## 7. acerserver: voltar o `homeminer-painel` para a imagem oficial
> O PR #78 (`feat/bitaxe-asic-health` — alertas `lowvolt`/`domain`, domínios e erros ASIC) foi mergeado em 2026-12-07 e saiu na **v0.8.0**.
- [ ] Conferir se ainda existe `/home/anderson/homeminerproxy/compose.override.yaml` usando a imagem local `homeminerproxy:feat-bitaxe-asic-health` (com Watchtower desabilitado só no `painel`).
- [ ] Remover o override, subir a imagem oficial `>= v0.8.0` (`docker compose pull && docker compose up -d`) e reativar o Watchtower.
- [ ] Validar no painel que os alertas e a exibição de domínios/erros ASIC da Bitaxe continuam funcionando.
