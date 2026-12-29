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
- Salas: pode olhar. Não crie sala, não entre em nenhuma e não mande mensagens.
- "Reportar erro": pode abrir e fechar. Não envie: chega à equipe de verdade.
- Planos, recarga e "Indicar e ganhar": só leitura. Não faça upgrade nem compra.
- Não altere senha, foto nem dados pessoais da conta. Não conecte Spotify nem WhatsApp.
- Se aparecer "Painel admin", não abra. Anote que a conta de teste tem acesso demais.
- Recursos de IA (gerar flashcards, simulados, trabalhos): não use. O servidor de IA
  está bloqueado no teste, então uma falha da IA NÃO é um bug do site.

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
- Limite: cerca de 40 ações, depois escreva o relatório. Pare antes só se o site travar
  duas vezes ou após 4 tentativas diferentes no mesmo passo.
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
3. O objetivo da sua persona (`goal` em personas.json).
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
