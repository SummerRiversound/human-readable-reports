# human-readable-reports

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | **Português** | [Deutsch](README.de.md) | [Français](README.fr.md)

**Seu agente de código escreve relatórios tecnicamente corretos e ilegíveis.** Paredes de jargão, listas de `file:line`, tópicos telegráficos, termos inventados. O time para de ler. Esta skill resolve isso: conteúdo profundo, leitura fácil.

---

## O problema (não é impressão sua)

"Verborragia de IA" e "AI slop" já são reclamações comuns: os LLMs são treinados para dar respostas longas, completas e cheias de ressalvas, então seus relatórios saem, por padrão, num formato que só o outro agente do autor apreciaria. Quando o documento não dá para ler, **a pessoa vira o gargalo.**

## A correção, de relance

> **Antes** — o que um agente escreve por padrão:
> ```
> parseInput() é O(n²) por causa da varredura aninhada (utils.js:88);
> a latência cresce de forma quadrática com o tamanho da lista → travadas na UI em escala.
> ```
>
> **Depois** — a mesma descoberta, com esta skill:
> > **O processamento da entrada fica lento conforme a lista cresce.**
> > Ele percorre a lista inteira de novo para cada item, então uma lista
> > longa faz a tela travar.
> > *(local no código nas notas abaixo)*

Os mesmos fatos. Só um deles o seu time vai ler de verdade.

Para um relatório inteiro mostrado dos dois jeitos, com a regra por trás de cada mudança, veja
[`examples/`](./examples/): o relatório de um teste de CI instável, antes e depois (em inglês).

## As 14 regras

1. **Leitor primeiro** — defina quem vai ler antes de escrever; por padrão, um dev júnior que não estava lá.
2. **A ideia primeiro** — cada seção abre com a conclusão em uma frase simples.
3. **Concreto antes do abstrato** — uma imagem simples para um conceito novo; a sequência real dos fatos para uma causa ou mudança.
4. **Frases completas**, não fragmentos — tópicos para itens paralelos, frases para causa e efeito.
5. **Explique o jargão ou tire** — nada de fórmula sem explicação nem termo inventado.
6. **Evidência no fim** — nada de `file:line` no texto; vai para notas no final.
7. **Células de tabela se leem como frases**, não como código.
8. **Corte a enrolação** — sem rodeios, sem ressalvas desnecessárias, sem enchimento.
9. **Revelação progressiva** — esconda a profundidade em seções expansíveis.
10. **Tom: de colega, não de palestra.**
11. **Números batem com a evidência** — nada sem medir, nenhuma afirmação mais forte que os dados.
12. **Higiene de documento compartilhado** — sem enfeites nem emoji; siga o formato da última versão.
13. **Artigos e palestras** podem abrir com uma cena, mas nunca inventar a experiência do autor.
14. **Documentos de referência contam só o design final** — sem número de ticket, referências cruzadas ou histórico de mudanças; isso vai na mensagem do commit.

As regras completas, a checklist e o limite de "quando NÃO usar" estão no [`SKILL.md`](./SKILL.md) (em inglês).

> Este README segue as próprias regras. Essa é a demonstração.

## Quando NÃO usar

Está escrevendo uma **especificação ou um plano que um agente executa passo a passo**? Aí a precisão
vale mais que a simplicidade: mantenha no texto os `file:line` exatos, as assinaturas e o código. Esta
skill é para o relatório *que uma pessoa lê*.

## Contribuindo

Issues e PRs são bem-vindos, especialmente exemplos melhores de antes/depois e regras que peguem
falhas que não estão cobertas aqui.

## Apoio

Se esta skill economiza seu tempo, você pode [me pagar um café](https://ko-fi.com/riversound): isso ajuda o projeto a seguir em frente. Obrigado!

## Licença

MIT — veja [`LICENSE`](./LICENSE).
