## Linha de comando

* para listar o que está sendo exportado por um pacote:

```shell
go doc ./seu/package
```

## Dockerfile mínimo

- base: https://github.com/moniquelive/tv-gin/blob/main/Dockerfile

### para usar calculos com tempo (time.*):
* no passo builder:
```dockerfile
RUN apk add --no-cache tzdata
```

* no passo de criação da imagem:
```dockerfile
ENV TZ=America/Sao_Paulo
COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo
```

### para usar chamadas de API com https (tls):
* no passo builder:
```dockerfile
RUN apk add --no-cache upx binutils git ca-certificates && update-ca-certificates
```

* no passo de criação da imagem:
```dockerfile
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
```

### para copiar arquivos de imagens de terceiros:
```dockerfile
COPY --from=mwader/static-ffmpeg:4.3.1-2 /ffmpeg .
```
