# RLG Awards 2026

Esboço em HTML e CSS puros, sem JavaScript. Serve de base de conteúdo e visual para o site de votação.

## Regra da votação: mostrar só a porcentagem

O público **nunca vê a quantidade de votos**, só a **porcentagem** de cada indicado dentro da categoria.

| Certo | Errado |
| --- | --- |
| Fontinnele: 37,4% | Fontinnele: 1.284 votos |
| Kosky: 22,1% | Kosky: 22,1% (758 votos) |
| | Total da categoria: 3.433 votos |

Vale para qualquer lugar público: página de votação, resultado parcial, resultado final, ranking, textos alternativos, imagem de compartilhamento e telas usadas na live.

### Como calcular

```
porcentagem = votos do indicado / total de votos da categoria * 100
```

- O total é o **da categoria**, não o do site inteiro. A mesma pessoa pode estar em várias categorias, e cada uma conta separado.
- Mostrar uma casa decimal, com vírgula: `37,4%`. Há categorias com mais de 50 indicados, e sem a casa decimal muita gente ficaria igual.
- Por causa do arredondamento, a soma pode dar 99,9% ou 100,1%. Tudo bem.
- Categoria sem nenhum voto: mostrar `0%` em todos, sem dividir por zero.
- A ordem e o vencedor saem da contagem real, não da porcentagem arredondada.

### Onde calcular

**No servidor.** Esconder o número só na tela não basta, porque qualquer um consegue abrir o navegador e ver o que a API devolveu.

A resposta pública traz só a porcentagem, sem votos e sem total:

```json
{
  "categoria": "melhor-rimador",
  "indicados": [
    { "nome": "Fontinnele", "porcentagem": 37.4 },
    { "nome": "Kosky", "porcentagem": 22.1 }
  ]
}
```

A contagem real fica guardada no banco e só aparece em área interna, com login.

### Antes de publicar

- [ ] Nenhuma tela pública mostra quantidade de votos nem total
- [ ] A resposta da API não traz votos nem total
- [ ] O código-fonte da página não traz votos nem total
- [ ] Categoria sem votos mostra 0%, sem erro

Os nomes e números acima são só exemplo.

## Onde está cada coisa

- `categorias.html`: as categorias e os indicados. Cada categoria é um `<article class="categoria">` com um `id` próprio (ex.: `live-do-ano`), que pode ser usado como identificador na votação. Cada indicado é um `<li>`.
- `streamers.html`, `lives.html`, `imagens.html`: páginas de apoio.
- `css/`: `base.css` vale para todas as páginas, e cada página tem o seu arquivo.
- `assets/img/`: fotos e capas.

Clicar na foto ou na capa abre o canal, a rede social ou o clipe. O botão de votar precisa ser separado desse link.
