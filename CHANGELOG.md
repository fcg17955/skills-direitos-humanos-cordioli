# Registro de versões

Cada versão diz a data, o que mudou e a data em que as fontes foram relidas. O número tem três partes: a primeira muda quando o método muda a ponto de o trabalho feito pela versão anterior precisar de revisão; a segunda, quando entra regra ou programa novo; a terceira, quando se corrige erro ou se atualiza fonte.

## Versão 1.1.2, de 28/12/2026

O catálogo de instalação pelo Claude Code, `.claude-plugin/marketplace.json`, ganhou o campo `renames`, que liga o nome antigo do pacote, `peticao-cidh`, ao atual, `peticao-cidh-cordioli`. A documentação do Claude Code (https://code.claude.com/docs/en/plugins/host-marketplace) prevê esse campo para que o pacote instalado pelo nome antigo passe a carregar pelo novo, em vez de dar erro de pacote não encontrado. O campo não alcança o nome do próprio catálogo, que mudou na versão 1.1.1, de modo que vale ainda o aviso daquela versão: quem registrou o catálogo pelo nome antigo registra-o de novo, com os comandos do README. O catálogo passou no validador do Claude Code (`claude plugin validate`), e a skill, no validador do formato Agent Skills (`skills-ref`, https://agentskills.io/specification). A skill não mudou, e as fontes não foram relidas nesta versão.

## Versão 1.1.1, de 28/12/2026

O repositório passou a chamar-se `skills-direitos-humanos-cordioli`, e o pacote de instalação pelo Claude Code, `peticao-cidh-cordioli`, para que o arquivo baixado leve o sobrenome do autor, como já o leva a pasta da skill. O GitHub redireciona o endereço antigo, ao passo que quem instalou pelo Claude Code registra o catálogo de novo, com os comandos do README. A apresentação do autor ficou igual à do perfil e passou a indicar os outros dois repositórios. Na skill, duas palavras foram trocadas, sem mudança de método: "dono da conta" no arquivo do envio e "forma adotada" em uma mensagem do conferidor. As fontes não foram relidas nesta versão.

## Versão 1.1.0, de 07/12/2026

A skill e os três programas foram reescritos nos pontos atingidos por uma revisão adversarial independente, cujos apontamentos foram conferidos um a um na fonte. Na skill, a exceção ao esgotamento dos recursos internos e o prazo razoável ganharam caminho próprio, da fase B ao quadro do caso; o recurso extraordinário e a ação de reparação só contam como via esgotada quando podiam remediar a violação; entraram a petição apresentada por terceiro, a triagem de urgência das medidas cautelares, a exceção de duplicação do art. 33.2.b do Regulamento, a distinção entre documento juntado e fato provado, a proteção da testemunha sob risco e ajustes de procedimento. Nos programas, o conferidor recusa opção desconhecida, exige o quadro e o limite medido no modo de envio, mede a cobertura do relato e grava a cópia limpa; o índice dos anexos devolve a pendente o anexo cujo arquivo mudou; o renumerador não grava nada se houver remissão sem destino. O ensaio `tests/teste_regressao.py` foi refeito, com trinta e cinco conferências. Os artigos do Regulamento, o Digesto de decisões sobre admissibilidade e os parágrafos dos precedentes citados foram relidos em 07/12/2026.

No mesmo dia, o repositório recebeu o arquivo CITATION.cff, com os dados para citar as skills, que o GitHub mostra no botão "Cite this repository", e a versão foi marcada como publicação (release) no GitHub.

Ainda no mesmo dia, a publicação da versão recebeu o arquivo `.zip` da skill, pronto para o envio ao aplicativo do Claude. O README passou a explicar a instalação no Codex e o que a documentação da OpenAI diz sobre o ChatGPT.

## Versão 1.0.1, de 07/12/2026

O SKILL.md passou a citar a skill de agravo em recurso extraordinário pelo nome novo, `agravo-re-stf-cordioli`. O método não mudou.

No mesmo dia, o repositório passou a aceitar relatos de erro e propostas de alteração, nas condições do `CONTRIBUTING.md`, e o README ganhou a seção "Colaboradores".

## Versão 1.0.0, de 07/12/2026

Primeira publicação da skill `peticao-cidh-cordioli`, com os programas `conferir_peticao.py`, `indice_anexos.py` e `renumerar.py`. Os artigos do Regulamento da Comissão Interamericana de Direitos Humanos foram lidos em 07/12/2026, e os parágrafos das sentenças da Corte Interamericana de Direitos Humanos, conferidos em 03/12/2026.

No mesmo dia, sem mudança no método da skill, o repositório recebeu o ensaio `tests/teste_regressao.py`, que roda os três programas sobre um caso fictício, este registro de versões e, no README, as seções sobre o sigilo dos autos, o ensaio e as versões.
