# Laboratório Packet Tracer

Formação completa de **Redes de Computadores, Infraestrutura e Telecomunicações**, do absoluto zero ao nível profissional, com o **Cisco Packet Tracer** como principal ambiente de aprendizagem prática.

**Acesse:** https://brunopessoa89-sudo.github.io/laboratorio-packet-tracer/

> Grátis, sem conta. O progresso fica salvo no próprio aparelho (navegador), com exportar/importar em JSON.

## O que tem dentro

| Recurso | Quantidade |
| --- | ---: |
| Níveis de formação | 5 |
| Assuntos mapeados | 59 |
| Laboratórios e projetos resolvidos e comentados | 41 |
| Desafios de troubleshooting NOC (N1/N2/N3) | 17 |
| Questões de quiz comentadas | 75 (15 por nível) |
| Ferramentas complementares | 8 |
| Passos da trilha de progresso | 200 |

## Os 5 níveis

1. **Fundamentos** — introdução às redes, modelo OSI e TCP/IP, equipamentos, Ethernet e MAC Address, cabeamento e interfaces, IPv4, máscaras, gateway, comandos básicos e primeiras redes LAN.
2. **Redes Intermediárias** — sistema binário, sub-redes, CIDR, VLSM, sumarização, switching, VLANs, trunk 802.1Q, Router-on-a-Stick, SVI e segmentação de redes.
3. **Administração de Redes** — DHCP, DHCP Relay, DNS, STP, EtherChannel, roteamento estático, OSPF, ACL, NAT, PAT, serviços de rede e wireless.
4. **Redes Avançadas** — arquitetura Core/Distribution/Access, Collapsed Core, HSRP, redundância, OSPF multiárea, tecnologias WAN, PPP, PPPoE, GRE, VPN, IPv6, segurança de infraestrutura e troubleshooting avançado.
5. **Projetos Profissionais** — pequenas, médias e grandes empresas, redes multisite, matriz e filiais, provedores de Internet, operadoras de telecomunicações, backbone, alta disponibilidade, resiliência, simulação de NOC, auditoria de redes e projetos completos de infraestrutura.

## Cada laboratório apresenta

Identificação e numeração, objetivo de aprendizagem, nível de dificuldade, conhecimentos necessários, situação profissional simulada, **topologia visual**, equipamentos e modelos, interfaces e conexões, plano de endereçamento IP, **configurações comentadas passo a passo** (o que faz, por que faz e o resultado esperado), testes de conectividade, resultado esperado, falha intencional, diagnóstico, correção e desafio final.

A progressão vai da demonstração orientada ao projeto completo: configuração acompanhada → pequenas alterações → integração de equipamentos → cenário corporativo → troubleshooting → desafio independente.

## Topologias

Todas as topologias seguem o conceito **Cloud → Core → Distribution → Access** — nuvem/operadora/WAN no topo, roteadores no core, switches em distribution e PCs/servidores em access — no padrão visual estilo Cisco Packet Tracer: ícones de roteador, switch, PC e servidor, **interface rotulada em cada ponta de cada link**, indicadores de link ativo, rede e demanda de hosts anotadas e **ampliar em tela cheia com zoom**. Máscara, IP e binário sempre inteiros em uma única linha.

## Como usar

1. Abra o link acima no PC ou no celular.
2. Siga o cartão **“Continuar de onde parou”** — a trilha recomendada é teoria → laboratórios → quiz de cada nível, sem nada bloqueado.
3. Monte cada laboratório no seu Cisco Packet Tracer seguindo a topologia e o plano de endereçamento, configure com os comandos comentados e valide com os testes indicados.
4. Marque teoria lida, laboratório concluído e quiz respondido — o progresso é salvo no aparelho e pode ser exportado/importado em JSON.

## Troubleshooting e NOC

Trilha dedicada com 17 desafios (5 N1, 6 N2 e 6 N3): chamado, impacto, hipóteses, investigação com comandos `show` comentados, causa raiz, correção, validação e documentação copiável — interface indisponível, endereçamento, VLAN/trunk, DHCP, DNS, STP, EtherChannel, OSPF, ACL, NAT, WAN e redundância.

## Ferramentas complementares

EVE-NG, GNS3, Wireshark, Zabbix, Grafana, Linux, Python e Ansible, com o limite honesto de cada ambiente: o que dá para praticar no Packet Tracer e o que exige outro ambiente (por exemplo, PPPoE é declarado para EVE-NG/GNS3, sem simulação fingida).

## Estrutura do repositório

```text
index.html                                  Aplicativo completo (arquivo único, HTML/CSS/JS)
README.md                                   Este documento
docs/auditoria-expansao-2026-12-30.md       Auditoria do projeto antes da expansão
docs/planejamento-expansao.md               Grade curricular e plano de implementação
.nojekyll                                   Publicação direta no GitHub Pages
```

O aplicativo é um único arquivo HTML estático, sem banco de dados e sem servidor: teoria, laboratórios, quiz, topologias e progresso vivem na página e no armazenamento local do navegador. A única dependência externa são as fontes do Google Fonts; sem elas, a página usa as fontes do sistema.

## Limitações declaradas

- Os laboratórios foram **auditados estaticamente** (topologias, interfaces, endereçamento, sintaxe e ordem dos comandos, resultados esperados). **Não há arquivos `.pkt`** neste repositório e nenhum laboratório novo foi executado no Packet Tracer real durante a produção: um laboratório só está confirmado funcional depois de montado e aprovado nos testes na máquina de quem estuda.
- Comandos e recursos podem variar conforme a versão do Packet Tracer e o modelo do equipamento; quando isso importa, o laboratório declara a ressalva.
- O progresso fica no navegador do aparelho; trocar de aparelho exige exportar e importar o JSON.

## Fontes e referências

Conteúdo construído a partir da documentação e dos currículos oficiais de redes (Cisco NetAcad/IOS, RFCs do IETF) e da prática de campo em NOC, backbone, fibra óptica, GPON e FTTH. A auditoria e o planejamento da expansão estão em [`docs/`](docs/).

## Licença

A definir pelo autor.
