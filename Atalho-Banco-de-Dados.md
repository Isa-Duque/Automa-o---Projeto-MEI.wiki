Para economizar horas de download e upload, use o comando abaixo em uma célula do Google Colab. Ele vai transferir o arquivo direto do site da Receita para o seu Google Drive em alta velocidade:

# Isso baixa o arquivo direto para o seu Drive sem usar sua internet
!wget -P /content/drive/MyDrive/ https://arquivos.receitafederal.gov.br/dados/cnpj/dados_abertos_cnpj/2025-12/Estabelecimentos0.zip