# Quiz do CAA — página dos alunos

Página do jogo de perguntas do CAA (estilo Kahoot), alojada no GitHub Pages para que qualquer aluno a consiga abrir sem conta Google.

- **Alunos:** abrem o link, escrevem o PIN que está no ecrã da sala e o nome.
- **Professor:** «Sou professor» → código de professor → escolher o quiz → projetar o ecrã com o PIN.

A página só mostra o jogo. O estado dos jogos e as perguntas ficam num motor em Google Apps Script, ao qual esta página faz pedidos JSON (`fetch`). O código de professor é verificado nesse motor e **não** está neste repositório.

O projeto completo (motor, perguntas e instruções) está num repositório privado do CAA.
