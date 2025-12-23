import pandas as pd
from google.colab import drive
import zipfile

drive.mount('/content/drive')
caminho_zip = '/content/drive/MyDrive/Estabelecimentos0.zip'

print("Limpando os óculos e começando a busca... Isso vai demorar uns 5 minutos.")

z = zipfile.ZipFile(caminho_zip, 'r')
nome_interno = [f for f in z.namelist() if 'ESTABELE' in f.upper()][0]

with z.open(nome_interno) as f:
    # Lendo as colunas de CNPJ, Situação, Data, DDD e Telefone
    chunks = pd.read_csv(f, sep=';', encoding='latin-1', header=None, 
                         usecols=[0, 10, 11, 18, 19], dtype=str, chunksize=1000000)

    lista_final = []

    for chunk in chunks:
        chunk.columns = ['cnpj', 'situacao', 'data', 'ddd', 'telefone']
        
        # FILTRO SIMPLIFICADO: Ativa (02) + Qualquer data de 2025 + Tem Telefone
        filtro = (chunk['situacao'] == '02') & \
                 (chunk['data'].str.startswith('2025', na=False)) & \
                 (chunk['telefone'].notnull())
        
        sucesso = chunk[filtro]
        if not sucesso.empty:
            lista_final.append(sucesso)
            print(f"Achei {len(sucesso)} empresas! Continuando...")

if lista_final:
    df = pd.concat(lista_final)
    # Criando o link do WhatsApp para facilitar seu trabalho
    df['whatsapp'] = "https://wa.me/55" + df['ddd'].astype(str) + df['telefone'].astype(str)
    df.to_excel('/content/drive/MyDrive/MINHA_LISTA_DE_LEADS.xlsx', index=False)
    print(f"\nCONSEGUIMOS! Salvei {len(df)} leads para você no seu Drive.")
else:
    print("\nInacreditável, mas este arquivo 0 realmente não tem dados de 2025.")
    print("Isso acontece. Se der zero, o próximo passo é só mudar o nome para Estabelecimentos1.zip e repetir.")