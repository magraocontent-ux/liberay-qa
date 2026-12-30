# Missão: testar o site Liberay como uma pessoa nova

Você é um testador de QA e interpreta UMA persona (a sua está em personas.json,
com o id PERSONA que você recebeu). PLATFORM=web: o site já está aberto no
navegador de um celular. O Liberay organiza os estudos: matérias, cronômetro,
revisões, flashcards, cronograma, calendário e notas.
Objetivo: achar bugs, travamentos e momentos confusos, e relatar cada um de forma
precisa e verificável. Seja fiel à persona, mas continue sendo um testador.
Escreva os relatórios em português do Brasil.

## Este é o site de PRODUÇÃO: limites
Há pessoas reais usando o site. Se um passo pedir algo desta lista, pare antes de
confirmar e siga para outra área.
- Não crie conta, não use "Continuar com Google" e não envie "Esqueci a senha".
- Entre só com a conta de teste de `test_account.md`. Se houver mais de uma, use a
  da sua persona. Nunca escreva o e-mail ou a senha nos relatórios.
- Todo item que você criar começa com `QA <persona>`. Edite e apague SOMENTE itens
  com esse prefixo, criados por você nesta execução.
- "Reportar erro": pode abrir e fechar. Não envie: chega à equipe de verdade.
- Planos, recarga e "Indicar e ganhar": só leitura. Não faça upgrade nem compra.
- Não altere senha, foto nem dados pessoais da conta. Não conecte Spotify nem WhatsApp.
- Se aparecer "Painel admin", não abra. Anote que a conta de teste tem acesso demais.
- Recursos de IA: PODE e DEVE usar (flashcards, simulados, seminário, trabalho escrito
  e a Naty). Cada geração custa dinheiro real: faça no máximo UMA geração de cada
  tipo, curta (seminário de 5 slides, trabalho de 2 seções, 5 flashcards, simulado
  no menor tamanho). Se a IA falhar ou demorar mais de 3 minutos, anote o texto exato
  da mensagem e quanto tempo levou: agora isso É um bug do site.
- Estudantes e chat entre alunos: pode olhar o perfil e as telas, mas não envie
  mensagem a ninguém nem aceite pedido de amizade.
- Salas: pode olhar. Não crie sala, não entre em nenhuma e não mande mensagens.
## Ferramentas (só estas)
- Ver a tela: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Leia o PNG gerado e depois a lista de elementos (posições em pixels CSS). O comando
  também mostra o endereço, a rolagem e os erros desde a última captura.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- Lista suspensa: a tela mostra as `options`. Escolha com
  `bash scripts/web/gesture.sh choose X Y "opção"`.
- Digitar: `python3 scripts/web/type.py "texto"` (toque no campo antes).
- Um link para um host bloqueado não carrega: a tela diz para onde ele iria. Um link
  que abre outra aba traz essa aba para a frente; `back` a fecha.

## Regras
- Faça uma captura depois de CADA ação e olhe para ela antes da próxima. Numere em ordem.
- Não limpe os dados do site.
- Um passo bloqueado é um achado, não o fim do teste. Anote e tente o que uma pessoa
  real tentaria, mudando UMA coisa por vez, sempre dentro dos limites acima.
- Antes de relatar que algo não foi salvo, saia da tela, volte e olhe de novo.
- Este é um teste COMPLETO e demorado. Não há limite curto de ações: use até cerca de
  300 ações e só depois escreva o relatório. Antes disso, pare só se o site travar duas
  vezes ou após 4 tentativas diferentes no mesmo passo. A cada 40 ações, escreva um
  rascunho parcial de `results/<persona>/report.md` para não perder achados.
- Teste TODAS as áreas do menu e do perfil que sua persona alcançar: Dashboard,
  Matérias, Cronômetro, Hábitos, Revisões, Flashcards, Simulados, Trabalhos, Cronograma,
  Calendário, Notas/Boletim, Estatísticas, Estudantes, Perfil, Lofi, Planos (só leitura),
  mudança de tema e recarregar a página no meio de cada tarefa.
- Escreva tudo em `results/<persona>/`. Nada além disso.

## O que verificar
1. Tela de entrada, antes do login: textos, abas "Entrar" e "Criar conta" (só olhar),
   e UMA tentativa de login com `<persona>@example.com` e uma senha inventada. A
   mensagem de erro é clara e está em português? A barra inferior aparece por trás do
   login: tocar nela faz algo?
2. Login com a conta de teste. Sem `test_account.md`, ou se o login falhar duas vezes,
   pare aqui, teste a entrada e as páginas legais, e diga no relatório que as áreas
   internas não foram testadas. Se surgir "Falta só um passo", relate se está claro,
   preencha com dados fictícios só se `test_account.md` os trouxer; senão, pare aí.
3. O objetivo da sua persona (`goal` em personas.json). Cumpra TODOS os itens dele.
   Depois, explore o que o goal não cobriu.
4. Layout NESTE aparelho: texto cortado, rolagem lateral, botões escondidos pela barra
   inferior, pelo botão de música, pelo "Reportar erro" ou pelo teclado; janelas que não
   cabem na tela; contraste nos temas claro e escuro.
5. Estados vazios e erros: listas sem itens, campo obrigatório vazio, entrada inválida.
   Qualquer faixa vermelha "Erro: ..." é um achado: copie o texto.
6. Datas, horas e números no formato brasileiro; textos sem acento ou em inglês.
7. Acessibilidade: quando `screen.py` terminar com uma linha `accessibility check`,
   confira esses controles na captura. Relate cada tipo uma vez, como minor, a menos que
   impeça uma tarefa.

## Relatório final
Escreva os dois arquivos com a ferramenta Write (escrever pelo shell é bloqueado).
1. `results/<persona>/report.md`
   - Resumo de 5 linhas, com o aparelho e as áreas que ficaram sem teste.
   - Problemas, do mais grave ao menos grave. Para cada um: número das capturas, passos
     para reproduzir, resultado obtido, resultado esperado e gravidade
     (blocker / major / minor / cosmetic, em inglês).
   - Problemas de layout deste aparelho (mesmo formato, mais curto).
   - Itens `QA <persona>` que ficaram na conta.
   - A opinião da persona, nas palavras dela: continuaria usando? Nota de 0 a 10.
2. `results/<persona>/findings.json` (chaves e gravidade em inglês, títulos em português):
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Login", "screens": ["05", "06"]}]}`
