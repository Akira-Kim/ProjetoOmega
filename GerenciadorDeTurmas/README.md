Gerenciador de Turmas
1 de dez. de 2026 · @Akira
App desktop para professores planejarem aulas, acompanharem turmas e registrarem o dia a dia da sala, com dados locais e a intenção de virar um app para celular.
Status: versão 1.05, em uso real · próxima etapa: v1.1 e depois o app para celular · nome final planejado: MelhorProfessor.
O que é
O Gerenciador de Turmas nasceu de necessidades reais de sala de aula: montar o calendário do período, respeitar feriados, remarcar aulas sem bagunçar o restante, saber o que já foi estudado ou dado, e guardar notas, observações e relatórios dos alunos.
É um aplicativo desktop, com dados locais (SQLite), pensado para o professor usar no dia a dia. Não há conta, servidor nem web: o app é pessoal, de um único professor.
Faz parte do Projeto Omega, ecossistema pessoal de ferramentas educacionais e IA, desenvolvido por Akira.
Novidades da versão 1.05
A 1.05 reúne as mudanças feitas depois da 1.0, todas no calendário da aba Gerenciar:
• Aula extra: adiciona uma aula em uma data específica de uma turma, sem gerar as demais. O app avisa quando a data cai fora dos dias da turma, em feriado ou fora do período, e recusa data repetida.
• Excluir aula específica: lixeira em cada aula, com confirmação. Se a aula já tem conteúdo ou notas, o aviso diz que eles serão apagados.
• Restaurar aulas excluídas: botão que libera as datas apagadas e recria as aulas que faltam.
• Regeneração mais segura: ao cadastrar feriado ou recesso, o app não recria aulas excluídas e não apaga aulas extras.
• Correção de layout: o aviso de confirmação de exclusão não aparece mais como um bloco cinza.
Banco de dados: a 1.05 acrescenta a coluna avulsa em aulas e a tabela aulas_excluidas. Elas são criadas sozinhas na primeira abertura, e nada do que já existia é alterado. Antes de atualizar a partir da 1.0, faça o backup pela aba Gerenciar.
Funcionalidades que existem hoje
Calendário e planejamento
• Visão Semana (grade com navegação anterior, próxima e Hoje) e visão Mês (bolinhas por dia e resumo ao clicar).
• Turmas com dias da semana, data de início e data de fim, e geração automática das aulas no período.
• Feriados oficiais do Brasil (biblioteca holidays) e eventos manuais: feriado, recesso, evento, reposição e monitoria. Feriado e recesso bloqueiam a geração de aulas naquele dia.
• Remarcação de aula: se a nova data já tem aula da mesma turma, a conflitante e as seguintes são empurradas para a próxima data válida.
• Aula extra: adiciona uma aula em uma data específica de uma turma, sem gerar as demais. O app avisa quando a data cai fora dos dias da turma, em feriado ou fora do período, e recusa data repetida.
• Excluir aula específica, com confirmação. A data fica registrada para a regeneração não recriar a aula, e o botão Restaurar aulas excluídas desfaz isso.
• Excluir turma e excluir evento.
Aula a aula
• Situação: planejada, estudada, dada.
• Conteúdo, links e observação da aula.
• Indicadores visuais nos cards da semana.
• Relatório da aula (texto livre ligado à aula).
Alunos
• Cadastro por turma, edição e desativação.
• Nota, coins e análise do aluno em cada aula.
• Ficha do aluno com média, coins totais e histórico aula a aula editável.
Relatórios
• Histórico de relatórios de aula e de aluno, com filtro por tipo e turma, edição e exclusão.
• Relatório do aluno a partir de um modelo (.txt, .md ou .docx, com {{dados}} opcional) e dos dados montados pelo app.
• Geração assistida pelo Gemini (opcional, com chave local) e botão Ver só os dados, que funciona sem IA.
Utilitários
• Backup do banco em data/backups/, com data e hora no nome.
• Atalho de inicialização no Windows (iniciar.bat).
Cores no calendário
Cor
Significado
Verde
Aula dada
Amarelo
Aula desta semana, ainda não dada
Cinza
Passou e não foi dada
Claro
Aulas futuras
Roxo
Feriado, recesso ou evento
Laranja
Reposição ou monitoria
Tecnologias
Camada
Tecnologia
Uso
Linguagem
Python 3.11 ou superior
Interface, regras e acesso a dados
Interface
Flet 0.86 ou superior
Telas em Python, baseadas no Flutter
Banco
SQLite (sqlite3)
Um único arquivo local, sem servidor
Feriados
holidays
Feriados oficiais do Brasil
Datas
python-dateutil
Apoio a cálculos de datas
Imagens
Pillow
Ícones
IA (opcional)
Gemini via httpx
Geração do relatório do aluno
Modelos Word
python-docx
Leitura de modelos .docx
Como funciona
• Camadas: as telas em views/ chamam as funções de models.py, que concentram as regras e o acesso ao banco (database.py). Os utilitários ficam em utils/.
• Geração de aulas: a partir da data de início, o app percorre os dias da semana da turma e pula feriados oficiais e recessos cadastrados.
• Regeneração: ao cadastrar feriado ou recesso, o app apaga as aulas ainda planejadas e vazias de cada turma e as recria. Aulas dadas, estudadas ou com conteúdo são preservadas, assim como as aulas extras e as datas excluídas.
• Aula extra: é gravada com a marca avulsa, que a protege da regeneração.
• Aula excluída: a data vai para a tabela aulas_excluidas, e a geração passa a pular essa data até o professor restaurar.
• Remarcação: a ordem das aulas segue as datas.
Modelo de dados
Todas as tabelas ficam no mesmo arquivo SQLite (data/planner.db).
• turmas: nome, disciplina, dias da semana, início, fim, cor e ativa.
• aulas: uma por turma e data, com situação, conteúdo, links, observação e a marca avulsa das aulas extras.
• aulas_excluidas: datas apagadas pelo professor, por turma.
• eventos: feriado, recesso, evento, reposição e monitoria.
• alunos: pertencem a uma turma, com o campo ativo.
• registros_aula: nota do dia, coins e análise de cada aluno em cada aula.
• relatorios: de aula ou de aluno, com título, conteúdo e data.
• configuracoes: pares de chave e valor.
Excluir uma turma apaga as aulas, os alunos e tudo que depende delas. Excluir uma aula apaga os registros dos alunos naquela aula.
Estrutura do projeto
GerenciadorDeTurmas/
├── main.py
├── database.py
├── models.py
├── requirements.txt
├── iniciar.bat
├── LICENSE
├── PLANEJAMENTO.txt
├── docs/
├── assets/                 (ícone da janela)
├── keys/                   (fora do Git)
│   └── gemini_key.txt
├── data/                   (fora do Git)
│   ├── planner.db
│   └── backups/
├── utils/
│   ├── calendar_helpers.py
│   ├── ai_client.py
│   ├── backup.py
│   └── theme.py
└── views/
    ├── semana.py
    ├── mes.py
    ├── turmas.py
    ├── gerenciar.py
    └── relatorios.py
Como rodar
cd GerenciadorDeTurmas
pip install -r requirements.txt
python main.py
No Windows, também dá para abrir com dois cliques em iniciar.bat. Requisitos: Python 3.11 ou superior, em Windows, Linux ou macOS.
Gemini (opcional): crie a pasta keys/ e o arquivo keys/gemini_key.txt com a chave em uma linha. A pasta keys/ precisa estar no .gitignore.
Dica de desenvolvimento: rode pelo terminal com python main.py, não pelo iniciar.bat. O iniciar.bat usa pythonw e esconde as mensagens de erro. Se aparecer um bloco cinza no lugar de um controle, é um erro de layout do Flutter, e o motivo aparece no terminal. Um caso comum é um controle com expand=True dentro de uma Row com wrap=True.
Versionamento e backup
• Tags de versão: v1.0 e v1.05; a próxima será v1.1. Uma branch por etapa, com commits pequenos.
• O banco não está no Git (*.db no .gitignore): voltar o código não recupera dados apagados. Faça o backup pela aba Gerenciar antes de testar mudanças que mexem em dados e guarde uma cópia fora da pasta do projeto.
Limitações conhecidas
• Desativar um aluno o tira da lista, e ainda não existe opção de reativar nem de excluir.
• Ao cadastrar feriado ou recesso, aulas planejadas e vazias que foram remarcadas à mão voltam para a data do calendário.
• Ainda não há número da aula ("Aula 5 de 18") nem total de aulas informado pelo professor.
• A cota gratuita do Gemini pode retornar o erro HTTP 429.
• Não há exportação em PDF e a interface ainda não é responsiva.
Roadmap
Feito
[x] v1.0: fundação, Gerenciar, Semana, Mês, Turmas e alunos, relatórios de aula e de aluno, backup.
[x] v1.05: aula extra em data específica.
[x] v1.05: excluir aula específica e restaurar aulas excluídas.
v1.1 — reformulação do produto (marque conforme for concluído)
[ ] Alunos: reativar e excluir.
[ ] Correções rápidas: tema aplicado em main.py, funções duplicadas em models.py e httpx repetido no requirements.txt.
[ ] Relatório do aluno sem IA integrada: botões Ver apenas os dados e Sugerir prompt com modelo, cópia automática e atalhos para o Claude e o Grok.
[ ] Numeração das aulas ("Aula 5 de 18") com total informado pelo professor, aviso grande de falta de datas (Sim ou Não) e aviso de sobra na área de avisos. Aula cancelada reduz o total e aula adiada mantém o total.
[ ] Configuração da turma: como avaliar (por aula, prova, trabalho, dever ou todos) e tipo de recompensa (coins ou nenhuma).
[ ] Provas, trabalhos e deveres com nota e foto, editáveis em Gerenciar e em Turmas.
[ ] Avaliações no relatório e na ficha do aluno, com média por tipo.
[ ] Testes, documentação e tag v1.1.
v1.2 — app para celular e executável para PC
[ ] Pasta de dados por plataforma e backup completo em .zip, com restauração pela interface.
[ ] Interface responsiva e fotos pela galeria do celular.
[ ] APK para Android e executável para Windows.
Intenção: levar o app para o celular
O objetivo é usar o mesmo código no PC e no celular, mantendo o app pessoal e offline, sem login e sem servidor. A tecnologia escolhida é o próprio Flet, que gera o app Android a partir do projeto Python. iOS exige um Mac com Xcode e fica fora do plano inicial. Confira sempre a documentação do Flet para a versão em uso, porque comandos e requisitos mudam entre versões.
O que precisa ser resolvido
Desafio
Situação hoje
Plano
Layout
Três colunas com larguras fixas e NavigationRail
NavigationBar embaixo, uma coluna por vez e Semana com um dia por vez
Pasta do banco
data/ ao lado do código, com fallback para /tmp
Usar FLET_APP_STORAGE_DATA no app empacotado e remover o fallback
Chave do Gemini
Arquivo keys/gemini_key.txt, que não vai no APK
Tirar a IA integrada: o relatório passa a ser copiado para o Claude ou o Grok
Modelo de relatório
Caminho de arquivo digitado
Modelo padrão embutido no app
Dependências
httpx e python-docx (que usa lxml)
Remover as duas
Backup
Copia o banco para data/backups/
Arquivo .zip com banco e fotos, exportado pelo compartilhamento do celular
Datas
Texto no formato AAAA-MM-DD
DatePicker
Toque
Ícones pequenos, dicas ao passar o mouse
Botões maiores e sem depender de hover
Dados em dois aparelhos
Cada aparelho tem o seu banco
Exportar e importar o backup entre PC e celular
Janela e atalho
page.window.* e iniciar.bat
Não se aplicam ao celular
Atenção ao caminho dos dados: no Flet 0.86 a pasta do app empacotado é somente leitura, e FLET_APP_STORAGE_DATA é o local permanente para dados. Ao rodar com flet run, o Flet define essa variável para uma pasta .flet/storage/data do projeto, então o banco de desenvolvimento seria outro. Para trabalhar com o banco real, use python main.py.
Como testar e gerar
• Teste rápido: instale o app Flet no celular, deixe PC e celular na mesma rede Wi-Fi e rode flet run --android, que abre o app com recarga automática.
• APK: flet build apk. Pode ser gerado no Windows, macOS ou Linux. O Flet usa o Flutter SDK, e pode ser preciso o Android SDK e o JDK (o Android Studio instala o SDK e traz um emulador). Teste sempre em um celular real, com depuração USB ativada.
• Executável para Windows: flet build windows. Só roda no Windows e exige o Visual Studio 2022 com a carga de trabalho de desenvolvimento para desktop em C++ e o Modo de Desenvolvedor ativado.
• Configuração: nome do produto, versão e ícones ficam no pyproject.toml, na seção [tool.flet].
• Distribuição: o APK pode ser instalado direto, ou publicado depois na Play Store (com taxa única de registro).
Ordem sugerida
1.  Concluir a v1.1 e criar a tag v1.1.
2.  Centralizar a pasta de dados em utils/caminhos.py.
3.  Fazer o backup .zip com restauração.
4.  Gerar o executável do PC (exige menos mudança de tela).
5.  Tornar a interface responsiva.
6.  Fotos pela galeria e permissões do Android.
7.  Gerar o APK e testar num celular real.
Privacidade
• Os dados ficam no seu computador (data/planner.db). Não há conta obrigatória nem servidor próprio do app.
• A única saída de dados para a rede, se ativada, é a chamada ao Gemini na geração do relatório do aluno. Na v1.1 essa chamada sai do app, e o único envio passa a ser o texto que o professor copia e cola numa IA, com a opção de anonimizar o nome do aluno planejada para a versão do celular.
• O app lida com dados de estudantes, possivelmente menores de idade: mantenha o backup em local seguro.
Autor
Desenvolvido por Akira Kim (Bruno), professor de Programação e Robótica, técnico em Informática (CEFET), em formação em Engenharia de Software. Projeto autodidata, construído de ponta a ponta: requisitos, modelagem, interface, regras de calendário e documentação.
• GitHub: https://github.com/Akira-Kim
• LinkedIn: https://www.linkedin.com/in/akira-bruno
Licença
Este projeto faz parte do Projeto Omega e é distribuído sob a licença Apache License 2.0. Você pode usar, modificar e distribuir o código, inclusive em projetos comerciais, desde que preserve o aviso de copyright e a licença. O texto completo está no arquivo LICENSE.
Copyright 2026 Akira Kim (Bruno)
Planejar bem a aula também é código: organização, regras claras e respeito ao calendário real.