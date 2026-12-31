# Página interna — Classificação de ovos por peso

**Identificadores:** GF-CODE-071 / GF-DOC-071  
**Data:** 2026-12-31  
**Arquivo publicado:** `classificacao-ovos.html`  
**Status:** implementado no branch `main`.

## Objetivo

Manter uma referência operacional de classificação de ovos por peso individual para consulta interna da Granja Fernandes, sem incluir a página na navegação pública do site.

## Acesso e privacidade

- URL direta: [https://www.granjafernandes.com.br/classificacao-ovos.html](https://www.granjafernandes.com.br/classificacao-ovos.html).
- A página não foi adicionada ao menu, cabeçalho, rodapé, Home ou links das demais páginas.
- Metadados `noindex, nofollow, noarchive` foram incluídos para solicitar aos mecanismos de busca que não indexem nem sigam os links da página.
- **Importante:** a página é oculta da navegação, mas não é privada nem protegida por senha. Qualquer pessoa que conheça ou receba a URL poderá acessá-la. Os metadados não são um mecanismo de controle de acesso.

## Referência normativa

Os limites foram conferidos no **Anexo I — Classificação dos ovos por peso** da Portaria SDA/MAPA nº 1.179, de 5 de setembro de 2024:

| Classe | Peso unitário |
|---|---:|
| Médio | 38 g a 47,99 g |
| Grande | 48 g a 57,99 g |
| Extra | 58 g a 67,99 g |
| Jumbo | mínimo de 68 g |

Fonte oficial: [Ministério da Agricultura e Pecuária — Portaria SDA/MAPA nº 1.179/2024 (PDF)](https://www.gov.br/agricultura/pt-br/assuntos/defesa-agropecuaria/suasa/regulamentos-tecnicos-de-identidade-e-qualidade-de-produtos-de-origem-animal-1/PORTARIASDA_MAPAN1.179DE5deSETEMBRODE2024PORTARIAOVO.pdf/%40%40download/file).

A classificação é por peso individual. A equivalência por dúzia mostrada na tabela é somente o resultado aritmético de multiplicar os limites unitários por 12; não constitui uma classe normativa nem substitui a avaliação de cada unidade.

## Ajustes feitos em relação ao material recebido

- Mantidas as quatro classes e as faixas de peso que coincidem com o Anexo I.
- Corrigidos os cálculos máximos por dúzia para 575,88 g, 695,88 g e 815,88 g, antes arredondados para uma casa decimal.
- Retiradas afirmações não estabelecidas pela tabela normativa, como associação direta entre classe e idade das aves, espessura da casca, gema dupla ou fase produtiva.
- A seção complementar foi limitada a orientações gerais e identificada como informativa, não como exigência específica da Portaria.
- Incluído link para a fonte oficial.

## Funcionalidade

- Layout responsivo com tabela rolável em telas estreitas.
- Cartões de detalhes por classe.
- Modal com fechamento pelo botão, clique fora e tecla Escape.
- Foco direcionado ao controle de fechamento e devolvido ao botão acionador ao fechar.
- Estilos de impressão e respeito à preferência de movimento reduzido.
- Sem dependências externas de JavaScript ou CSS.

## Manutenção

A página é um arquivo HTML independente. Para removê-la, excluir `classificacao-ovos.html` e atualizar este documento, o changelog e os controles de pendências. Não adicionar links para a página em componentes de navegação pública sem decisão explícita.
