# Unichromi — downloads

Navegador leve que bloqueia anúncios, rastreadores e pop-ups.

Baixe na [versão mais recente](../../releases/latest). Não precisa instalar nem ser administrador.

## Windows (10 e 11, 64 bits)

1. Baixe **Unichromi-Windows-x64.zip**.
2. Extraia o `.zip` em qualquer pasta.
3. Dê dois cliques em **Unichromi.exe**.

Na primeira vez, o Windows pode mostrar "O Windows protegeu o computador", porque o executável ainda não tem assinatura digital. Clique em **Mais informações** e depois em **Executar assim mesmo**.

## macOS (Apple Silicon: M1 ou mais novo)

1. Baixe **Unichromi-macOS-arm64.zip** e abra o arquivo para extrair o **Unichromi.app**.
2. Arraste o **Unichromi.app** para a pasta **Aplicativos** e abra.

Na primeira vez, o macOS avisa que não pode verificar o desenvolvedor. Vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.

## Linux (64 bits)

1. Baixe **Unichromi-Linux-x64.zip** e extraia.
2. Dê dois cliques em **Unichromi-x86_64.AppImage**. Se não abrir, rode no terminal, na pasta extraída: `chmod +x Unichromi-x86_64.AppImage && ./Unichromi-x86_64.AppImage`.

Precisa do WebKitGTK 4.1, que já vem no Ubuntu 22.04 ou mais novo e no Fedora com GNOME. Se faltar: `sudo apt install libwebkit2gtk-4.1-0` (Ubuntu/Debian) ou `sudo dnf install webkit2gtk4.1` (Fedora).
