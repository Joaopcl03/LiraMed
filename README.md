# LiraMed — Desafio Bug Hunt v2

Variante expandida e intencionalmente defeituosa para prática de identificação e correção de bugs, com regressões adicionais em relação à v1. Baseada no website institucional da LiraMed; consulte a organização das branches abaixo para acessar a versão principal.

## Funcionalidades

- Navegação institucional e apresentação da empresa
- Catálogo de produtos com experiência de leitura interativa
- Páginas de login, cadastro e loja
- Layout responsivo, animações e suporte a tema escuro

## Tecnologias

- HTML5
- CSS3
- JavaScript (Vanilla)

## Executar localmente

Na raiz do projeto, inicie um servidor HTTP local:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000` no navegador.

## Organização das branches

| Branch | Conteúdo |
| --- | --- |
| [`main`](https://github.com/Joaopcl03/LiraMed/tree/main) | Versão principal do projeto |
| [`challenge/bug-hunt-v1`](https://github.com/Joaopcl03/LiraMed/tree/challenge/bug-hunt-v1) | Primeira variante do exercício de caça a bugs |
| [`challenge/bug-hunt-v2`](https://github.com/Joaopcl03/LiraMed/tree/challenge/bug-hunt-v2) | Variante expandida do exercício, com regressões adicionais |

As branches `challenge/*` são versões intencionalmente defeituosas para prática de identificação e análise de bugs. A branch `main` permanece separada como referência do projeto.

## Estrutura

```text
catalogos/   Materiais do catálogo
css/         Estilos e animações
images/      Imagens do site
js/          Comportamentos da interface
index.html   Página inicial
login.html   Acesso e cadastro
loja.html    Loja
```
