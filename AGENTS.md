# Instruções para o Jules (e qualquer agente de código)

Leia este arquivo inteiro antes de qualquer tarefa neste repositório. Ele vale junto com o `CLAUDE.md` e o `README.md`.

## Como o trabalho funciona aqui
- Você recebe tarefas por issue com a etiqueta `jules`. Faça só o que a issue pede, nada a mais.
- Toda entrega é revisada pelo Claude. PR que mexe em `publicar`, `criar_resposta`, `publicar_resposta`, `tarefa_postar`, `tarefa_responder`, `.github/workflows/` ou uso de secrets só entra com o merge do dono.
- **Nunca desfaça, reverta ou sobrescreva commits de outra pessoa na sua branch.** Se o Claude ou o dono commitou na branch do seu PR, aquele código é o que vale. Não reenvie a sua versão antiga.
- Se pedirem ajuste em comentário do PR, aplique o ajuste de verdade num commit novo. Se não conseguir, responda no PR dizendo o que faltou. Nunca reenvie o mesmo código como se fosse o ajuste.
- Um PR por tarefa. Só os arquivos que a tarefa pede. Nunca deixe arquivos temporários (scripts de teste, saídas, rascunhos) no commit.
- Antes de afirmar que algo falta ou está errado, confira no código. Não exagere a gravidade.

## Regras do robô
- Só API oficial da Meta. Nada de curtir, seguir, mandar DM ou comentar em post de outras pessoas.
- O robô roda na branch `main` e commita a própria memória (`state.json`, `respostas_log.jsonl`, `inspiracoes_estado.json`, `token_renovado_em.txt`, pasta `dados/`). **Nunca edite esses arquivos.**
- Números de configuração ficam só no dicionário `PADRAO` do `bot.py` (ou nas Variables do GitHub). Nunca fixos no meio do código.
- Funcionalidade nova chega desligada por uma chave no `PADRAO`.
- Qualquer falha de serviço externo (Shopee, IA, Apify) vira só log: nunca derruba a rodada.
- Minutos do GitHub Actions são contados: nada de `sleep` longo nem passo que deixe a rodada mais lenta.
- `shopee.py` não importa o `bot.py` (o bot roda como `__main__`); passe o que precisar por parâmetro.

## Segurança e anonimato
- Nunca escreva, mostre ou commite senhas, tokens ou chaves, nem em log ou relatório.
- Nenhum nome real ou dado pessoal do dono em código, log, commit ou relatório.

## Antes de entregar
- Rode `python -m py_compile` em todo `.py` alterado.
- Textos e relatórios em português do Brasil, linguagem simples, sem travessões.

## Pastas suas
- `jules/diario/AAAA-MM-DD.md`: relatório diário.
- `jules/seguranca/AAAA-MM-DD.md`: relatório semanal de segurança.
- `jules/fila/fio-*.json`: fios da estratégia de fio (só crie arquivos novos; quem marca `"aprovado": true` é o Claude). Formato: `id`, `aprovado`, `partes` (5 a 8 itens com `texto`, `midia` "produto" ou "nenhuma", `link` true/false) e `produto` (`itemId`, `imageUrl`, `offerLink`). Fio da fila nunca leva #publi (decisão do dono, 09/12/2026).
- Fios: só às vezes com foto do produto (mais ou menos 1 a cada 3). O robô já sorteia a foto quando o fio não pede; não marque `"midia": "produto"` em todos.
- Fio afiliado autônomo (quando não há fio aprovado na fila): o robô monta sozinho a partir do produto (produto primeiro, só com assunto claro). Formatos em rotação: rápido, médio e complexo (arco de novela). Regras de escrita (decisão do dono, 09/12/2026): texto de gente, não de IA — nada de "não era X, era Y", nada de fechamento de uma linha repetido, nada de tríade forçada, nada de abertura encenada, nada de palavra de vendedor, ritmo variado (frase curta e depois uma longa que respira), detalhe concreto com número ou valor; cada fio tem um gatilho dominante do Sexy Canvas (sete pecados capitais mais criança interior) que nunca aparece no texto; o produto entra como um passo da rotina dentro de uma jornada em várias etapas, nunca como assunto do fio — um fio pode ser só um capítulo, e a série continua no state (mesmo assunto, próximo passo, até o teto de capítulos). Sem #publi em fio e sem falar de link no texto do fio.
- Diretriz do link no fio afiliado (decisão do dono, 09/12/2026): história primeiro, link depois, no capítulo certo, nunca no gancho. O primeiro fio da jornada NUNCA traz link nem menção a link. O link só aparece a partir do capítulo 2 da série, quando a série chega no passo do produto e já passou um dia (24h) desde o início da série, de preferência quando o capítulo anterior gerou engajamento (resposta ou views no patamar de link). Ele sai como resposta ao primeiro post do fio, nunca dentro do texto do fio, e só uma vez por série. Se o capítulo anterior não teve engajamento medido, o link fica adiado para o próximo capítulo.
- Voz dos fios e carrosséis (decisão do Kalebe, 13/10/2026): quem fala é a Lorena, mulher adulta. Nunca escreva como se ela fosse homem (proibido: "virei o cara mais útil do rolê", "no meu bolso", "minha barba", "como todo homem"). Produto de público masculino: ela INDICA para os meninos, falando com eles ("meninos, vcs já viram esse canivete?", "todo cara devia ter um desse no carro, sério"). Produto unissex: primeira pessoa no feminino ("virei a mais organizada da casa"). Não invente namorado, marido ou parente para justificar a indicação.
- `carrosseis/rascunhos/car-*.json`: rascunhos de carrossel, só quando a issue pedir. Siga o formato da fila (`carrosseis/fila/`), sempre com `"aprovado": false`. Nunca escreva em `carrosseis/fila/`: quem gera as artes, aprova e coloca na fila é o Claude.
