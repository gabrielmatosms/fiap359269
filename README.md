# Confirmação de matrícula

Página estática responsiva, pronta para publicação na Netlify.

## Deploy pela interface da Netlify

1. Envie este projeto para um repositório GitHub, GitLab ou Bitbucket.
2. Na Netlify, selecione **Add new site** e depois **Import an existing project**.
3. Conecte o repositório.
4. A Netlify detectará automaticamente o arquivo `netlify.toml`.
5. Confirme o deploy. Não é necessário preencher manualmente o comando de build nem a pasta de publicação.

O build publica somente `index.html` e `logo-fiap.png` na pasta `dist`. As imagens usadas como referência no desenvolvimento não ficam disponíveis no site publicado.

## Teste local do build

```sh
mkdir -p dist && cp index.html logo-fiap.png dist/
```

Depois, sirva a pasta `dist` com qualquer servidor HTTP local.

> Atenção: a página contém CPF e RG. O projeto está configurado com `noindex` para desencorajar a indexação por mecanismos de busca, mas qualquer pessoa com o endereço público ainda poderá visualizar os dados.
