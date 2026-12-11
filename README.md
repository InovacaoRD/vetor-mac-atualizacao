# vetor-mac-atualizacao

Pacotes de atualização dos scripts que rodam o Vetor no Mac (Wine): atalhos, painel, correções e instaladores.
Os Macs já instalados baixam daqui a versão nova pelo botão **Atualizar** do painel.

Aqui **não há** acesso a banco (`.ini`), arquivos licenciados, endereços nem nomes da rede interna. O pacote é
gerado de um repositório privado e conferido antes de publicar.

## Assinatura

Cada release traz `camada-mac.tar.gz`, a assinatura `camada-mac.tar.gz.sig` (ECDSA P-256, SHA-256) e `versao.txt`.
O Mac só aplica um pacote assinado pela chave abaixo, que ele já tem, e nunca volta para uma versão anterior. A chave
privada não fica no GitHub: alterar este repositório não basta para publicar uma atualização.

```
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAElGO3AJcY8qTgBkzFyQ/SuTpNYTdP
0gJunCfEPYRCAmL+DRo0CGGR8dWxgy48XXK30Km8s1fQeO7OU0n7XohGWA==
-----END PUBLIC KEY-----
```

Conferir à mão:

```bash
openssl dgst -sha256 -verify chave.pub -signature camada-mac.tar.gz.sig camada-mac.tar.gz
```
