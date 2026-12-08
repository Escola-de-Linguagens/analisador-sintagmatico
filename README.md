# Analisador Sintagmático · página de testes

Página estática para a Especialista Linguística testar o analisador sintagmático.

- Endereço: https://escola-de-linguagens.github.io/analisador-sintagmatico/
- As análises-modelo funcionam sem código de acesso.
- Frases novas são enviadas a um Worker da Cloudflare, que guarda a chave do modelo e as regras de análise. Este repositório não contém chaves nem o prompt.
- Toda análise gerada é uma **Análise Candidata** e precisa da revisão da especialista.

A página é publicada a partir do repositório privado do projeto (`deploy/pages/index.html`).
