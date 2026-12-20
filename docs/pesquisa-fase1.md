# Pesquisa fase 1 — fontes (2026-12-19)

## FEX no Android
- Upstream: Android não é alvo; FEXCore é biblioteca buildável p/ Android
  AArch64, precisa host Wine/Hangover. https://wiki.fex-emu.com/index.php/FAQ
- GameNative usa FEX em produção (FEX 2611-gn, Proton 11.0-2):
  https://github.com/utkarshdalal/GameNative
- FEXCore .wcp comunitários: https://github.com/Arihany/WinlatorWCPHub
- TSO é maior custo; FEX_TSOENABLED=0 arriscado:
  https://github.com/fex-emu/fex/issues/5221
- Page size host 4K exigido; Android 16K é opção desde Android 15:
  https://developer.android.com/guide/practices/page-sizes

## Wine ARM64EC + DXVK ARM64EC
- Builds bionic prontos: https://github.com/GameNative/proton-wine/releases
- DXVK/VKD3D/FEXCore ARM64EC .wcp: https://github.com/Arihany/WinlatorWCPHub
- Receita build DXVK/VKD3D ARM64EC (cross-file llvm-mingw):
  https://wiki.fex-emu.com/index.php?title=Development:ARM64EC
- FEX duas DLLs: libarm64ecfex.dll (x86_64) + libwow64fex.dll (i386),
  registro HKLM\Software\Microsoft\Wow64. Hangover é referência Linux,
  não bionic: https://github.com/AndreRH/hangover
- DXVK "nativo" aqui = PE ARM64EC, não ELF .so; chama winevulkan bionic.

## Arquitetura referência
- Winlator LGPL-2.1 https://github.com/brunodev85/winlator/
- GameNative GPL-3.0, libredirect.so fechada — não reusar
  https://github.com/utkarshdalal/GameNative
- Síntese arquitetura: https://aospbooks.github.io/aosp-internal-book/66-windows-games/
- libadrenotools BSD-2, hooks Adreno-cêntricos; Mali via mecanismo
  já provado no shift-engine side-by-side.

## Licenças
FEX MIT · DXVK zlib · Wine LGPL-2.1 · VKD3D LGPL-2.1 · Mesa MIT.
Redistribuir Wine/VKD3D modificados exige fonte correspondente.
