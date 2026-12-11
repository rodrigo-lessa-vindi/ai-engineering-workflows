# Padrões de código (geral)

> Ponto de partida: ajuste às convenções reais do time.

- Nomes descrevem intenção; evite abreviações e nomes genéricos (`data`, `helper`, `manager`).
- Funções e métodos pequenos e com uma única responsabilidade; extraia quando precisar de comentário para explicar um bloco.
- Comentários explicam o **porquê**, não o **o quê**. Sem código comentado.
- Sem duplicação: extraia na terceira repetição, não antes.
- Sem números e textos mágicos: use constantes nomeadas ou configuração.
- Não faça mudanças fora do escopo da tarefa (refatorações oportunistas viram tarefa própria).
- Segredos e credenciais nunca entram no repositório; use variáveis de ambiente ou cofre de segredos.
- Valide toda entrada externa na borda do sistema.
- Aplique as regras específicas de cada linguagem em `csharp-standards.md` e `typescript-standards.md`.
