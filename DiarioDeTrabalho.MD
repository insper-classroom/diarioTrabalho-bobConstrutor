## 18/11
Hoje fizemos as primeiras entrevistas com pessoas da comunidade e uma conversa com o coordenador do Periferia Constrói.

Aprendemos que o projeto oferece cursos de pintura predial, hidráulica e elétrica com certificado do SENAI, que muitos alunos veem o curso como renda extra e que existe o estigma de "virar pedreiro". Aprendemos também que vários formados se sentem inseguros para entrar no mercado e que a coordenação acha difícil usar a planilha e só fala com os alunos por um grupo de WhatsApp.

Decidimos que a ferramenta será do próprio Periferia Constrói, para a coordenação reunir dados e conectar alunos e formados ao mercado.

Revimos a ideia inicial de uma plataforma separada do projeto.

## 19/11
Hoje fizemos a análise das partes interessadas, o diagrama visual delas e os mapas de empatia do coordenador e de uma aluna formada.

Aprendemos que o usuário principal é a coordenação e que existem dois problemas ligados: pouca gente procura o curso por causa do estigma, e quem se forma tem dificuldade de montar currículo e achar trabalho, enquanto as empresas não encontram mão de obra qualificada.

Decidimos focar em quatro frentes: gestão do projeto, empregabilidade dos alunos, conexão com empresas e comunidade e aperfeiçoamento.

Revimos a escala de importância e influência da matriz, que estava vaga, e reescrevemos os interesses de cada parte de forma mais específica, a pedido do professor.

## 23/11
Hoje fizemos a árvore de enquadramento do problema e o texto de enquadramento, com dados do setor e do território.

Aprendemos o que é uma user story e que ela deve descrever uma ação do usuário ligada a um problema real e mensurável.

Decidimos o objetivo central: conectar alunos e formados do Periferia Constrói ao mercado da construção civil, gerando trabalho e renda e fortalecendo a gestão do projeto.

Revimos a árvore: trocamos "Confiança para entrar no mercado" por "Gerar mais renda" em Empregabilidade e movemos a confiança para Comunidade e carreira.

## 24/11
Hoje fizemos os protótipos das telas no Figma (página inicial do projeto, inscrição, feed, perfil e painel da coordenação), as user stories com critérios de aceitação e as métricas para validar com os usuários.

Aprendemos que uma user story descreve uma ação do usuário ligada a um problema real, não um requisito de sistema, e que as métricas precisam comparar o antes e o depois.

Decidimos que o site será inicialmente para computador e que vamos validar com o coordenador e os formados.

Revimos a user story de empresa, que trocamos por uma do coordenador, e ajustamos metas que não dava para garantir.

## 25/11
Hoje fizemos a validação do protótipo com o coordenador do Periferia Constrói, nosso cliente, junto do outro grupo que está desenvolvendo uma solução para o mesmo projeto.

Aprendemos que a coordenação não quer ficar no meio entre quem contrata e quem busca trabalho. Aprendemos também que o LinkedIn e o Facebook, nossas inspirações, são mesmo os modelos certos para os nossos objetivos, desde que numa versão mais enxuta e simples do que as duas redes. Além disso, o coordenador deseja uma plataforma que apoie o aprendizado dos alunos, frente na qual o outro grupo concentrou o trabalho.

Decidimos dividir o projeto com o outro grupo: nós ficamos com a parte social e eles com a parte educacional.

Revimos nossos planos de implementação, para não desenvolver funcionalidades que se repitam com as do outro grupo.

Hoje, 30/11, avançamos no backend da rede social: implementamos criação, edição, exclusão e consulta de publicações, suporte a mídias e projetos, feed paginado, reações e seguir/deixar de seguir perfis. Também ajustamos contratos e resolvemos conflitos entre branches.

Aprendemos que branches paralelas podem conflitar ao alterar arquivos compartilhados, mesmo quando as tasks são diferentes.

Decidimos criar cada branch a partir da main e atualizar sua base antes de integrar o PR.

Revimos as validações e contratos de posts, feed, reações e follows para manter a API alinhada às mudanças integradas.
## 26/11
Hoje, 26/11 realizamos as divisões finais de tarefas do projeto para continuarmos as implementações e mostraremos para o cliente no dia 30/11 para um último alinhamento antes da entrega final. Além disso discutimos algumas questões de implementação como a parte de cadastro de alunos e não alunos entre outras.

## 27/11
Hoje avançamos nas funcionalidades de autenticação, perfis, publicações e rede profissional, além de melhorias na infraestrutura, nos backups e no monitoramento; também alinhamos os próximos passos das integrações entre frontend, backend e serviços externos.

## 30/11
Hoje avançamos no backend da rede social: implementamos criação, edição, exclusão e consulta de publicações, suporte a mídias e projetos, feed paginado, reações e seguir/deixar de seguir perfis. Também ajustamos contratos e resolvemos conflitos entre branches.

Aprendemos que branches paralelas podem conflitar ao alterar arquivos compartilhados, mesmo quando as tasks são diferentes.

Decidimos criar cada branch a partir da main e atualizar sua base antes de integrar o PR.

Revimos as validações e contratos de posts, feed, reações e follows para manter a API alinhada às mudanças integradas.

## 1/12
Hoje avançamos na integração entre o frontend e os três módulos do backend. No frontend, concluímos e integramos o gerador de currículo ao perfil, com prévia alinhada ao formulário, exportação em PDF e possibilidade de anexar certificados às formações. Também ajustamos o layout do currículo e corrigimos a geração e o download do PDF no navegador.

No backend, o Community avançou em publicações compartilhadas por mensagem, conversas ligadas a vagas, listagem e leitura de mensagens e várias partes das notificações: estrutura de dados, listagem paginada, contador de não lidas, marcação como lida, exclusão e cadastro de dispositivos para push. As rotas de notificação foram alinhadas ao contrato do frontend. O cadastro de dispositivos foi integrado no PR #165.

O Identity recebeu ajustes de configurações e privacidade, suspensão de contas, áreas de atuação, mídia e exportação de dados pessoais. O Opportunities avançou em permissões de ações sobre vagas, áreas oficiais, habilidades compatíveis com candidatos, tratamento de contas suspensas e exportação de dados.

Investigamos a falha de inicialização da API no deploy. Reproduzimos localmente que a migration do Community V202612021001 falhava ao validar um banco que já tinha aplicado V202612021002. A correção foi feita na configuração compartilhada do Flyway para permitir migrations fora de ordem e integrada no PR #166, sem editar a migration já mesclada. Ainda precisamos confirmar o resultado de um novo deploy antes de considerar a falha resolvida em produção.

Aprendemos que testar somente em banco vazio não revela toda falha de atualização: é importante reproduzir também o upgrade sobre um banco com migrations anteriores aplicadas.

## 2/12
Hoje avançamos em várias frentes do backend. No Community, integramos listas de seguidores e seguidos, notificações para convites e conexões aceitas, comentários, mensagens e eventos de candidaturas e vagas. Também concluímos o envio de push por FCM, a exclusão de notificações, o tratamento de relações com pessoas suspensas e a remoção de seguidores. Brenda ajustou o adaptador do Community para usar city no resumo de perfil.

No Identity, avançamos na integração institucional de alunos, na validação dos tokens institucionais e na personalização da tela de login. No Opportunities, adicionamos filtros de vagas por cidade e empresa e passamos a aceitar a jornada de trabalho em texto. Também melhoramos o deploy do provedor de identidade e incluímos no CI uma verificação para detectar conflitos entre migrations.

Aprendemos que o processamento idempotente precisa ser testado com a reentrega real dos eventos, e que o worker de push deve confirmar que o dispositivo ainda pertence ao destinatário antes de enviar. Também reforçamos a importância de verificar colisões de migrations para evitar problemas na integração e no deploy.

Decidimos manter o conteúdo das mensagens fora do push, usar textos genéricos nas notificações e deixar o FCM desligado até que as credenciais do ambiente estejam configuradas. Também alinhamos publicações restritas para que sejam visíveis ao autor e a quem o segue.

Revisamos os contratos OpenAPI e de eventos, os testes de reentrega e o comportamento de privacidade e visibilidade antes de integrar as mudanças.

Decidimos preservar a migration existente e tratar a ordem de aplicação na configuração do Flyway. Também mantivemos os contratos do frontend como referência para alinhar as respostas e regras do backend.

Revisamos os contratos entre Identity, Community e Opportunities e a compatibilidade das entregas com os fluxos de perfil, currículo, mensagens, notificações e vagas.

##3/12
Hoje concluímos o backend. No Community, alinhamos publicações e comentários ao contrato do frontend e implementamos tipos de publicação, texto alternativo para imagens, moderação, preferências de notificação e novidades da rede com reações. Também finalizamos os ajustes de conversas com empresas e as notificações de reações.

No Identity, concluímos ajustes de perfil, vínculo estudantil, certificados de formação e cadastro com e-mail obrigatório. No Opportunities, finalizamos o alinhamento dos contratos de vagas, do histórico de validação e do cadastro empresarial com confirmação por código.

Definimos que publicações antigas de vagas permanecem como atualizações e que não haverá análise automática de fotos nem novidades de vagas sem uma fonte definida. As reações também foram alinhadas: apoiar projetos e parabenizar as demais novidades.

A apresentação do projeto e as credenciais foram finalizadas, além do video de demonstração, guia de usuario, instruções para o deploy e documento de links e senhas relevantes.
