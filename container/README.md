# Container mínimo FlarePC

Estrutura: `container.json` (config) + `prefix/` (Wine prefix, criado no
primeiro boot) + `games/` (drive D:). Componentes casados vêm do CI:
Wine/Proton ARM64EC bionic, FEXCore DLLs, DXVK ARM64EC, FlareVK .so.

Meta fase 2: boot até winecfg/notepad. Sem aparelho, CI valida só
artefatos/estrutura (DLLs ARM64EC, hashes, layout do container).
