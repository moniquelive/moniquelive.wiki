## Shell

- `#shortcut` `#shell` Para editar a linha de comando atual (em branco ou não) no seu `$EDITOR` preferido: <kbd>CTRL+X, CTRL+E</kbd>
- `#zsh` agrupa por letra inicial e conta quantos comandos há em /bin:
```shell
for a in {a-z}; do echo $a - `ls /bin/${a}* | wc -l`; done
```
- `#python` para formatar um json que saiu na stdout: `curl -s https://postman-echo.com/get\?foo1\=bar1\&foo2\=bar2 | python3 -m json.tool`
- `#shell` Para não salvar um comando no histórico, comece ele com um ou mais espaços.
- `#shell` Para guardar o comando digitado, e permitir digitar um segundo, digite <kbd>ALT+Q</kbd>, depois de executar o segundo comando, o comando salvo volta pro prompt.
- `#python` Para criar um webserver na pasta atual: `python3 -m http.server [porta]`
- `#grep` Para excluir a própria busca no resultado, envolva a primeira letra entre `[]`: `ps ax | grep '[d]ocker'`

## Desktop Environment

- `#ssh` Se seu desktop parar de responder, entre por ssh (instale o pacote `openssh-server` logo!) e dê o comando `sudo systemctl restart gdm.service`, para derrubar tudo e voltar para a tela de login
