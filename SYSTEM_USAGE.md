# Guia de Uso do Sistema - Flight Price Monitor

Ótimo! Vou te guiar passo a passo para executar e ver o sistema funcionando.

## 🚀 Passos para Executar o Flight Price Monitor

### 1. Iniciar o Container Docker (n8n)

No terminal, dentro do diretório do projeto:

```bash
# Iniciar o container n8n
docker-compose up -d

# Verificar se está rodando
docker-compose ps

# Ver os logs (opcional)
docker-compose logs -f n8n
```

**Resultado esperado**: Container `flight-price-monitor-n8n` rodando na porta 5678.

---

### 2. Acessar a Interface do n8n

Abra seu navegador em: **http://localhost:5678**

**Credenciais padrão**:
- Usuário: `admin`
- Senha: `changeme`

⚠️ **IMPORTANTE**: Troque essa senha depois!

---

### 3. Configurar as Credenciais

Antes de importar os workflows, você precisa configurar as credenciais de API.

#### 3.1 Credencial do Gemini API (Obrigatória)

**Obter a chave da API**:
1. Acesse: https://ai.google.dev/
2. Clique em "Get API key" ou "Get started"
3. Faça login com sua conta Google
4. Crie/selecione um projeto
5. Gere uma API key (formato: `AIza...`)
6. Copie a chave

**Configurar no n8n**:
1. No n8n, vá em **Settings** (engrenagem no canto inferior esquerdo)
2. Clique em **Credentials**
3. Clique em **Add Credential**
4. Busque por "HTTP Request" ou "Generic Credential Type"
5. Preencha:
   - **Credential Name**: `geminiApi`
   - **Credential Type**: Header Auth
   - **Header Name**: `x-api-key` (ou deixe em branco se não pedir)
   - **Header Value**: Cole sua API key do Gemini

**OU** (forma mais simples):
1. Crie uma credencial tipo "Text" ou "Generic"
2. Nome: `geminiApi`
3. Campo `apiKey`: Cole sua chave do Gemini

#### 3.2 Credencial do WhatsApp (Opcional para teste inicial)

**Para testar SEM WhatsApp**: Você pode pular esta etapa inicialmente e usar um webhook alternativo.

**Se tiver WhatsApp Business API**:
1. Add Credential → Busque "HTTP Header Auth"
2. Nome: `whatsappApi`
3. Configure com seus dados do WhatsApp Business API

**Alternativa para testes**: Use webhook.site
1. Acesse https://webhook.site/
2. Copie a URL única gerada
3. Você pode modificar o workflow de notificação para usar essa URL

---

### 4. Importar os Workflows

**ORDEM IMPORTANTE** (importe nesta sequência):

1. No n8n, clique em **Workflows** (menu lateral esquerdo)
2. Clique no botão **Import from File** (ou ícone de upload)
3. Importe os arquivos nesta ordem:

   **Primeiro**: `workflows/data-collector.json`
   - Clique em "Import from File"
   - Selecione o arquivo
   - Clique em "Import"

   **Segundo**: `workflows/price-analyzer.json`

   **Terceiro**: `workflows/notification-delivery.json`

   **Quarto**: `workflows/main-orchestrator.json`

**Verificar**: Todos os 4 workflows devem aparecer na lista de workflows.

---

### 5. Configurar Referências entre Workflows

Após importar, você precisa conectar os workflows:

#### 5.1 No workflow "Price Analyzer"
1. Abra o workflow `Price Analyzer - Flight Price Monitor`
2. Localize o node "Execute Notification Workflow"
3. Clique nele
4. No campo "Workflow", selecione da lista: `Notification Delivery - Flight Price Monitor`
5. Salve o workflow (Ctrl+S ou botão Save)

#### 5.2 No workflow "Main Orchestrator"
1. Abra o workflow `Main Orchestrator - Flight Price Monitor`
2. Localize o node "Execute Data Collector"
3. No campo "Workflow", selecione: `Data Collector - Flight Price Monitor`
4. Localize o node "Execute Price Analyzer"
5. No campo "Workflow", selecione: `Price Analyzer - Flight Price Monitor`
6. Salve o workflow

---

### 6. Testar Manualmente (Primeiro Teste!)

Agora vamos testar sem esperar o agendamento:

1. Abra o workflow **Main Orchestrator - Flight Price Monitor**
2. Localize o node "Manual Trigger" (primeiro node, à esquerda)
3. Clique no botão **"Execute Workflow"** (botão de play no topo da tela)

**O que acontece**:
- O workflow vai executar as 2 rotas (VCP→YVR e GRU→YVR)
- Você verá os nodes acenderem em verde conforme executam
- Pode levar 1-2 minutos (depende do Gemini API)

**Ver os resultados**:
- Clique em cada node para ver os dados que passaram por ele
- No último node ("Log Execution Summary"), você verá um resumo completo
- Vá para a aba **Executions** (menu lateral) para ver o histórico

---

### 7. Verificar os Dados Coletados

Após a execução, verifique o arquivo de histórico:

```bash
# Ver o conteúdo do arquivo de dados
cat data/flight-prices-history.json | jq .

# Ou sem jq (formato não formatado)
cat data/flight-prices-history.json

# Contar quantos preços foram coletados por rota
cat data/flight-prices-history.json | jq '.routes["VCP-YVR"] | length'
cat data/flight-prices-history.json | jq '.routes["GRU-YVR"] | length'
```

**Resultado esperado**: Você verá entradas com preços, datas e timestamps.

---

### 8. Ver os Logs do n8n

Para ver o que está acontecendo em tempo real:

```bash
# Ver logs em tempo real
docker-compose logs -f n8n

# Ver apenas os logs de execução
docker-compose logs n8n | grep "EXECUTION SUMMARY"
```

---

### 9. Ativar o Agendamento Automático

Depois que o teste manual funcionar:

1. No workflow **Main Orchestrator**
2. Veja o switch **"Active"** no canto superior direito
3. Clique para ativar (deve ficar verde/azul)
4. O workflow agora vai rodar automaticamente 8 vezes por dia:
   - 1AM, 4AM, 6AM, 9AM, 12PM, 4PM, 7PM, 10PM

**Ver próxima execução**:
- Você verá no node "Schedule Trigger" quando será a próxima execução

---

## 📊 Visualizando os Resultados

### No n8n UI:

1. **Executions** (menu lateral):
   - Lista todas as execuções (manuais e agendadas)
   - Clique em uma para ver detalhes
   - Verde = sucesso, Vermelho = erro

2. **Dentro de cada node**:
   - Clique no node durante ou após execução
   - Veja os dados de entrada/saída
   - JSON formatado e fácil de ler

3. **Console logs**:
   - Nos nodes "Function/Code", você verá `console.log()` outputs
   - Útil para debug

### Via Terminal:

```bash
# Ver histórico de preços
cat data/flight-prices-history.json | jq .

# Ver resumo de execuções
docker-compose logs n8n | grep "✅"
docker-compose logs n8n | grep "❌"

# Ver deals detectados
docker-compose logs n8n | grep "🎉"
```

---

## 🧪 Testando Diferentes Cenários

### Teste 1: Simular um Deal (Preço Baixo)

1. Edite manualmente o arquivo de dados:
```bash
nano data/flight-prices-history.json
```

2. Adicione alguns preços altos para criar uma média alta
3. Execute manualmente o workflow
4. O sistema deve detectar o "deal" e tentar enviar notificação

### Teste 2: Ver Erros (Google Flights bloqueando)

- É normal que o Google Flights bloqueie algumas requisições
- Você verá nos logs: "❌ Data collection failed"
- O sistema continua tentando as outras rotas (erro isolado)

### Teste 3: Testar sem Credencial do WhatsApp

- Se não configurou WhatsApp, a notificação vai falhar
- Mas o resto do workflow continua funcionando
- Veja o erro nos logs do node "Send WhatsApp Message"

---

## 🔍 Checklist de Verificação

Marque conforme completa:

- [ ] Container Docker rodando (`docker-compose ps`)
- [ ] Acesso ao n8n UI (http://localhost:5678)
- [ ] Credencial Gemini API configurada
- [ ] 4 workflows importados
- [ ] Referências entre workflows configuradas
- [ ] Teste manual executado com sucesso
- [ ] Arquivo `data/flight-prices-history.json` criado
- [ ] Dados de preços salvos no arquivo
- [ ] Logs mostram execução bem-sucedida
- [ ] Workflow ativado para execução automática

---

## ❓ Problemas Comuns

### "Container not starting"
```bash
# Parar e reiniciar
docker-compose down
docker-compose up -d --build
```

### "Gemini API 401 Error"
- Verifique se a API key está correta
- Teste manualmente:
```bash
curl "https://generativelanguage.googleapis.com/v1/models?key=SUA_CHAVE_AQUI"
```

### "Workflow not found" no Execute Workflow node
- Certifique-se que importou TODOS os workflows
- Recarregue a página do n8n
- Selecione o workflow correto no dropdown

### "Permission denied" no `/data`
```bash
sudo chown -R $USER:$USER data/
chmod 755 data/
```

---

## 📱 Próximos Passos

Depois que tudo funcionar:

1. **Configurar WhatsApp** (se tiver acesso à API)
2. **Ajustar configuração** no node "Load System Configuration":
   - Trocar rotas
   - Ajustar schedule
   - Mudar número de telefone

3. **Monitorar execuções** nas próximas 24 horas
4. **Fazer backup dos dados**: `cp data/flight-prices-history.json data/backup.json`

---

## 🎯 Comandos Rápidos de Referência

```bash
# Iniciar sistema
docker-compose up -d

# Parar sistema
docker-compose down

# Ver logs em tempo real
docker-compose logs -f n8n

# Verificar status
docker-compose ps

# Ver dados coletados
cat data/flight-prices-history.json | jq .

# Backup de dados
cp data/flight-prices-history.json data/backup-$(date +%Y%m%d).json

# Limpar dados (cuidado!)
rm data/flight-prices-history.json
```

---

## 📚 Documentação Relacionada

- **[README.md](./README.md)** - Visão geral do projeto
- **[SETUP.md](./SETUP.md)** - Guia detalhado de instalação
- **[TESTING.md](./TESTING.md)** - 17 casos de teste
- **[IMPLEMENTATION_SUMMARY.md](./IMPLEMENTATION_SUMMARY.md)** - Documentação técnica completa

---

**🎯 Objetivo**: Ver o workflow executando e coletando preços!

Se tiver algum erro ou dúvida em qualquer passo, consulte os outros documentos de documentação ou revise os logs do sistema para identificar o problema. 🚀
