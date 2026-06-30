# Estudo Aplicado de Protocolos de Rede e sua Aplicabilidade no Sistema NetMaps

**Autor:** Henrique José Giacomel Neto (`108112@aluno.uricer.edu.br`)
**Disciplina:** Redes e Telecomunicações — Trabalho Discente Efetivo (TDE)
**Curso:** Ciência da Computação — Universidade Regional Integrada do Alto Uruguai e das Missões (URI), Erechim/RS
**Repositório do projeto NetMaps:** https://github.com/Duuuuardo/URI-PI-V

---

## Resumo

Este relatório estuda os fundamentos de redes de computadores e mostra como cada um se aplica ao NetMaps, sistema de gestão e mapeamento de rede para provedores de internet criado no Projeto Integrador V. O texto parte dos conceitos da disciplina de Redes e Telecomunicações: a noção de protocolo e de rede, o endereçamento IPv4 com classes, máscara, sub-redes e CIDR, as topologias e os equipamentos de rede, os meios de transmissão com destaque para a fibra óptica, e os protocolos de transporte e de aplicação como TCP, HTTP, HTTPS, TLS, DNS, PPPoE, BGP e SNMP. Para cada tema, o relatório aponta um ponto concreto do NetMaps, como o endereço IP no cadastro dos links, a topologia em estrela dos pontos de presença e das caixas de distribuição, as rotas de fibra no mapa e o monitoramento do status dos enlaces. Os conceitos de redes sustentam a operação técnica de um provedor de internet.

**Palavras-chave:** Redes de Computadores, Endereçamento IPv4, Topologias, Fibra Óptica, Protocolos, NetMaps.

---

## 1. Introdução

Um provedor de internet conecta milhares de assinantes à internet por meio de equipamentos espalhados por várias cidades, cabos de fibra óptica e enlaces contratados de outras operadoras. Os conceitos de redes de computadores sustentam essa operação: eles definem como os dispositivos ganham endereço, como o sinal trafega pelo meio físico e como os protocolos organizam a comunicação.

Este relatório estuda esses fundamentos e os relaciona ao NetMaps, sistema de gestão e mapeamento de rede para provedores de internet criado no Projeto Integrador V. O NetMaps modela elementos reais de um provedor: pontos de presença (POPs), caixas de distribuição (CTOs), rotas de fibra, links de internet e clientes georreferenciados. Esse conjunto dá um cenário concreto para examinar a teoria de redes na prática.

O texto segue os módulos da disciplina de Redes e Telecomunicações: conceitos iniciais, endereçamento IPv4, topologias e equipamentos, meios de transmissão e protocolos. Cada seção descreve um tema e aponta onde ele atua na operação que o NetMaps modela.

## 2. Conceitos iniciais de redes

### 2.1 Rede, protocolo e Ethernet

Uma rede reúne componentes de hardware, componentes de software, protocolos e meios de comunicação entre, no mínimo, dois pontos, e tem como objetivo compartilhar dados e recursos. Um protocolo é o conjunto de regras que governa essa comunicação: ele define o formato dos dados e o modo como os dispositivos os enviam e recebem, o que permite a equipamentos de fabricantes diferentes conversarem entre si.

As redes se classificam pelo alcance. Uma LAN (Local Area Network) cobre uma área pequena, como uma sala ou um prédio. Uma MAN (Metropolitan Area Network) interliga pontos por uma cidade. Uma WAN (Wide Area Network) cobre longas distâncias, entre cidades ou países. A Ethernet, criada por Robert Metcalfe na Xerox em 1973 e padronizada pelo IEEE na norma 802.3, foi o primeiro protocolo de rede de uso comum e segue como o mais usado nas redes locais.

### 2.2 O modelo TCP/IP

O modelo TCP/IP divide a comunicação em rede em quatro camadas, cada uma com uma responsabilidade. A camada de acesso à rede transmite os bits e liga dispositivos vizinhos. A camada de internet endereça e encaminha pacotes entre redes distintas, com o IP no centro. A camada de transporte liga processos de ponta a ponta, pelo TCP e pelo UDP. A camada de aplicação reúne os protocolos que os programas usam, como HTTP, DNS e SNMP. Uma requisição do NetMaps desce da camada de aplicação até a camada de internet, chega ao destino e volta pelo caminho inverso com a resposta.

## 3. Endereçamento IPv4

Uma rede usa três tipos de endereço. O endereço MAC vem gravado no hardware da placa e encaminha o quadro ao dispositivo correto, salto a salto. O endereço de rede, ou endereço lógico de nível 3, agrupa os dispositivos em redes e sub-redes e leva o pacote até a rede correta de ponta a ponta. O endereço de porta, de nível 4, identifica a aplicação dentro do dispositivo. O protocolo ARP (Address Resolution Protocol) associa um endereço IP ao endereço MAC correspondente.

Um endereço IPv4 tem 32 bits, escritos em quatro octetos de 0 a 255, como 192.168.10.5. O endereço divide-se em uma parte de rede e uma parte de host. O administrador pode atribuir o endereço de forma estática ou deixar o serviço DHCP (Dynamic Host Configuration Protocol) atribuí-lo: o dispositivo solicita e o servidor responde com um endereço livre. O IPv6, com 128 bits, amplia esse espaço diante do esgotamento do IPv4.

O IPv4 organiza os endereços em classes. A classe A reserva o primeiro octeto para a rede e atende redes grandes; a classe B usa dois octetos; a classe C usa três octetos e atende redes pequenas, com até 254 hosts. A máscara de sub-rede marca quais bits do endereço identificam a rede e quais identificam o host, e permite dividir uma rede em sub-redes menores. A notação CIDR (Classless Inter-Domain Routing) escreve a máscara como o número de bits de rede após uma barra, como em 135.41.0.0/17, e contorna a falta de endereços ao alocar blocos sob medida. A IANA, representada no Brasil pelo CGI.br, distribui os blocos de endereços.

## 4. Topologias e equipamentos de rede

### 4.1 Topologias

A topologia descreve como a rede liga os seus pontos. Na topologia em barra, todos compartilham um único canal, e uma falha nesse canal derruba a rede inteira. Na topologia em anel, a comunicação circula e um token controla o acesso ao meio, como nas redes Token Ring. Na topologia em estrela, os equipamentos ligam-se a um ponto central que encaminha o tráfego; ela domina as redes atuais por ser flexível e por isolar a falha de cada cabo. A topologia em malha liga os nós por vários caminhos diretos, o que dá rotas alternativas, e a topologia ponto a ponto liga apenas dois nós.

### 4.2 Equipamentos

Cada equipamento atua em um nível da rede. O repetidor amplia e retransmite o sinal; o hub é um repetidor que entrega uma topologia em estrela e repassa o sinal a todas as portas. A ponte (bridge) encaminha quadros pelo endereço de destino e aprende em qual porta cada dispositivo está. O switch dá a cada estação uma conexão direta e envia cada quadro só à porta de destino, o que reduz a disputa pelo meio. O roteador trabalha no nível 3, divide a rede em sub-redes e encaminha pacotes entre elas pelo endereço lógico, seguindo as rotas que o administrador configura.

## 5. Meios de transmissão

### 5.1 Cabo coaxial e par trançado

O cabo coaxial usa um condutor central e uma malha que o blinda contra interferência, e serviu às primeiras redes Ethernet em topologia de barra, com conectores BNC. Hoje o par trançado domina as redes locais. Ele vem sem blindagem (UTP) ou com blindagem (STP), usa o conector RJ-45 e tem o trançado dos pares para cancelar a interferência. A EIA/TIA padroniza os cabos em categorias: a categoria 5e atende 1 Gbps, a 6 chega a 10 Gbps em distâncias curtas e a 6a a 10 Gbps em até 100 metros. Os padrões de pinagem 568A e 568B definem a ordem dos fios no conector.

### 5.2 Fibra óptica

A fibra óptica transmite luz em vez de eletricidade. A luz viaja pelo núcleo de vidro e o revestimento (cladding), com índice de refração menor, reflete a luz de volta para o núcleo pelo fenômeno da reflexão interna total. Uma capa e uma malha de kevlar protegem o conjunto. A fonte de luz é um LED, para curtas distâncias, ou um diodo laser, para longas distâncias. A fibra monomodo conduz a luz por um único caminho e atende longas distâncias com pouca atenuação; a fibra multimodo usa um núcleo maior e vários caminhos, com mais atenuação e alcance menor. Comparada ao cobre, a fibra carrega muito mais dados, ocupa menos espaço, dispensa repetidores frequentes e não sofre interferência eletromagnética, o que a tornou a base do acesso por fibra até o assinante (FTTH).

## 6. Protocolos de transporte e de aplicação

### 6.1 TCP e UDP

A RFC 9293 descreve o Transmission Control Protocol (TCP), que opera na camada de transporte e entrega os dados de forma ordenada e confiável, com controle de fluxo e retransmissão de pacotes perdidos. O User Datagram Protocol (UDP), da RFC 768, dispensa a conexão e a garantia de entrega, ganha em leveza e atende aplicações sensíveis a atraso, como voz e vídeo. O tráfego web de um provedor corre sobre o TCP.

### 6.2 ICMP

A RFC 792 define o Internet Control Message Protocol (ICMP), que carrega mensagens de controle e diagnóstico da rede. O ping e o traceroute usam o ICMP para checar se um destino responde e medir o tempo de ida e volta dos pacotes, a latência. Esse mecanismo embasa a verificação de disponibilidade dos enlaces num provedor.

### 6.3 HTTP, HTTPS e TLS

A RFC 9110 consolida o Hypertext Transfer Protocol (HTTP), protocolo de aplicação que rege a troca de mensagens entre clientes e servidores na web, no modelo de requisição e resposta. As aplicações web atuais montam serviços REST sobre o HTTP e trocam dados em JSON. O HTTPS acrescenta uma camada de criptografia por TLS, definido na RFC 8446, que garante a confidencialidade e a integridade da comunicação, cifra os dados entre cliente e servidor e confirma a identidade do servidor por certificados digitais.

### 6.4 DNS

A RFC 1035 descreve o Domain Name System (DNS), que traduz nomes de domínio em endereços IP. Sem ele, o acesso a um serviço exigiria decorar endereços numéricos. Os provedores mantêm servidores DNS recursivos para responder as consultas dos assinantes e acelerar o acesso aos sites mais procurados.

### 6.5 PPPoE

A RFC 2516 define o Point-to-Point Protocol over Ethernet (PPPoE), que encapsula o PPP sobre redes Ethernet. Os provedores usam o PPPoE para autenticar assinantes e controlar o acesso à internet: cada conexão fica atrelada a um usuário e a uma senha, e o provedor aplica as regras do plano contratado, como a velocidade.

### 6.6 BGP

A RFC 4271 define o Border Gateway Protocol versão 4 (BGP-4), protocolo de roteamento entre sistemas autônomos (AS) que sustenta a internet. O BGP troca informações de alcance de redes entre operadoras e escolhe os caminhos do tráfego. Um provedor usa o BGP para se ligar aos seus fornecedores de trânsito IP e anunciar os próprios blocos de endereços.

### 6.7 SNMP

A RFC 1157 define o Simple Network Management Protocol (SNMP), que monitora e gerencia equipamentos de rede a distância. Um sistema de gerência usa o SNMP para coletar métricas como tráfego, disponibilidade e temperatura dos dispositivos e para receber alertas, os traps, quando algo falha. Com ele, um provedor automatiza o monitoramento da rede.

## 7. Aplicabilidade no projeto NetMaps

O NetMaps reúne, num só sistema, a operação técnica e a operação comercial de um provedor. Por isso, os conceitos estudados aparecem no seu funcionamento, uns na prática, outros como evolução prevista. O quadro a seguir resume essa relação.

| Conceito ou protocolo | Aplicação no NetMaps |
|-----------------------|----------------------|
| Endereçamento IPv4 | Campo de endereço IP no cadastro dos links de internet; endereçamento dos POPs, CTOs e clientes no mapa. |
| Topologia em estrela | O POP central concentra a rede e liga as CTOs, que distribuem a fibra até as regiões atendidas. |
| Roteador e switch | Equipamentos que o mapa representa nos pontos de presença e que encaminham o tráfego do provedor. |
| Fibra óptica (FTTH) | Rotas de fibra desenhadas no mapa, com nome, cor e capacidade de cada cabo. |
| HTTP / REST | Comunicação entre o front-end React e a API REST em Spring Boot, com troca de dados em JSON. |
| HTTPS / TLS | Cifragem do tráfego da aplicação e proteção do token de autenticação (JWT) e das credenciais. |
| ICMP | Base do módulo de monitoramento, que checa o status e a latência dos enlaces e grava o histórico de conexão. |
| SNMP | Coleta real de métricas dos equipamentos, evolução prevista do monitoramento hoje simulado. |
| PPPoE | Autenticação de assinantes; corresponde ao vínculo entre cliente e plano contratado no sistema. |
| BGP | Relação com os provedores de trânsito cadastrados como fornecedores, como Vivo, Claro e Algar. |

O endereçamento IPv4 aparece no cadastro de links do provedor: cada enlace guarda o seu endereço IP, a velocidade e o status, conforme a figura abaixo. O sistema também trata o provedor como uma rede que se divide em regiões, ideia que a teoria de sub-redes sustenta. A topologia da rede segue o modelo em estrela: um POP central concentra os enlaces e liga as CTOs, que levam a fibra até os bairros e as cidades vizinhas.

![Cadastro de links de internet com endereço IP, velocidade e status](img/links-ip.png)
*Figura 1 – Cadastro de links de internet com endereço IP, velocidade e status.*

O mapa da rede materializa as topologias e os meios de transmissão estudados, como mostra a figura abaixo: os POPs concentram a rede, as CTOs distribuem a fibra e as rotas de fibra ligam esses pontos, cada uma com a sua capacidade. O monitoramento do sistema repete a ideia do ICMP: a cada cinco minutos, uma rotina checa o status e a latência de cada link e grava um histórico de conexão. Na camada de aplicação, o front-end em React conversa com a API em Spring Boot por HTTP e JSON, sob HTTPS quando publicado, e o token JWT depende do TLS para não vazar em trânsito.

![Mapa da rede com POPs, CTOs e rotas de fibra do provedor](img/mapa-rede.png)
*Figura 2 – Mapa da rede com POPs, CTOs e rotas de fibra do provedor.*

## 8. Considerações finais

Os fundamentos de redes de computadores sustentam cada parte da operação de um provedor de internet. Ao ligar os conceitos de protocolo, endereçamento IPv4, topologias, equipamentos, meios de transmissão e protocolos de aplicação ao NetMaps, este relatório mostrou onde cada tema atua, da infraestrutura física de fibra até a comunicação da aplicação web.

O NetMaps serviu de cenário concreto para a análise, já que modela elementos reais de um provedor. O endereçamento IP, a topologia em estrela e as rotas de fibra aparecem direto no sistema; protocolos como SNMP e BGP descrevem processos que o sistema representa ou vai automatizar. Como próximo passo, ligar o monitoramento ao SNMP e coletar métricas reais dos equipamentos aproxima o sistema da operação de um provedor de verdade.

## Referências

- LUCAS, Marcos A. *Conceitos teóricos iniciais.* Material da disciplina de Redes e Telecomunicações, Curso de Ciência da Computação, URI Erechim, 2026.
- LUCAS, Marcos A. *Endereçamento IPv4.* Material da disciplina de Redes e Telecomunicações, Curso de Ciência da Computação, URI Erechim, 2026.
- LUCAS, Marcos A. *Topologias de rede e equipamentos básicos.* Material da disciplina de Redes e Telecomunicações, Curso de Ciência da Computação, URI Erechim, 2026.
- LUCAS, Marcos A. *Cabeamento e tipos de cabos: coaxial, par trançado e fibra óptica.* Material da disciplina de Redes e Telecomunicações, Curso de Ciência da Computação, URI Erechim, 2026.
- MOZILLA. MDN Web Docs. *Visão geral do protocolo HTTP.* https://developer.mozilla.org/pt-BR/docs/Web/HTTP
- MOZILLA. MDN Web Docs. *Transport Layer Security (TLS).* https://developer.mozilla.org/pt-BR/docs/Glossary/TLS
- NÚCLEO DE INFORMAÇÃO E COORDENAÇÃO DO PONTO BR (NIC.br). *IPv6.br: o protocolo IP e o endereçamento na internet.* https://ipv6.br/
- REGISTRO.BR. *Domínios e o sistema de nomes (DNS).* https://registro.br/
- COMITÊ GESTOR DA INTERNET NO BRASIL (CGI.br). *Governança e gestão de endereços IP no Brasil.* https://www.nic.br/
- NETMAPS. *Repositório do projeto NetMaps (URI-PI-V).* https://github.com/Duuuuardo/URI-PI-V
