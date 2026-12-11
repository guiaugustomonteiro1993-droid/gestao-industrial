GESTÃO INDUSTRIAL — protótipo inicial

Conteúdo:
- index.html: interface web responsiva para celular.
- firestore.rules: proposta de regras de segurança para o esquema usado no protótipo.

IMPORTANTE:
1. O app usa Firebase Authentication com usuário convertido para:
   <usuario>@gestaoindustrial.app
   Exemplo: lucas.henrique@gestaoindustrial.app
   Isso só funciona se as contas de Authentication tiverem exatamente esses e-mails.
2. Os documentos em Firestore /users precisam ter ID igual ao UID de Authentication e os campos:
   name (string), username (string), role ("supervisor" ou "leader"),
   sector (string), active (boolean true).
3. Setores/linhas implementados:
   Espiralada GN: Linha 8 a Linha 12
   Flat: Linha 1, Linha 2, PVC 1, Capa Mola 1
   Trançada: Linha 1, Linha 2, Linha 3
   PU Steel: Linha 1, Linha 2
4. A interface consulta a coleção /productions e grava:
   sector, line, shift, productionKg, scrapKg, notes, createdBy,
   createdByName, createdAt.
5. As regras precisam ser revisadas e publicadas no Firebase antes de uso real.
   Faça testes com cada perfil. Não use dados operacionais reais antes da validação.
6. Para publicar como site/PWA e instalar pelo Chrome Android, é necessário hospedar
   em HTTPS. Este ZIP ainda NÃO é um APK e NÃO está publicado.
7. O protótipo não inclui ainda gestão de usuários, cadastro de linhas no painel,
   exportação PDF/Excel, edição de lançamentos ou relatórios por período.
8. Faça deploy somente após revisar autenticação, regras, índices e testes.
