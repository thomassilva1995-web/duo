# Duo — painel do casal

Painel HTML estático, sem servidor, sem n8n, sem API da OpenAI. A planilha privada já existente é a fonte de verdade. Os lançamentos permanecem pelo ChatGPT (projeto Duo). O painel tem permissão de **leitura**, não grava ou exclui nada.

## 1. Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `duo`). No plano gratuito, use um repositório público para GitHub Pages; somente o código estará público, não as despesas.
2. Envie `index.html` para a raiz da branch `main`.
3. Em Settings → Pages, escolha Deploy from a branch, `main` e `/ (root)`.
4. Copie a URL publicada, normalmente `https://SEU-USUARIO.github.io/duo/`.

## 2. Autorizar acesso privado ao Google Sheets

1. Entre em https://console.cloud.google.com/ e crie um projeto pessoal, por exemplo Duo.
2. Em APIs e serviços → Biblioteca, habilite **Google Sheets API**.
3. Em Google Auth Platform (ou tela de consentimento OAuth), configure Branding (nome Duo, email de suporte) e Audience como External / Testing. Adicione **os dois emails Google** como usuários de teste. Não é necessário publicar a planilha na web ou torná-la acessível por link.
4. Em Data Access, adicione o escopo `https://www.googleapis.com/auth/spreadsheets.readonly`. A autorização é somente leitura, mas esse escopo permite ler planilhas acessíveis à conta; este código solicita apenas a planilha Duo. Confira as permissões no consentimento.
5. Em Clients (ou Credentials → Create credentials → OAuth client ID), crie um cliente do tipo **Web application**.
6. Em Authorized JavaScript origins, adicione a origem **sem caminho**: `https://SEU-USUARIO.github.io`. Para teste local, pode adicionar `http://localhost:8000`. O fluxo usa popup e não precisa de redirect URI.
7. Copie o **Client ID** (termina em `.apps.googleusercontent.com`). Em `index.html`, procure `const CONFIG = { clientId: '',` e preencha somente esse campo. Faça commit. O client ID não é um segredo. Nunca inclua client secret, senha ou token no repositório. Alternativamente, cada pessoa pode preencher o Client ID em Configuração do painel, no navegador.
8. Abra o site publicado, clique em Conectar Google, escolha uma conta com acesso à planilha e autorize. A Laísa faz o mesmo no dispositivo dela. Se a conta exibir aviso de app em teste/não verificado, confira o nome do seu projeto e prossiga apenas se for o app que você configurou. O Google pode exigir consentimento novamente quando a sessão expirar.

A planilha já está configurada pelo ID `1kf1GF-fepadcT6SBD1xJeZ5ruQ0QbfWmfNGiDeaBZiE`. Mantenha o compartilhamento restrito a Thomas e Laísa. O ID da planilha não concede permissão. O token OAuth fica apenas em memória no navegador; não há backend, armazenamento de gastos ou envio de dados a outros serviços além do Google. Sair limpa os dados em memória e solicita revogação da autorização.

## 3. Uso

- Visão geral: saldo líquido, gastos, pagadores, categorias e últimas despesas.
- Despesas: filtro por mês, pagador, categoria, busca e exportação CSV.
- Parcelas: valores registrados a partir do mês selecionado, agrupados pelo ID da compra. Não representa confirmação de pagamento.
- Repasses: PIX por mês de referência.
- Fechamento: cálculo de responsabilidade individual, repasses e saldo final, com resumo copiável.
- Atualizar consulta o Google Sheets novamente. Não é uma sincronização em tempo real.
- Para abrir uma prévia sem configurar Google, clique em Ver demonstração (ou use `?demo=1`). Dados da demo são fictícios e nunca gravados.
- Para teste local: `python -m http.server 8000` dentro da pasta, depois abra `http://localhost:8000`. O arquivo aberto diretamente permite demonstração, não OAuth.

## Regras financeiras

Valores calculados em centavos inteiros. O saldo de Thomas = despesas pagas por Thomas − sua responsabilidade + PIX enviados à Laísa − PIX recebidos da Laísa. Positivo: Laísa deve a Thomas. Negativo: Thomas deve à Laísa. Não há transporte automático de saldos entre meses. Dados inválidos/duplicados por ID são ignorados com aviso; o saldo pode ficar incompleto nesses casos. O dashboard lê todas as linhas das abas Despesas e Repasses; o Resumo original da planilha tem seus próprios limites de fórmulas.

## Custos e limites

GitHub Pages em repositório público, Google Sheets API e OAuth dentro das cotas gratuitas: sem custo adicional previsto. Não é necessário pagar API da OpenAI. Não é necessário cartão para usar apenas a API Sheets. O site público não revela despesas sem autorização do Google. Se desejar código privado também, confira as opções de hospedagem/planos. O login real depende do projeto Google Cloud, dos usuários de teste, do domínio publicado e das permissões da planilha. Ainda deve ser validado com as duas contas após publicação.

Documentação oficial:
- https://developers.google.com/identity/oauth2/web/guides/get-google-api-clientid
- https://developers.google.com/identity/oauth2/web/guides/use-token-model
- https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values/batchGet
