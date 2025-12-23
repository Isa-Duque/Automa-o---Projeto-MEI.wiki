Welcome to the Automa-o---Projeto-MEI wiki!

LINKS:
https://dados.gov.br/dados/conjuntos-dados/cadastro-nacional-da-pessoa-juridica---cnpj

https://posit.co/download/rstudio-desktop/



[powerbi.microsoft.com/desktop](https://powerbi.microsoft.com/desktop/)

**TESTE**
https://colab.research.google.com/
import pandas as pd
from google.colab import drive

# 1. Conectar ao seu Google Drive
drive.mount('/content/drive')

# 2. Configurações - AJUSTE AQUI O CAMINHO DO SEU ARQUIVO
# Exemplo: '/content/drive/MyDrive/CNPJ/K3241.K03200Y0.D41109.ESTABELE.EMPRECSV'
caminho_arquivo = '/content/drive/MyDrive/SUA_PASTA/SEU_ARQUIVO.EMPRECSV'

# 3. Colunas importantes do arquivo ESTABELECIMENTO (Layout da Receita)
# 0: CNPJ Básico, 11: Situação (2=Ativa), 12: Data Abertura, 20: DDD, 21: Telefone
colunas = [0, 11, 12, 20, 21]
nomes_colunas = ['cnpj_basico', 'situacao', 'data_abertura', 'ddd', 'telefone']

print("Lendo arquivo... isso pode demorar um pouco dependendo do tamanho.")

# 4. Ler o arquivo com filtros (Usando separador ';' que é o padrão da Receita)
# Lemos em 'chunks' (pedaços) para não travar a memória
chunks = pd.read_csv(caminho_arquivo, sep=';', encoding='latin-1', 
                     header=None, usecols=colunas, names=nomes_colunas, 
                     dtype=str, chunksize=100000)

lista_filtrada = []

for chunk in chunks:
    # Filtrar: Situação Ativa (02) e apenas quem tem telefone preenchido
    filtro = (chunk['situacao'] == '02') & (chunk['telefone'].notnull())
    
    # Filtrar por Data (Exemplo: Empresas abertas em Novembro de 2025)
    # A data na Receita vem como YYYYMMDD (Ex: 20251101)
    filtro_data = chunk['data_abertura'].str.startswith('202511')
    
    lista_filtrada.append(chunk[filtro & filtro_data])

# Unir os resultados
df_final = pd.concat(lista_filtrada)

# 5. Criar link para WhatsApp
def criar_link(row):
    tel = str(row['ddd']) + str(row['telefone'])
    tel = ''.join(filter(str.isdigit, tel)) # remove espaços/traços
    return f'https://wa.me/55{tel}'

df_final['link_whatsapp'] = df_final.apply(criar_link, axis=1)

# 6. Salvar o resultado em um Excel no seu Drive
df_final.to_excel('/content/drive/MyDrive/leads_novembro_2025.xlsx', index=False)

print(f"Sucesso! Foram encontrados {len(df_final)} leads.")
print("O arquivo 'leads_novembro_2025.xlsx' foi salvo no seu Google Drive.")


**SOBRE 1#** No menu do lado esquerdo, clique no ícone de Pasta 📁.

Clique no botão "Mount Drive" (um ícone de pasta com o símbolo do Google Drive).

Aguarde aparecer a pasta chamada drive.

Navegue por dentro dela: drive > MyDrive > Sua Pasta até achar o arquivo .EMPRECSV.

Clique nos três pontinhos ao lado do arquivo e selecione "Copiar caminho" (Copy path).

Cole esse caminho dentro das aspas no código.

O caminho correto vai parecer com isso: '/content/drive/MyDrive/CNPJ/K3241.K03200Y0.D41109.ESTABELE.EMPRECSV'

**Alteração:**
for chunk in chunks:
            # 1. Filtro apenas de Situação Ativa (02)
            # Vamos remover o filtro de data por um momento para ver se o dado aparece
            filtro = (chunk['situacao'] == '02')
            
            # 2. Se você quiser filtrar por ano (ex: tudo de 2025), use:
            filtro_ano = chunk['data_abertura'].str.startswith('2025', na=False)
            
            lista_filtrada.append(chunk[filtro & filtro_ano])




