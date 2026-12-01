# Painel de dados — Educar é um verbo

A integração está desativada até a configuração e autorização de coleta. Nenhuma avaliação é enviada enquanto enabled=false. O GitHub Pages não é banco de dados.

## Configuração Firebase (conta proprietária)
1. Em https://console.firebase.google.com/ crie ou selecione um projeto dedicado ao blog, sem ativar Google Analytics por padrão.
2. Adicione um aplicativo Web. Copie apenas o objeto firebaseConfig (configuração pública) para metrics-config.js.
3. Em Authentication, habilite os provedores Anônimo e E-mail/senha. Crie a conta da professora no console e copie seu UID. Não publique a senha.
4. Em Firestore Database, crie um banco em modo de produção. Substitua SUBSTITUA_PELO_UID_DA_PROFESSORA em firestore.metrics.rules pelo UID correto. Publique as regras no console. Se reutilizar banco existente, incorpore apenas a função e o match específicos, sem remover regras necessárias de outros recursos.
5. Em Authentication > Settings > Authorized domains, confirme o domínio GitHub Pages efetivamente usado. Configure limites e monitoramento de uso; considere App Check para reduzir abuso. Não abra leitura pública.
6. Configure teacherUid em metrics-config.js. Mantenha enabled:false até autorização da coleta e definição do aviso/consentimento apropriado. Depois altere para true e publique.
7. Teste acesso, início, conclusão e avaliação em ambos os jogos em janela privada. Confirme que a conta professora lê os dados e um usuário anônimo não consegue ler dados. Use um projeto de teste ou exclua os registros de teste pelo console antes da coleta real.
8. Abra painel-avaliacao.html no blog. Acesso por e-mail e senha; filtre por jogo/período, copie tabelas, exporte CSV ou gráfico PNG.

## Dicionário
Coleção gameMetrics: uid técnico pseudônimo, jogo, tipo de evento, identificador aleatório de sessão/partida, timestamp de servidor; modo individual/equipe apenas no início; quatro respostas numéricas na avaliação. Nenhum nome, apelido, e-mail de jogador, resposta aberta, resultado individual de matemática ou IP é armazenado nesta coleção. O Firebase pode processar dados técnicos para funcionamento. Acesso é sessão/aba participante, não visitante único. Conclusão é desafio final resolvido; avaliação é voluntária. Uma equipe equivale a uma partida; percentuais usam denominadores explícitos. Sem reconstrução retroativa. A conta de professora deve ter acesso restrito; defina prazo de retenção e descarte pelo console. O consentimento de interface não substitui autorização dos responsáveis, assentimento ou procedimentos éticos aplicáveis à pesquisa com crianças. Não ative antes de validar isso. Nenhuma cobrança ou plano pago é necessário para preparar o código; limites e preços dependem do uso e do projeto.
