# Tributos do Brasil

Os principais tributos brasileiros separados por quem paga, com um simulador para ver o impacto no seu salário ou faturamento.

**Página:** https://tributos-brasil.vercel.app

![Prévia da página](og.png)

## O que tem na página

- **Lista de tributos por quem paga:** pessoa física (CPF), MEI, Simples Nacional, Lucro Presumido e Lucro Real. Tem busca, uma matriz "quem paga o quê" e uma ficha para cada tributo (quem cobra, base de cálculo, alíquota e o que muda com a reforma).
- **Simulador mensal:** a partir de um salário CLT ou de um faturamento PJ, compara quanto sobra em CLT, MEI, Simples (Anexos III e V) e Lucro Presumido, mostrando cada imposto separadamente.
- **CLT × PJ, qual proposta vale mais:** compara uma proposta CLT com uma PJ no ano, somando 13º, 1/3 de férias, FGTS e benefícios de um lado e descontando contador e meses sem nota do outro. Mostra também o valor PJ que empata com o salário CLT.
- **Modo 2027:** inclui a CBS e o IBS da reforma tributária, com as opções de absorver o imposto ou repassar ao cliente, créditos sobre compras e a redução para profissões regulamentadas.
- **Declaração anual do IR:** estima o imposto do ano nos modelos completo e simplificado e mostra se o resultado é restituição ou imposto a pagar.
- **Link compartilhável:** os valores da simulação vão na URL.
- **Tema claro e escuro.**

## Como funciona

É um único `index.html`, com HTML, CSS e JavaScript puro. Não tem dependências, etapa de build nem backend.

| Parte | Onde fica |
|---|---|
| Dados dos tributos | array `T` (um objeto por tributo) e `P` (quem paga) |
| Lista, matriz e fichas | `drawMx`, `drawTabs`, `drawCards`, navegação por `#hash` |
| Cálculo mensal | `inss`, `ir`, `snEff` (Simples) e `calc`, que monta cada regime, com um ramo separado para 2027 |
| Comparação CLT × PJ | `cltYear`, `pjYear` (reaproveita `calc`), `breakEven` (busca binária do valor PJ que empata) e `drawC` |
| Declaração anual | `tabA` (tabela anual), `redA` (redução da Lei 15.270) e `drawA` |
| Compartilhar | `shareUrl` grava o estado na query string, que é lido ao abrir a página |

O que a pessoa digita **não sai do navegador**. A página guarda só as últimas escolhas no `localStorage`, nas chaves `trib-p`, `trib-sim`, `trib-cmp`, `trib-irpf` e `trib-theme`.

## Rodar localmente

Basta abrir o `index.html` no navegador. Para testar o link compartilhável, que depende da query string, use um servidor local:

```bash
python -m http.server 8000
```

e acesse http://localhost:8000.

## Fontes

- [Receita Federal: tributação de 2026](https://www.gov.br/receitafederal/pt-br/assuntos/meu-imposto-de-renda/tabelas/2026) (tabelas do IR)
- [Lei 15.270/2025](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15270.htm) (redução do IR até R$ 5 mil e retenção sobre dividendos)
- Portaria MPS/MF 13/2026, [resumo no Portal Tributário](https://www.portaltributario.com.br/guia/tabela_inss_empregados.html) (faixas do INSS)
- [Lei Complementar 123/2006](https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp123.htm) (Simples Nacional)
- [Emenda Constitucional 132/2023](https://www.planalto.gov.br/ccivil_03/constituicao/emendas/emc/emc132.htm) e [Lei Complementar 214/2025](https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp214.htm) (reforma tributária)
- [Senado Federal](https://www12.senado.leg.br/noticias/materias/2026/12/09/senado-fixa-em-10-5-a-aliquota-de-referencia-da-cbs-novo-tributo-para-2027) (alíquota de referência da CBS para 2027)
- [Receita Federal, via Agência Gov](https://agenciagov.ebc.com.br/noticias/202609/empresas-do-simples-nacional-ja-podem-optar-pelo-recolhimento-de-ibs-e-cbs-fora-do-regime-unificado) (opção do Simples pela CBS e IBS fora do regime unificado)

Os valores foram conferidos em dezembro de 2026.

## Limitações

- **Os números são estimativas.** Cada cálculo usa simplificações (por exemplo, ISS fixo informado pelo usuário e férias somadas ao mês) e não substitui um contador.
- **As regras mudam.** De 2027 a 2033 a transição da reforma muda as alíquotas todo ano. Hoje as tabelas de 2026 são constantes e 2027 é um ramo à parte no cálculo.
- **Não há testes automatizados.** Os cálculos foram validados com casos feitos à mão.

## Como foi feito

O projeto foi construído com ajuda de IA (Claude), tanto na organização do conteúdo quanto no código. Os valores foram conferidos nas fontes acima.

## Contribuir

Achou um número errado ou falta algum tributo? Abra uma issue dizendo o que está errado e, se possível, a fonte oficial. Pull requests também são bem-vindos.

## Licença

[MIT](LICENSE). Você pode usar, copiar e modificar o código, inclusive em projetos comerciais, desde que mantenha o aviso de copyright. O código é fornecido sem garantia.
