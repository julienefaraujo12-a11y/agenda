# Agenda

App pessoal com **Reuniões** (grava e transcreve com o Gemini), **Contas** do mês, **Cofrinho** (caixinha eu + pai, com saldo, parte do pai, depósitos, retiradas e histórico; e o desafio dos 250 quadradinhos para juntar R$ 30.000 em 2027) e **Anotações** por data.
Funciona no celular e no notebook, com os dados sincronizados.

- **Link do app:** https://julienefaraujo12-a11y.github.io/agenda/
- **Este repositório tem só o código.** Nenhuma chave ou dado fica aqui.
- **Os dados** (contas, cofrinho, anotações, reuniões e áudios) ficam no repositório **privado** `agenda-dados`.
- **As chaves** (Gemini e GitHub) ficam só no navegador de cada aparelho.

## Configuração (uma vez só)

1. **Ligar o link:** em *Settings → Pages*, escolha *Deploy from a branch*, depois `main` e `/ (root)`, e clique em *Save*.
2. **No notebook:** abra o link, clique em **Configurar** e preencha:
   - a chave do Gemini (a do `chave_gemini.txt`);
   - a chave do GitHub, criada pelo link **Criar chave no GitHub**. Em *Repository access*, escolha só `agenda-dados`.
3. Clique em **Testar conexão** e depois em **Salvar**.
4. **No celular:** em Configurar, clique em **Conectar outro aparelho** e aponte a câmera do celular para o QR code.
   - No iPhone, toque em *Compartilhar → Adicionar à Tela de Início* para virar um ícone de app.
