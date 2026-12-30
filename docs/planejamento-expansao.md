# Planejamento detalhado — Expansão do Laboratório Packet Tracer

**Etapa B da missão. Nada foi implementado.**
Data: 30 de dezembro de 2026. Base: `laboratorio-packet-tracer-auditoria-expansao.md` (Etapa A, aprovada por Bruno).
Próxima etapa: C — aprovação de Bruno sobre grade, lotes e decisões pendentes (seção 10).

## 1. Princípios do planejamento

1. Mesmo projeto, expansão aditiva: os 13 laboratórios atuais **não são renumerados, apagados nem substituídos**; IDs e rotas `#/lab-01`…`#/lab-13` preservados.
2. Cada assunto dos 5 níveis tem **um dono** (teoria, lab existente ou lab novo); referência cruzada em vez de duplicação.
3. Calculadoras de endereçamento **por referência ao Treino de IPv4**, com uso guiado nos labs pertinentes — sem duplicar ferramenta.
4. Topologia sempre no padrão aprovado: Treino de IPv4, camadas **Cloud → Core → Distribution → Access**, interface em cada ponta, ampliar com zoom.
5. Nenhum lab declarado funcional sem teste; sem teste no Packet Tracer real de Bruno, declarar “auditado estaticamente”. `.pkt` só quando gerado e verificável.
6. Equipamento por necessidade do cenário, sem roteador de borda fixo e sem recurso inventado; suporte real do Packet Tracer confirmado por versão antes de prometer lab.
7. Máscara/IP/binário sempre inteiros em uma linha; comandos comentados passo a passo (o quê, por quê, resultado esperado).
8. Mudança de navegação/identidade/persistência só com aprovação e piloto, replicando após o aval no aparelho.

## 2. Grade curricular integrada — 5 níveis, 59 assuntos

> Contagem: a missão diz 55, as listas somam **59** (10+11+12+13+13). Este planejamento mapeia os 59; decisão de Bruno na seção 10.

Legenda: **Lab atual** = coberto pelo laboratório existente · **Teoria nova** = módulo teórico a criar · **Lab novo** = laboratório a criar (seção 3) · **Referência** = Treino de IPv4 / NETOPS / ferramenta complementar.

### Nível 1 — Fundamentos (10 assuntos)

| # | Assunto | Dono | Observação |
|---|---|---|---|
| 1.1 | Introdução às redes | Teoria nova T1.1 | LAN/WAN, cliente-servidor, papel do técnico |
| 1.2 | Modelo OSI e TCP/IP | Teoria nova T1.2 | Camadas ligadas aos labs (MAC=L2, IP=L3) |
| 1.3 | Equipamentos de rede | Teoria nova T1.3 | Hub/switch/roteador/servidor, modelos do Packet Tracer |
| 1.4 | Ethernet e MAC Address | Teoria T1.4 + **Lab 1** | Tabela MAC já validada no Lab 1 |
| 1.5 | Cabeamento e interfaces | Teoria T1.5 + Lab novo N1.1 | Straight/cross, Auto-MDIX, fibra, interfaces |
| 1.6 | IPv4 | Teoria T1.6 + Referência Treino (Fundamentos) | Estrutura, classes, privado/público |
| 1.7 | Máscaras | Teoria T1.7 + Lab novo N1.2 | Máscara errada como falha intencional |
| 1.8 | Gateway | **Lab 3** + Teoria T1.8 | Gateway em branco no Lab 1 explicado |
| 1.9 | Comandos básicos | **Lab 2** + Teoria T1.9 | Modos IOS, show, salvar |
| 1.10 | Primeiras redes LAN | **Labs 1–3** | Núcleo prático do nível |

### Nível 2 — Redes Intermediárias (11 assuntos)

| # | Assunto | Dono | Observação |
|---|---|---|---|
| 2.1 | Sistema binário | Teoria T2.1 + Referência Treino | Conversão aplicada a máscara |
| 2.2 | Sub-redes | Teoria T2.2 + Referência Treino (Sub-redes) | Método universal |
| 2.3 | CIDR | Teoria T2.3 + Referência Treino (CIDR, só CIDR) | Notação /n, bloco, alinhamento |
| 2.4 | VLSM | **Lab 5** + Referência Treino (VLSM) | Demanda 50/25/10/2 já aplicada |
| 2.5 | Sumarização | Teoria T2.5 + Lab novo N2.1 + Referência Treino | Rotas resumidas matriz–filiais |
| 2.6 | Switching | Teoria T2.6 + **Labs 1, 6** | MAC, broadcast, segmentação L2 |
| 2.7 | VLANs | **Lab 6** | Criação, portas de acesso |
| 2.8 | Trunk 802.1Q | **Lab 6** | Nativa 99 explicada (evolução até 999 no Lab 13) |
| 2.9 | Router-on-a-Stick | **Lab 7** | Subinterfaces .10/.20 |
| 2.10 | SVI | **Lab 2** (gerência) + Lab novo N2.2 (L3) | SVI roteando entra no Nível 4/collapsed core |
| 2.11 | Segmentação de redes | Lab novo N2.3 + Teoria T2.11 | Comparar /24 único × VLANs × sub-redes |

### Nível 3 — Administração de Redes (12 assuntos)

| # | Assunto | Dono | Observação |
|---|---|---|---|
| 3.1 | DHCP | **Lab 8** | Pools, exclusões, bindings |
| 3.2 | DHCP Relay | Lab novo N3.1 | `ip helper-address` prático (hoje só conceito) |
| 3.3 | DNS | Lab novo N3.2 | Servidor DNS no Packet Tracer, resolução × conectividade |
| 3.4 | STP | Lab novo N3.3 + Teoria T3.4 | Root bridge, portas bloqueadas, loop |
| 3.5 | EtherChannel | Lab novo N3.4 | LACP/PAgP conforme suporte da versão |
| 3.6 | Roteamento estático | **Lab 4** | Rota padrão, WAN /30 |
| 3.7 | OSPF | **Lab 9** | Área única + failover |
| 3.8 | ACL | **Lab 10** | Padrão, estendida, access-class |
| 3.9 | NAT | **Lab 11** | Inside/outside |
| 3.10 | PAT | **Lab 11** | Overload com operadora |
| 3.11 | Serviços de rede | Lab novo N3.5 | HTTP/FTP/e-mail no Packet Tracer quando suportado |
| 3.12 | Wireless | Lab novo N3.6 | AP/controladora conforme suporte; senão, declarado e migrado |

### Nível 4 — Redes Avançadas (13 assuntos)

| # | Assunto | Dono | Observação |
|---|---|---|---|
| 4.1 | Arquitetura Core/Distribution/Access | Teoria T4.1 + topologias atuais | Já é o desenho de todos os labs |
| 4.2 | Collapsed Core | Lab novo N4.1 | Switch L3 roteando VLANs |
| 4.3 | HSRP | Lab novo N4.2 | Gateway redundante, VIP |
| 4.4 | Redundância | Labs N4.2 + **Lab 9** (failover) | Links, gateway, caminho |
| 4.5 | OSPF multiárea | Lab novo N4.3 | Área 0 + áreas, sumarização entre áreas |
| 4.6 | Tecnologias WAN | Teoria T4.6 + Lab novo N4.4 | Enlaces, operadora, serial quando aplicável |
| 4.7 | PPP | Lab novo N4.4 | Autenticação PAP/CHAP conforme suporte |
| 4.8 | PPPoE | Lab novo N4.5 | Cliente PPPoE conforme suporte da versão |
| 4.9 | GRE | Lab novo N4.6 | Túnel matriz–filial |
| 4.10 | VPN | Lab novo N4.7 ou EVE-NG declarado | IPsec conforme suporte real; sem simular nativo |
| 4.11 | IPv6 | **Lab 12** + Lab novo N4.8 | DHCPv6, OSPFv3, ACLv6 no avançado |
| 4.12 | Segurança de infraestrutura | Lab novo N4.9 | Port-security, DHCP snooping, DAI |
| 4.13 | Troubleshooting avançado | Trilha N1–N3 (seção 5) | Causa raiz, impacto, documentação |

### Nível 5 — Projetos Profissionais (13 assuntos)

| # | Assunto | Dono | Observação |
|---|---|---|---|
| 5.1 | Pequenas empresas | Projeto P5.1 | LAN única bem feita, DHCP/DNS/wireless |
| 5.2 | Empresas de médio porte | Projeto P5.2 | VLANs, inter-VLAN, ACL, NAT |
| 5.3 | Grandes empresas | Projeto P5.3 | Core/Distribution/Access completo |
| 5.4 | Redes multisite | Projeto P5.4 | Matriz + 2 filiais, OSPF/GRE |
| 5.5 | Matriz e filiais | **Lab 13** (semente) + P5.4 | Integrador atual é a base |
| 5.6 | Provedores de Internet | Projeto P5.5 | PPPoE, NAT em escala, clientes |
| 5.7 | Operadoras de telecomunicações | Projeto P5.6 | Backbone, redundância, NOC |
| 5.8 | Redes de backbone | Projeto P5.6 | OSPF multiárea, sumarização |
| 5.9 | Alta disponibilidade | Projeto P5.7 | HSRP + EtherChannel + failover |
| 5.10 | Resiliência | Projeto P5.7 | Falha intencional e recuperação |
| 5.11 | Simulação de NOC | Referência NETOPS ACADEMY + desafios N1–N3 | Sem duplicar o simulador |
| 5.12 | Auditoria de redes | Projeto P5.8 | Roteiro de verificação show → relatório |
| 5.13 | Projetos completos de infraestrutura | Projetos P5.1–P5.8 | Requisitos → plano → implantação → validação → documentação |

## 3. Laboratórios: existentes + novos (até 10 por nível)

### 3.1 Mapa por nível

| Nível | Labs existentes (sem renumerar) | Labs novos propostos | Total |
|---|---|---|---|
| 1 Fundamentos | 1, 2, 3 | N1.1 Cabeamento/interfaces · N1.2 Máscara e gateway errados | 5 |
| 2 Intermediárias | 5, 6, 7 (+SVI do 2) | N2.1 Sumarização aplicada · N2.2 SVI/switch L3 introdutório · N2.3 Segmentação comparada | 6 |
| 3 Administração | 4, 8, 9, 10, 11 | N3.1 DHCP Relay · N3.2 DNS · N3.3 STP · N3.4 EtherChannel · N3.5 Serviços · N3.6 Wireless | 11 → enxugar para 10 fundindo Serviços+DNS se Bruno aprovar |
| 4 Avançadas | 12 (+13 parcial) | N4.1 Collapsed Core · N4.2 HSRP · N4.3 OSPF multiárea · N4.4 WAN/PPP · N4.5 PPPoE · N4.6 GRE · N4.7 VPN · N4.8 IPv6 avançado · N4.9 Segurança de infraestrutura | 10 |
| 5 Projetos | 13 (semente) | P5.1–P5.8 projetos progressivos | 9 |

Total projetado: 13 existentes + 23 novos + 8 projetos = **44 laboratórios/projetos**, todos abaixo do teto de 10 por nível (com o ajuste do Nível 3 acima).

### 3.2 Os 17 itens por laboratório

Formato atual já cobre: identificação/numeração, objetivo, nível, cenário profissional, topologia visual, plano de endereçamento, configurações comentadas, testes de conectividade, resultado esperado, diagnóstico, correção e desafio final.

Campos novos explícitos a acrescentar (piloto primeiro, depois replicar):
1. **Conhecimentos necessários / pré-requisitos** — assuntos e labs anteriores, com link.
2. **Equipamentos e modelos** — tabela equipamento × modelo × por que esse modelo.
3. **Interfaces e conexões tabeladas** — de/para, interface, cabo, rede.
4. **Dificuldade** separada do nível (guiado / intermediário / independente).
5. **Falha intencional estruturada** — sintoma → investigação → causa raiz → correção → documentação, além do troubleshooting atual.

### 3.3 Progressão dentro de cada nível

Demonstração orientada → configuração acompanhada → exercício com pequenas alterações → integração de equipamentos → cenário corporativo → troubleshooting → desafio independente → projeto completo. Os labs existentes entram na posição correspondente (ex.: Lab 1 = demonstração, Lab 13 = projeto); labs novos preenchem os degraus vazios sem duplicar exercício existente.

## 4. Teoria, quiz, persistência e calculadoras

- **Teoria:** módulo curto por assunto sem dono prático (T1.x–T4.x na grade), ordem didática, explicação antes do exercício, exemplos práticos, ponte explícita para o lab seguinte. Sem copiar conteúdo do Treino de IPv4: endereçamento teórico profundo mora lá, aqui fica o necessário para o lab + referência.
- **Quiz/avaliação:** questões comentadas por nível (conceitual, cálculo, cenário, troubleshooting), gabarito comentado, sem nota/certificado prometido. Quantidade por nível é decisão de Bruno (sugestão: 15/nível no piloto do Nível 1).
- **Persistência:** hoje progresso/tema só em sessão. Formação longa pede persistência local (progresso por lab/nível, tema, quiz) com exportar/importar — mudança visível, decisão de Bruno (seção 10).
- **Calculadoras:** referência guiada ao Treino de IPv4 nos labs de endereçamento (VLSM, sumarização, segmentação): “calcule no Treino, confira aqui”, sem embutir calculadora duplicada.
- **Busca:** ampliar do título/tags/objetivo para comandos e conceitos, quando o volume justificar.

## 5. Troubleshooting e cenários NOC (N1/N2/N3)

Trilha dedicada, reaproveitando falhas dos labs sem repetir a resolução:

- **N1 — operação:** interface down, cabo/porta errada, IP/máscara/gateway errados, ping parcial, DNS × conectividade. Entrega: sintoma, teste, causa, correção, registro.
- **N2 — administração:** VLAN/trunk incorretos, DHCP sem pool/relay, STP bloqueando, EtherChannel desbalanceado, ACL bloqueando, NAT sem tradução.
- **N3 — avançado:** OSPF sem adjacência/multiárea, HSRP split, WAN/PPPoE caindo, GRE/VPN sem túnel, redundância que não assume, impacto e causa raiz documentados.
- Cada desafio: chamado simulado, impacto, investigação com comandos `show`, causa raiz, correção, validação e documentação — ligando ao NETOPS ACADEMY por referência, sem duplicar o simulador.

## 6. Projetos profissionais (Nível 5)

Projetos P5.1–P5.8 progressivos (pequena → média → grande → multisite → ISP → operadora/backbone → alta disponibilidade/resiliência → auditoria), cada um com: requisitos do cliente, topologia Cloud→Core→Distribution→Access, plano de endereçamento, implantação comentada, validação, falha intencional, documentação final. Lab 13 permanece como integrador-semente e pré-requisito declarado.

## 7. Ferramentas complementares (honestidade de ambiente)

Trilha separada declarando o que cada ambiente faz de verdade:

| Ferramenta | Papel na formação | Limite declarado |
|---|---|---|
| Packet Tracer | Ambiente principal dos labs | Recursos variam por versão/modelo; confirmar na versão de Bruno |
| EVE-NG / GNS3 | Imagens reais, VPN/WAN avançado | Exige imagens licenciadas do curso; EVE-NG de Bruno aguarda imagens Cisco |
| Wireshark | Captura e análise de pacotes | Fora do Packet Tracer; captura simulada ≠ real |
| Zabbix / Grafana | Monitoramento e NOC | Conceito + NETOPS; sem simular como nativo |
| Linux | Hosts, serviços, diagnóstico | VM Kali de Bruno já instalada |
| Python / Ansible | Automação de rede | Trilha futura, após base sólida |

## 8. Lotes de implementação (piloto primeiro)

| Lote | Conteúdo | Critério para avançar |
|---|---|---|
| **Lote 0 — Piloto** | Teoria do Nível 1 (T1.1–T1.10 resumida em módulo) + campos novos dos 17 itens em **1 lab piloto** (sugestão: Lab 1) + persistência local se aprovada | Bruno aprova no Galaxy; regressão dos 13 labs limpa |
| Lote 1 — Nível 1 completo | Labs N1.1, N1.2, quiz Nível 1, campos novos nos Labs 2–3 | Validação seção 9 |
| Lote 2 — Nível 2 | Teoria T2.x, labs N2.1–N2.3, referência guiada ao Treino, quiz | Idem |
| Lote 3 — Nível 3 | Labs N3.1–N3.6 (ou 5 fundidos), quiz | Suporte Packet Tracer confirmado por lab |
| Lote 4 — Nível 4 | Labs N4.1–N4.9, quiz; VPN/PPPoE só com suporte confirmado, senão EVE-NG declarado | Idem |
| Lote 5 — Troubleshooting N1–N3 | Desafios por camada, ligação NETOPS | Idem |
| Lote 6 — Nível 5 projetos | P5.1–P5.8 progressivos | Idem |
| Lote 7 — Ferramentas | Trilha EVE-NG/GNS3/Wireshark/Zabbix/Grafana/Linux/Python/Ansible | Sem prometer recurso inexistente |

Navegação dos 5 níveis (lateral/home) entra no Lote 0 como piloto visual aprovado antes de replicar; identidade atual preservada.

## 9. Critérios de validação (Etapa E, por lote)

1. Endereçamento conferido (rede, máscara, gateway, faixa, broadcast) e consistente teoria × topologia × configuração × validação.
2. Topologia × configuração: interface de cada ponta igual ao comando; camadas Cloud→Core→Distribution→Access.
3. Comandos: sintaxe, modo IOS, ordem, resultado esperado; comando “só teste” fora da solução consolidada.
4. Gabarito/quiz: resposta única, comentário passo a passo, sem questão impossível.
5. Duplicidades: assunto com um dono; pré-requisito referenciado em vez de receita repetida.
6. Regressão: 13 labs atuais, busca, filtro, zoom, tema e progresso continuam operacionais; PC e celular sem overflow.
7. Honestidade: lab sem teste no Packet Tracer real declarado “auditado estaticamente”; `.pkt` só verificável; recurso sem suporte migrado e declarado.
8. Relatório do lote (Etapa F): implementado, preservado, testes e pendências.

## 10. Riscos, conflitos e decisões de Bruno

**Riscos/conflitos (da auditoria, com mitigação no plano):**
- Duplicação por autossuficiência (Lab 8 repete Lab 7 etc.) → pré-requisito referenciado; autossuficiência só onde Bruno aprovar.
- Duas fontes de topologia (legado × premium) → fonte única definida no Lote 0 antes de escalar.
- VLAN nativa 99 (Labs 6/7/10) × 999 (Lab 13) → explicar como evolução na teoria T2.8/T4.1, sem “corrigir” o que está certo.
- Volume (44 labs/projetos + teoria + quiz) → lotes pequenos com piloto e aprovação por lote; nada de entrega condensada silenciosa.
- Suporte Packet Tracer (PPP/PPPoE/GRE/VPN/wireless/serviços) → confirmar versão/modelos de Bruno antes de prometer; alternativa EVE-NG declarada.

**Decisões que Bruno precisa tomar (Etapa C):**
1. **Contagem:** manter os **59 assuntos** mapeados ou cortar para 55 (quais 4 saem)?
2. **Persistência:** progresso/tema/quiz salvos no aparelho com exportar/importar, ou manter só sessão?
3. **Navegação:** lateral/home reorganizadas pelos 5 níveis (piloto visual antes), ou manter lista única com filtro por nível?
4. **Nível 3 com 11 labs:** fundir DNS+Serviços para fechar em 10, ou aceitar 11?
5. **Quiz:** quantidade por nível e se entra já no piloto do Nível 1.
6. **Ordem dos lotes:** seguir 0→7 como proposto ou priorizar outro nível (ex.: troubleshooting NOC antes)?
7. **Versão do Packet Tracer e modelos disponíveis** na máquina dele, para confirmar suporte de PPP/PPPoE/GRE/VPN/wireless.
