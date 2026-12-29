# Análise financeira municipal

Simulador de resultado mensal para prefeituras. Mostra se a receita cobre a despesa, qual secretaria depende do Tesouro e o que muda quando um gasto é limitado ou uma receita cresce.

É um único arquivo HTML, sem servidor, sem instalação e sem biblioteca externa. Os dados vão dentro do próprio arquivo, e a conta roda no navegador.

> **Atenção:** esta página abre sem login e traz dados de execução orçamentária. O arquivo pede aos buscadores que não a listem, mas isso não bloqueia o acesso de quem tem o link.

## Como usar

Abra a página publicada ou dê dois cliques no `index.html`. Prefira um navegador: a prévia do WhatsApp, do e-mail ou do iPhone pode mostrar só o resumo.

| Passo | O que responde |
| --- | --- |
| 1. O problema | Quanto entra, quanto sai e quanto sobra ou falta por mês |
| 2. Secretarias | Quais secretarias gastam mais do que arrecadam |
| 3. Resolver | Que credores entram na conta e quanto se economiza com cada limite |
| 4. Plano | Antes e depois dos ajustes, com responsável e prazo |

Os ajustes ficam no navegador de quem simula. Para levar o resultado, exporte em CSV, imprima em PDF ou baixe o simulador com o cenário.

## Como a conta é feita

- **Resultado por mês:** receita realizada menos despesa liquidada, na média dos meses fechados.
- **Planejado:** é sugestão até alguém incluir. Incluído, entra dividido por 12.
- **12 meses:** opção desligada. Ligada, soma ao resultado o saldo do período dividido por 12.
- **Previdência:** a sobra do regime próprio fica fora, com opção de contar.
- **Mínimo, médio e máximo:** consideram só os meses com nota. O médio é a mediana.
- **Limite por credor:** só o que passa do limite em cada mês vira economia.
- **Folha e gastos obrigatórios:** têm opção de corte um por um. Ficam fora da sugestão automática e do corte por percentual.
- **Liquidado a pagar:** liquidado menos pago no período. Já está na despesa e não desconta de novo.

As regras completas estão na própria página, em "Como a conta é feita".

## O que os números não mostram

- Não calculam os mínimos de saúde e educação nem o limite de gasto com pessoal.
- Os 12 meses são uma estimativa pela média e não incluem o 13º.
- Um mínimo baixo pode vir de um mês atípico. Confira o credor mês a mês antes de decidir.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | A página inteira: tela, regras e dados |
| `_headers` | Pede que buscadores não listem a página, em hospedagens que leem esse arquivo, como a Netlify. O GitHub Pages o ignora |

## Publicar uma versão nova

```bash
git add index.html
git commit -m "Descreva o que mudou"
git push
```

O GitHub Pages atualiza a página alguns minutos depois. Evite `git add .`, para não publicar arquivos internos.
