FROM node:22-bookworm

ARG USERNAME=node

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    COREPACK_DEFAULT_TO_LATEST=0 \
    NPM_CONFIG_PREFIX=/home/node/.local \
    PATH=/home/node/.local/bin:$PATH \
    ZSH=/home/node/.oh-my-zsh

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      fonts-powerline \
      git \
      gh \
      zsh \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspaces/website

RUN mkdir /commandhistory \
    && touch /commandhistory/.bash_history \
    && chown -R "$USERNAME" /commandhistory \
    && chsh -s /usr/bin/zsh "$USERNAME"

USER node

RUN RUNZSH=no CHSH=no KEEP_ZSHRC=yes \
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended \
    && git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions "${ZSH}/custom/plugins/zsh-autosuggestions" \
    && git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting.git "${ZSH}/custom/plugins/zsh-syntax-highlighting" \
    && sed -i 's/^ZSH_THEME=.*/ZSH_THEME="cloud"/' /home/node/.zshrc \
    && sed -i 's/^plugins=.*/plugins=(git zsh-autosuggestions zsh-syntax-highlighting)/' /home/node/.zshrc \
    && npm install --global pnpm@10.6.5 @github/copilot @infisical/cli wrangler
