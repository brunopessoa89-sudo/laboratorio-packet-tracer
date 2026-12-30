# Auditoria de expansão — Laboratório Packet Tracer

**Etapa A da missão (auditoria). Nada foi modificado.**
Data: 30 de dezembro de 2026. Projeto: espaço `laboratorio-packet-tracer` (existente, preservado).

> Nota de contagem: a missão fala em “55 assuntos”, mas as listas dos 5 níveis somam **59 itens** (10 + 11 + 12 + 13 + 13). Este relatório mapeia **todos os itens listados**, sem descartar nenhum; a contagem final é decisão de Bruno no planejamento (Etapa B/C).

---

## 1. Diagnóstico da estrutura atual

- Página estática única (`index.html`, runtime static), sem servidor, banco, contas ou ações publicadas. Fontes externas apenas Google Fonts.
- Navegação: barra lateral fixa (Visão geral + 13 laboratórios com número/check, nome curto, nível·tempo), progresso e tema no rodapé; rotas por hash `#/` e `#/lab-01`…`#/lab-13`; dentro do lab, índice fixo das 7 seções e anterior/próximo.
- Home: hero “Do fundamento ao integrador”, estatísticas calculadas (13 labs, comandos/ações comentados, 7 seções, 4 níveis), painel “Como estudar” (4 passos), busca + filtro por nível, grade de cards, painel “Convenções da trilha”.
- Busca textual instantânea só sobre título + tags + objetivo (não busca comandos/conceitos/cenário). Filtro: Todos/Fundamentos/Intermediário/Avançado/Integrador.
- Progresso: marcação de conclusão **apenas em memória de sessão** (declarado na interface), some ao recarregar. Tema automático/claro/escuro, também não persistido.
- Acessibilidade presente: foco visível, aria-labels, topologias com descrição longa, tabelas empilhadas no celular, `prefers-reduced-motion`.
- Modelo de dados: array de 13 laboratórios com objetivo, aprendizados, cenário, requisitos, plano de endereçamento, passos comentados (dispositivo, porquê, comandos com nota, resultado esperado), conceitos, validações e troubleshooting. Topologias premium em estrutura separada (Lab 1 próprio; Labs 2–13 com variantes desktop/celular) — **duas fontes topológicas** (legado + premium), ponto de atenção para a expansão.
- Topologias: padrão Treino de IPv4 aprovado por Bruno, painel dark premium, interface rotulada em cada ponta, triângulos verdes, camadas **Cloud/WAN → Core → Distribution → Access** com nome na lateral, ampliar em tela cheia com zoom/arrastar/pinça. Nenhum lab atual usa link serial nem link inativo (o renderizador já suporta zigue-zague vermelho e link down).
- Cada laboratório tem as mesmas **7 seções**: 1 Topologia + plano de endereçamento; 2 Objetivo; 3 Cenário e requisitos; 4 Resolução passo a passo comentada (com copiar comandos); 5 Comentários didáticos; 6 Validação e testes + troubleshooting sintoma→causa→correção; 7 Solução comentada consolidada por equipamento.
- Convenções: equipamentos 2960/2911/ISR4331 conforme necessidade, regra de cabos com alerta Auto-MDIX, senhas didáticas declaradas, faixas de documentação, comandos “só teste” fora da solução consolidada.
- Histórico: auditoria estática completa e correções P0+P1+P2 em 18/12/2026 (873 comandos/ações comentados); **nenhum lab executado no Packet Tracer real de Bruno** — compatibilidade por versão segue pendente de montagem com prints. Sessão guiada do Lab 1 aguardando o “verde” dele.

**Veredito:** base sólida e coerente para expansão **aditiva**. As lacunas são de escopo original (laboratórios resolvidos comentados), não de defeito.

## 2. Mapeamento dos módulos/laboratórios existentes

| Lab | Nível atual | Tempo | Título | Passos |
|---|---|---|---|---|
| 1 | Fundamentos | 25 min | Primeira rede local: PC, switch e ping | 5 |
| 2 | Fundamentos | 40 min | Configuração inicial e segurança do switch (SVI + SSH) | 5 |
| 3 | Fundamentos | 35 min | Roteador como gateway padrão | 4 |
| 4 | Intermediário | 45 min | Roteamento estático e rota padrão (WAN /30) | 6 |
| 5 | Intermediário | 55 min | VLSM aplicado (50/25/10/2 hosts) | 5 |
| 6 | Intermediário | 45 min | VLANs e trunk entre switches (nativa 99) | 4 |
| 7 | Intermediário | 40 min | Inter-VLAN com router-on-a-stick | 5 |
| 8 | Intermediário | 40 min | DHCP no roteador para as VLANs (relay só conceito) | 6 |
| 9 | Avançado | 60 min | OSPF em área única com redundância (failover) | 5 |
| 10 | Avançado | 50 min | ACLs (estendida, padrão, access-class) | 5 |
| 11 | Avançado | 45 min | NAT/PAT com operadora (R2 + Server Web no topo) | 5 |
| 12 | Avançado | 50 min | IPv6, SLAAC e roteamento estático v6 | 5 |
| 13 | Integrador | 2 h | Rede corporativa completa (VLAN/DHCP/OSPF/NAT/ACL/SSH, nativa 999) | 13 |

Distribuição atual: Fundamentos 3 · Intermediário 5 · Avançado 4 · Integrador 1. Não corresponde ainda aos 5 níveis da missão.

## 3. Conteúdos já disponíveis (confirmado)

LAN/ping/MAC, hostname/senhas/SVI/SSH, gateway, rota estática/padrão, VLSM aplicado, VLAN/trunk 802.1Q, router-on-a-stick, DHCP (pools/exclusões/bindings), OSPF área única + failover, ACL padrão/estendida/access-class, NAT/PAT overload, IPv6/SLAAC/rota estática v6, integrador corporativo matriz–filial–operadora. Exercícios: critérios de aprendizagem, bateria de validação comando→esperado, troubleshooting guiado, desafio/quebra proposital em vários labs, método “monte e tente antes de abrir a resolução”.

## 4. Conteúdos ausentes (verificado, não presumido)

- **Teoria/módulos:** nenhuma aula teórica separada (OSI/TCP-IP, binário, Ethernet/MAC como teoria, cabeamento estruturado, equipamentos/interfaces).
- **Endereçamento:** sumarização, CIDR como teoria, calculadoras (IPv4/IPv6/sub-redes/VLSM/sumarização) — nenhuma dentro do artefato; vivem em outros projetos de Bruno (Treino de IPv4 etc.), sem integração/link.
- **Switching/serviços:** STP, EtherChannel, wireless, DNS como serviço, DHCP relay prático, switch L3/SVI roteando, collapsed core.
- **Avançado:** HSRP/redundância de gateway, OSPF multiárea, WAN PPP/PPPoE/GRE/VPN, segurança de infraestrutura (port-security, DHCP snooping, DAI), IPv6 avançado (DHCPv6, OSPFv3, ACLv6).
- **Avaliação:** sem quiz/questões, checklist por passo, correção automática, nota, gabarito interativo, temporizador ou certificado.
- **Prática:** sem arquivos `.pkt`, sem pré-requisitos formais por lab, sem dificuldade separada do nível, sem falha intencional estruturada (só desafio/troubleshooting), sem troubleshooting dedicado N1/N2/N3, sem projetos profissionais (pequena/média/grande, multisite, ISP/backbone, HA/NOC, auditoria), sem trilha EVE-NG/GNS3/Wireshark/Zabbix/Grafana/Linux/Python/Ansible, sem persistência de progresso/tema.

## 5. Proposta de integração dos assuntos (5 níveis)

Princípio: **não renumerar nem substituir** os 13 labs; eles viram o núcleo prático mapeado nos níveis, e teoria/labs novos entram ao redor.

### Nível 1 — Fundamentos (10)
Introdução às redes · OSI/TCP-IP · Equipamentos · Ethernet/MAC · Cabeamento/interfaces · IPv4 · Máscaras · Gateway · Comandos básicos · Primeiras LAN.
→ Labs atuais 1–3 cobrem LAN, gateway, comandos, MAC aplicado. Criar: módulo teórico curto por assunto + labs de cabeamento/interfaces e máscara/gateway errados (troubleshooting).

### Nível 2 — Redes Intermediárias (11)
Binário · Sub-redes · CIDR · VLSM · Sumarização · Switching · VLANs · Trunk 802.1Q · Router-on-a-Stick · SVI · Segmentação.
→ Labs 5–7 + SVI do Lab 2 cobrem VLSM/VLAN/trunk/inter-VLAN. Criar: teoria binário/CIDR/sumarização (ligar ao Treino de IPv4 sem duplicar), lab de sumarização e de segmentação comparada.

### Nível 3 — Administração de Redes (12)
DHCP · DHCP Relay · DNS · STP · EtherChannel · Roteamento estático · OSPF · ACL · NAT · PAT · Serviços de rede · Wireless.
→ Labs 4, 8, 9 (parcial), 10, 11 cobrem estático/DHCP/OSPF/ACL/NAT/PAT. Criar: relay prático, DNS, STP, EtherChannel, wireless, serviços (HTTP/FTP/e-mail no Packet Tracer quando suportado).

### Nível 4 — Redes Avançadas (13)
Arquitetura Core/Distribution/Access · Collapsed Core · HSRP · Redundância · OSPF multiárea · WAN · PPP · PPPoE · GRE · VPN · IPv6 · Segurança de infraestrutura · Troubleshooting avançado.
→ Lab 12 (IPv6 base), Lab 13 (arquitetura parcial) e topologias já em camadas. Criar: switch L3/collapsed core, HSRP, OSPF multiárea, WAN/PPP/PPPoE/GRE/VPN (conforme suporte real do Packet Tracer; o que não houver vai para EVE-NG/GNS3, declarado), port-security/snooping/DAI, IPv6 avançado.

### Nível 5 — Projetos Profissionais (13)
Pequenas empresas · Médio porte · Grandes empresas · Multisite · Matriz e filiais · ISP · Operadoras · Backbone · Alta disponibilidade · Resiliência · Simulação de NOC · Auditoria de redes · Projetos completos.
→ Lab 13 é a semente (matriz–filial–operadora). Criar: projetos progressivos com requisitos, plano de endereçamento, implantação, validação, falha e documentação; NOC ligando ao NETOPS ACADEMY sem duplicar; auditoria como roteiro de verificação.

## 6. Proposta de organização dos laboratórios

- Meta de até **10 laboratórios progressivos por módulo/nível**, reaproveitando os 13 atuais sem duplicar; novos labs só onde há lacuna.
- Progressão por módulo: demonstração orientada → configuração acompanhada → exercício com pequenas alterações → integração → cenário corporativo → troubleshooting → desafio independente → projeto completo.
- Cada lab com os **17 itens** da missão. O formato atual já cobre a maioria (identificação, objetivo, nível, cenário, topologia, endereçamento, configurações comentadas, testes, resultado esperado, diagnóstico/correção, desafio final). Acrescentar como campos explícitos: **conhecimentos necessários/pré-requisitos, equipamentos e modelos, interfaces e conexões tabeladas, falha intencional estruturada** (sintoma → investigação → causa raiz → correção → documentação).
- Equipamento escolhido por necessidade (interfaces, roteamento, switching, protocolos, segurança), sem roteador de borda fixo; nada de recurso inventado.
- `.pkt` somente quando gerado e verificável; nunca declarar lab funcional sem teste de conectividade/configuração. Enquanto não houver teste no Packet Tracer real, declarar “auditado estaticamente”.
- Troubleshooting dedicado N1/N2/N3 (interface, endereçamento, VLAN/trunk, DHCP, DNS, STP, EtherChannel, OSPF, ACL, NAT, WAN, redundância) com causa raiz, impacto e documentação.
- Trilha complementar separada e honesta: o que o Packet Tracer faz × EVE-NG/GNS3 (imagens reais), Wireshark (captura), Zabbix/Grafana (monitoramento), Linux, Python/Ansible (automação). Sem simular recurso inexistente como nativo.

## 7. Conflitos e riscos identificados

1. **Duplicação por autossuficiência:** Lab 8 repete a base do Lab 7; Lab 10 repete inter-VLAN; Lab 13 repete receitas. Expandir repetindo multiplica inconsistência — preferir pré-requisito referenciado, mantendo autossuficiência só onde Bruno aprovar.
2. **Duas fontes de topologia** (dados legados × premium): definir fonte única antes de escalar para dezenas de labs.
3. **Nativa divergente:** Labs 6/7/10 usam VLAN 99 nativa vazia; Lab 13 usa 999 morta com gerência 99 tagueada — correto em cada contexto, mas precisa ser explicado como evolução, não contradição.
4. **Persistência:** progresso/tema em sessão foi decisão declarada; formação longa pede persistência local — mudança visível, exige aprovação.
5. **Calculadoras:** duplicar o Treino de IPv4 dentro do laboratório violaria “não duplicar”; integrar por referência/uso guiado nos labs pertinentes.
6. **Navegação/identidade:** 5 níveis + módulos teóricos mudam a lateral/home — mudança estrutural só com aprovação e piloto.
7. **Suporte real do Packet Tracer:** PPP/PPPoE/GRE/VPN/wireless/serviços variam por versão/modelo; confirmar na versão de Bruno antes de prometer lab.
8. **Contagem 55 × 59** (ver nota inicial).

## 8. Plano de implementação (Etapas A–F)

- **A — Auditoria:** esta, concluída, sem modificações.
- **B — Planejamento:** grade integrada 5 níveis × assuntos × labs existentes/novos, matriz de lacunas, campos novos por lab, decisão sobre persistência, calculadoras por referência e fonte única de topologia.
- **C — Aprovação:** Bruno aprova grade, ordem dos lotes e qualquer mudança de navegação/identidade. Nada estrutural antes disso.
- **D — Implementação em lotes pequenos com piloto:** sugestão de lote 1 = módulo teórico do Nível 1 + persistência local + campos novos em 1 lab piloto; aprovado, replicar nível a nível (1→5), troubleshooting N1–N3 e projetos por último.
- **E — Validação por lote:** endereçamento, topologia × configuração, comandos, gabaritos, duplicidades, regressão dos 13 labs, celular/PC; teste no Packet Tracer real quando Bruno montar (prints).
- **F — Relatório por lote:** implementado, preservado, testes e pendências declaradas.

**Preservação obrigatória:** mesmo projeto, sem apagar/duplicar, IDs e hashes atuais, conteúdo/comandos/endereçamentos, identidade e topologias aprovadas, máscara/IP/binário em uma linha, comandos comentados passo a passo.
