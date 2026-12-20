# Plano CI — marco executável fase 1/2

Sem executar nada no aparelho. Build só GitHub Actions/VM.

1. Repo próprio (fork/criação via gh Termux quando ele autorizar push).
2. Workflow build-componentes:
   - llvm-mingw (bylaws fork, versão fixada — prefixo arm64ec- muda
     upstream; fixar hash).
   - FEXCore: libarm64ecfex.dll + libwow64fex.dll de fonte fixada.
   - DXVK ARM64EC (base PanDXVK-G57) via cross-file Meson.
   - Wine ARM64EC bionic: item caro; começar reusando sistema de build
     GameNative/proton-wine (fonte LGPL publicada) e só depois fork.
3. Artefatos com SHA-256 + notices/licenças + fonte correspondente LGPL.
4. App Java nativo empacota componentes + FlareVK; container manager.
5. Teste executável em CI/emulador x86_64 host não valida ARM64;
   validação real só no aparelho dele, quando ele autorizar testar.
