## Shell

- (BASH/ZSH) Para editar a linha de comando atual (em branco ou não) no seu `$EDITOR` preferido: `CTRL+X, CTRL+E`
- (ZSH) agrupa por letra inicial e conta quantos comandos há em /bin:
```shell
for a in {a-z}; do echo $a - `ls /bin/${a}* | wc -l`; done
```

## Desktop Environment

- (SSH) Se seu desktop parar de responder, entre por ssh (instale o pacote `openssh-server` logo!) e dê o comando `sudo systemctl restart gdm.service`, para derrubar tudo e voltar para a tela de login
