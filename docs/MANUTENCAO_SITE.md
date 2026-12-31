# Modo de manutenção — Granja Fernandes

**Data de implantação:** 2026-12-31  
**Identificadores:** GF-CODE-070 / GF-DOC-070  
**Status:** implantado no branch main.

## Objetivo
Exibir a página institucional **Site em construção** ao acessar a página inicial, páginas internas antigas e URLs inexistentes.

## Implementação
- `index.html`: substituído temporariamente pela página de manutenção.
- `404.html`: exibe a mesma página para caminhos inexistentes.
- `manutencao.html`: página dedicada para acesso direto e referência.
- `nossa-historia.html`, `nossos-ovos.html`, `clube.html`, `receitas.html` e `contato.html`: redirecionam imediatamente para `https://www.granjafernandes.com.br/`, com fallback em link HTML.
- A logo oficial existente em `/assets/images/logo.png` foi preservada e reutilizada.
- Layout responsivo, CSS incorporado, sem bibliotecas externas, com suporte a `prefers-reduced-motion`.
- WhatsApp: `https://wa.me/5541992669630`; e-mail: `mailto:contato@granjafernandes.com.br`.
- Metadados temporários `noindex, nofollow` para desencorajar indexação da página de manutenção.
- Nenhuma data estimada de retorno foi publicada.

## Comportamento esperado

| Acesso | Resultado |
|---|---|
| Domínio raiz, com ou sem www | Página Site em construção |
| Páginas internas conhecidas | Redirecionamento para a página de manutenção |
| URL HTML inexistente | Página de manutenção pelo 404 do GitHub Pages |
| Botão WhatsApp | Abre conversa com o número principal |
| Botão e-mail | Abre o aplicativo de e-mail do visitante |

## Como retirar o modo de manutenção
Os arquivos originais permanecem recuperáveis no histórico Git anterior à implantação. Para reabrir:
1. Restaurar as versões anteriores de `index.html`, `nossa-historia.html`, `nossos-ovos.html`, `clube.html`, `receitas.html`, `contato.html` e `404.html`.
2. Excluir `manutencao.html` ou mantê-la fora da navegação, conforme decisão.
3. Atualizar este documento, changelog e controles de pendências.
4. Aguardar o deploy e testar domínio, páginas internas, HTTPS e contatos.

**Não apagar o histórico de commits**, que é a referência para recuperar as versões anteriores.

## Limites técnicos
GitHub Pages é hospedagem estática e não oferece regras de reescrita de servidor. Por isso, cada página HTML conhecida foi configurada individualmente. O arquivo `404.html` cobre caminhos sem arquivo correspondente. Arquivos estáticos acessados diretamente (por exemplo, imagens em `/assets/`) não são redirecionados por esta solução; o bloqueio descrito aplica-se às páginas HTML.
