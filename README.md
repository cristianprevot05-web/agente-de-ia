 Agente-de-IA-

A Sofia é um agente inteligente de operações desenvolvido em Python com Streamlit, projetado especificamente para atuar como assistente técnica integrada aos ecossistemas de provedores de internet (ISP). 

O sistema utiliza uma arquitetura robusta de RAG (Geração Aumentada por Recuperação) para mitigar alucinações e garantir precisão cirúrgica na entrega de credenciais de acesso e procedimentos internos.

> Funcionalidades Principais

> Identificação de Pergunta Blindada: Sistema de ponderação textual usando correspondência parcial via `fuzzywuzzy`. O título dos manuais e palavras-chave estruturadas têm prioridade máxima de identificação para evitar desvios da IA.
> Tabela da Verdade: as credenciais de cada modelo de equipamento ficam num arquivo local (`tabela_verdade.json`, fora do Git), o que impede o modelo de linguagem de inventar senhas.
> Consulta Dinâmica ao Cérebro JSON: Varredura em tempo real em uma base de dados local (`cerebro_netflex.json`), permitindo anexar dinamicamente manuais operacionais e imagens técnicas diretamente no fluxo do chat.
> Integração com IXC Provider : Dashboard integrado na barra lateral exibindo métricas operacionais cruciais, como a contagem de Ordens de Serviço (O.S.) ativas em tempo real.
>Interface UI Customizada: Visual escuro e sofisticado de alta fidelidade construído sobre o ecossistema Streamlit através de injeção CSS nativa.

Para quem tem curiosidade das tecnologias utilizadas:

> Python 3.10
> Streamlit (Interface e Layout)
> OpenAI API / LM Studio (Engine local de inferência LLM com Temperatura 0.0)
> FuzzyWuzzy / Levenshtein Distance (Busca semântica e pareamento de strings)
> Requests (Consumo da API do WebService IXC)
> O arquivo de inteligência local (`cerebro_netflex.json`).
> Imagens operacionais e logos proprietários.
> Ambientes virtuais e chaves privadas.

## Configuração

A integração com o IXC lê a chave e o endereço do ambiente, nunca do código:

```powershell
$env:IXC_TOKEN = "seu-token-do-ixc"
$env:IXC_URL = "https://seu-ixc/webservice/v1/suporte_atendimento"
streamlit run "Agente de IA/agente.py"
```

Sem essas variáveis o agente funciona normalmente, só não mostra a contagem de O.S. na barra lateral.

Para a tabela de acessos, copie `Agente de IA/tabela_verdade.exemplo.json` para `Agente de IA/tabela_verdade.json` e preencha com os dados reais. Esse arquivo fica fora do Git.
