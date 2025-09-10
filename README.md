  # Automação de Qualificação de Leads via Comentários do LinkedIn

### Este projeto é uma automação desenvolvida no n8n para captar e qualificar leads a partir de comentários em postagens do LinkedIn. A solução utiliza APIs como Unipile, OpenAI, Google Sheets e Pipedrive para extrair, analisar e classificar leads com base em critérios personalizáveis.

<img width="1549" height="331" alt="Captura de tela 2025-09-10 133023" src="https://github.com/user-attachments/assets/a93b8d1f-6d8c-400a-9d7f-81ca9d85190a" />

 # Objetivo

Automatizar a captação e qualificação de leads a partir de comentários em postagens do LinkedIn, mesmo que a postagem não seja do próprio usuário. A ferramenta reduz custos de aquisição e permite um direcionamento preciso do público-alvo por meio da análise do contexto da postagem.
 Serviços e APIs Utilizadas

   - n8n (ferramenta de automação)

  - Unipile (API de integração com LinkedIn)

  - OpenAI (GPT-4 para classificação de leads e empresas)

  - Google Sheets (armazenamento e gestão dos dados)

  - Pipedrive (CRM para importação dos leads qualificados)

**Atenção: É necessário ter uma conta paga na Unipile para acessar a API do LinkedIn.**

 # Configuração
### Variáveis de Ambiente no n8n

As seguintes credenciais devem ser configuradas no n8n:

  - account_id: Obtido no dashboard da Unipile

 - api_key: Chave API gerada no dashboard da Unipile

Configuração do Google Sheets

  -  Crie uma planilha no Google Sheets com as colunas definidas no fluxo (ex.: Nome, Headline, URL do Perfil, etc.).

  - Configure a API do Google vinculada à conta do proprietário da planilha.

  - Compartilhe a planilha com o serviço de autenticação do n8n.

# Funcionamento do Fluxo
### Identificação de Comentários Já Processados

- O fluxo evita duplicatas verificando a URL do perfil de quem comentou em relação aos registros já existentes na planilha.
Limitação de Perfis

- O parâmetro "Limite de Perfis" controla quantos comentários serão processados a cada execução, aplicado após a filtragem de comentários não respondidos.
Critérios de Qualificação

   ## Empresa:

   - Número de funcionários entre 10 e 50

   - Classificação como B2B (via OpenAI)

    ## Cargo:

     - Posições de liderança (ex.: CEO, Diretor, Gerente) (via OpenAI)

     **Todos os critérios podem ser ajustados alterando os prompts no nó do OpenAI ou modificando a lógica de filtros.**

# Saídas


  ## Google Sheets
  ### Os seguintes dados são salvos na planilha:

- Nome e headline do perfil

- URL do LinkedIn

- Cargo atual e descrição

- Dados da empresa (nome, setor, número de funcionários, etc.)

- Status de qualificação (Qualificado, Desqualificado, Indefinido)

## Pipedrive

### Leads qualificados são enviados com:

- Nome do usuário

- URL do perfil

- Nome da empresa

- Setor e website da empresa

 # Limitações e Considerações
## LinkedIn

### A Unipile não possui limites de requisição, mas o LinkedIn pode banir contas ou IPs suspeitos de automação.

  ### **Para reduzir riscos:**

- Use um perfil secundário dedicado à automação

- Intervalos aleatórios entre 15–30 segundos foram implementados entre ações

# OpenAI

- Não há bloqueio, mas o custo por requisição deve ser monitorado.

- Créditos insuficientes podem interromper a execução.

## Tratamento de Erros

- Perfis privados ou com dados incompletos são marcados como "Desqualificado" por falta de dados.

- Erros de API interrompem a execução para evitar processamento incorreto.

 ## Resultados Esperados

- Com esses cirtéirios e buscando postagens que atraiam o público alvo escolhido conseguimos cerca de 5% dos comentários fossem leads qualificados

- Aproximadamente 1% de falsos negativos (leads qualificados erroneamente desclassificados)

- Erros de classificação positiva (leads desqualificados como qualificados) são raros

 ## Personalização

### O fluxo é altamente adaptável:

- Edite os prompts do OpenAI para alterar critérios de qualificação

- Ajuste os nós de integração com Google Sheets e Pipedrive para mapear novos campos

- Modifique os intervalos de tempo e limites de requisições conforme necessário
