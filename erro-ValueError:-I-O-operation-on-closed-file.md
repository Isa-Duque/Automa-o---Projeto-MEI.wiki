Esse erro ValueError: I/O operation on closed file acontece porque o Python tentou ler o arquivo depois que a conexão com o ZIP foi encerrada. Isso é comum quando usamos o comando chunksize dentro de um bloco with, pois o arquivo fecha antes de o código terminar de processar todos os pedaços (chunks).

Vamos corrigir a estrutura para garantir que o arquivo permaneça aberto durante toda a leitura.

Código Corrigido para Google Colab
Substitua todo o seu código por este. Ele remove a dependência do bloco with durante a iteração, evitando que o arquivo feche prematuramente:

import pandas as pd
from google.colab import drive
import zipfile
import io

# 1. Conectar ao Drive
drive.mount('/content/drive')

# 2. Caminho do arquivo - Verifique se o nome está correto
caminho_zip = '/content/drive/MyDrive/Estabelecimentos0.zip'

print("Iniciando processamento... Por favor, aguarde.")

# 3. Abrir o ZIP e processar
z = zipfile.ZipFile(caminho_zip, 'r')
lista_arquivos = z.namelist()
nome_arquivo_interno = [f for f in lista_arquivos if 'ESTABELE' in f.upper()][0]

# Abrimos o arquivo interno
f = z.open(nome_arquivo_interno)

# Configuração das colunas
colunas = [0, 11, 12, 20, 21]
nomes_colunas = ['cnpj_basico', 'situacao', 'data_abertura', 'ddd', 'telefone']

# Leitura em pedaços (chunks)
chunks = pd.read_csv(f, sep=';', encoding='latin-1', 
                     header=None, usecols=colunas, names=nomes_colunas, 
                     dtype=str, chunksize=300000)

lista_filtrada = []

try:
    for chunk in chunks:
        # Filtro AMPLO: Situação Ativa + Ano de 2025 completo
        # Mudamos para '2025' para garantir que venham dados
        filtro = (chunk['situacao'] == '02') & \
                 (chunk['data_abertura'].str.startswith('2025', na=False)) & \
                 (chunk['telefone'].notnull())
        
        dados_filtrados = chunk[filtro]
        if not dados_filtrados.empty:
            lista_filtrada.append(dados_filtrados)
            
finally:
    f.close()
    z.close()

# 4. Finalização dos resultados
if lista_filtrada:
    df_final = pd.concat(lista_filtrada)

    # Criar link para WhatsApp
    def criar_link(row):
        # Limpa o telefone: remove espaços e garante que são apenas números
        ddd = str(row['ddd']).strip() if pd.notnull(row['ddd']) else ""
        tel = str(row['telefone']).strip() if pd.notnull(row['telefone']) else ""
        numero_limpo = ''.join(filter(str.isdigit, ddd + tel))
        
        if len(numero_limpo) >= 10:
            return f'https://wa.me/55{numero_limpo}'
        return 'Contato Inválido'

    df_final['link_whatsapp'] = df_final.apply(criar_link, axis=1)

    # Salvar no Drive
    caminho_saida = '/content/drive/MyDrive/leads_cnpj_2025.xlsx'
    df_final.to_excel(caminho_saida, index=False)
    
    print(f"--- SUCESSO! ---")
    print(f"Foram encontrados {len(df_final)} leads ativos de 2025.")
    print(f"Arquivo salvo em: {caminho_saida}")
else:
    print("Atenção: O arquivo foi lido, mas nenhuma empresa ativa de 2025 foi encontrada.")