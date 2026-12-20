# FlarePC (nome provisório) — emulador de PC focado em Mali, sem Box64

**Sem Box64** (rejeitado explicitamente).
Nada de FEX/jogo executado no aparelho nesta fase — marco executável só VM/CI.

## Stack decidida

```
Jogo .exe x86-64
  └─ FEXCore (libarm64ecfex.dll)   JIT x86-64→ARM64, só código do jogo
  └─ Wine/Proton ARM64EC bionic    DLLs Win32 nativas ARM64
  └─ DXVK ARM64EC (PanDXVK-G57)    D3D9/10/11 → Vulkan, nativo
  └─ winevulkan (bionic)           → driver Vulkan Android
  └─ FlareVK embutido              PanVK Mali, BC emulado, Vulkan 1.4
  └─ Mali-G57 MC2
```

32-bit: WoW64 + libwow64fex.dll (FEX), DXVK i386 emulado — ganho ARM64EC é só 64-bit.

## Por que é viável (fato, pesquisa 2026-12-19)

- FEX upstream: Android não é alvo oficial, mas FEXCore é biblioteca e roda
  no Android dentro de Wine ARM64EC — GameNative usa em produção
  (FEX 2611-gn + Proton 11.0-2), Winlator distribui FEXCore .wcp 2612.
- Builds prontos comunitários: GameNative/proton-wine ARM64EC bionic,
  DXVK/VKD3D ARM64EC e FEXCore em .wcp (WinlatorWCPHub). Upstream não
  publica binário Android/ARM64EC.
- G99 passa no mínimo do FEX (ARMv8.0+FP+CRC32); A76/A55 têm LSE+LRCPC
  (caminho TSO preferido), sem LRCPC2/SVE. Page size: FEX exige host 4K
  (confirmar `getconf PAGE_SIZE` no aparelho quando autorizado; G99
  provavelmente 4K).
- Licenças: FEX MIT, DXVK zlib, Wine LGPL-2.1 (fonte correspondente
  obrigatória ao redistribuir), VKD3D LGPL, libadrenotools BSD-2,
  Winlator LGPL-2.1, GameNative GPL-3.0 (com .so fechadas — não reusar).

## Gargalos honestos no G57

- TSO em software é o maior custo do FEX; sem TSO de hardware em Cortex.
  `FEX_TSOENABLED=0` só como teste por jogo (pode quebrar multithread).
- Só 2×A76; threads do jogo caem em A55 in-order.
- Validação pública ARM64EC+DXVK é majoritariamente Adreno/Turnip;
  Mali-G57 sem validação conhecida — é exatamente o buraco que o
  FlarePC ocupa, mas também o risco.
- Misturar .wcp de builders diferentes = modo de falha comum; versões
  casadas (Wine/FEX/DXVK do mesmo ecossistema) são regra.

## Arquitetura do app (referência Winlator/GameNative, sem copiar código)

- Container = diretório com Wine prefix + JSON de config (resolução,
  driver, DXVK, preset FEX, drives). Sem root/chroot.
- Caminho bionic (o nosso): sem PRoot; redirect de paths via LD_PRELOAD
  próprio (a escrever — o do GameNative é fechado).
- X server: próprio embutido (Winlator/GameNative) ou Lorie/Termux:X11
  GPL-3.0 como referência. Decisão na fase 2.
- Áudio: winepulse → servidor Pulse embutido → AAudio, latência alta.
- Input: touch→mouse no X server + perfis on-screen (Ultra Minimal) +
  gamepad via WinHandler-like UDP/shm.
- Driver: FlareVK carregado no processo host. libadrenotools é
  Adreno-cêntrico (hooks GSL); para Mali o shift-engine já prova
  carregamento PanVK via adrenotools-style no side-by-side — reusar
  esse mecanismo conhecido, validar no container bionic.
- DXShift (~/workspace/dxshift-android): parse PE/detecção D3D/perfil
  reaproveitados na biblioteca de jogos.

## Fases

1. **Viabilidade + esqueleto** (esta): pesquisa, arquitetura, presets,
   plano CI. Marco executável: build CI dos componentes casados
   (Wine ARM64EC bionic + FEXCore + DXVK ARM64EC) a partir de fontes
   com hash fixado — sem executar no aparelho.
2. Container bionic mínimo: prefix, X server, boot até winecfg/notepad
   em CI/emulador; FlareVK embutido selecionado.
3. DXVK PanDXVK-G57 + preset G57 + primeiro jogo DX9 leve (teste dele).
4. Biblioteca DXShift, touch Ultra Minimal, receitas por jogo.
5. AOT próprio estilo shift-engine: longo prazo, diferencial.

## Estrutura

- `docs/pesquisa-fase1.md` — fontes e detalhes
- `presets/g57.json` — preset Mali-G57
- `app/` — esqueleto Java nativo (container manager)
- `ci/` — plano de build GitHub Actions

## Estado CI (2026-12-19)

Repo público com workflow `build-components` verde (run 50564098957):
FEX FEX-2612.1 (libarm64ecfex + libwow64fex), DXVK upstream v3.2.1
ARM64EC, Proton 11.0-3 ARM64EC bionic, FlareVK 25f0068 — pacote
`flarepc-components.tar.xz` (~130 MB) na release `latest-components`
com SHA256SUMS. PanDXVK-G57 1.10.3 não compila ARM64EC (intrinsics
x86); port dos patches pro DXVK novo é trabalho futuro.
Container mínimo em `container/` (config + layout); boot winecfg é
o próximo marco, exige runtime no aparelho com autorização.
