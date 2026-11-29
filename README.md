<img src="./header.svg" width="100%" alt="vinci@arch: whoami" />

```
VINCI(1)                      User Commands                      VINCI(1)

NAME
       vinci - arquiteto de software, construtor de agentes, quebrador
               de coisas (com autorização)

SYNOPSIS
       vinci [--design sistemas] [--build agentes] [--break apps]

DESCRIPTION
       Desenha sistemas distribuídos que não caem às 3h da manhã,
       coloca agentes de LLM pra trabalhar de verdade (com as
       permissões certas) e depois tenta invadir tudo isso pra ver
       onde quebra.

       Acredita que todo agente é um vetor de ataque até que se
       prove o contrário.

OPTIONS
       --design   microsserviços, event-driven, cloud, platform eng.
       --build    agents, tool use, MCP, RAG, evals, orquestração
       --break    appsec, threat modeling, pentest, prompt injection
```

```
                        ┌──────────────────────┐
     requests ────────▶ │   gateway  (authz)   │
                        └──────────┬───────────┘
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
             ┌────────────┐ ┌────────────┐ ┌────────────┐
             │  services  │ │   agents   │ │  sandbox   │
             │ py · go·ts │ │ llm · mcp  │ │ untrusted  │
             └─────┬──────┘ └─────┬──────┘ └────────────┘
                   └──────┬───────┘
                          ▼
              [ postgres · redis · kafka ]       vinci.arch  v2026
```

```
THREAT MODEL
       ASSET        café, foco, contexto do agente
       THREAT       reunião que podia ser e-mail
       THREAT       prompt injection em PDF "inofensivo"
       MITIGATION   least privilege, logs, mais café

FILES
       ~/projetos/projeto-1     framework de agentes com sandbox
       ~/projetos/projeto-2     arquitetura event-driven de referência
       ~/projetos/projeto-3     scanner de prompt injection

SEE ALSO
       linkedin(1)    linkedin.com/in/vinicius-santana-9180431a3
       freela(7)      aberto a projetos — manda mensagem

BUGS
       Refatora coisas que estavam funcionando.

vinci 2026                       nov 2026                         VINCI(1)
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VinciPy/VinciPY/output/github-snake-dark.svg" />
  <img alt="snake" width="100%" src="https://raw.githubusercontent.com/VinciPy/VinciPY/output/github-snake.svg" />
</picture>
