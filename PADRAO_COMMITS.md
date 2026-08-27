# Padrão de commits — EcoBauru

Para manter o histórico do projeto organizado, use o seguinte formato:

```text
tipo(área): descrição curta da alteração
```

## Tipos de commit

| Tipo | Quando usar |
| --- | --- |
| `feat` | Adição de uma nova funcionalidade |
| `fix` | Correção de um erro |
| `style` | Alteração visual em HTML ou CSS |
| `refactor` | Melhoria no código sem mudar seu funcionamento |
| `docs` | Alteração na documentação ou no README |
| `chore` | Organização, configuração ou manutenção do projeto |

## Áreas sugeridas

- `home`: página inicial
- `header`: cabeçalho e menu
- `footer`: rodapé
- `responsivo`: adaptação para celular e tablet
- `categorias`: seção de categorias
- `produtos`: seção de produtos
- `geral`: alteração que envolve várias partes do projeto

## Exemplos

```text
feat(home): adiciona estrutura da página inicial
style(header): ajusta imagem de fundo do cabeçalho
style(responsivo): adapta categorias para telas menores
fix(produtos): corrige largura dos cards no celular
docs(geral): adiciona instruções ao README
chore(geral): organiza pastas de imagens e estilos
```

## Regras simples

1. Escreva a descrição em português e com letras minúsculas.
2. Comece a descrição com um verbo, como `adiciona`, `corrige`, `ajusta` ou `remove`.
3. Não coloque ponto final.
4. Faça um commit para cada alteração relacionada.
5. Evite mensagens genéricas como `alterações`, `teste`, `atualização` ou `commit final`.

## Primeiro commit do HTML e CSS

Para a entrega inicial, uma boa mensagem seria:

```text
feat(home): adiciona estrutura HTML e estilização CSS
```

No GitHub Desktop, coloque essa mensagem no campo **Summary** antes de clicar em **Commit to nome-da-branch**.
