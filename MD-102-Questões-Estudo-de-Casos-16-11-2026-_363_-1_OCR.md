# Conteúdo extraído por OCR de MD-102-Questões-Estudo-de-Casos-16-11-2026-_363_-1.html

## Página/Imagem 1 (imagens/img_1.png)

MD-102

Administrador de
Pontos de Extremidade

Preparatorio Bale
Certificação

Elaborador: Edoardo Krause

InterOp — Excelência em Capacitação Profissional

---

## Página/Imagem 2 (imagens/img_2.png)

Questão (Tópico: Exame A) Tópico 1

HOTSPOT

Estudo de caso

Visão geral

A ADatum Corporation é uma empresa de consultoria com sede em Montreal e filiais em Seattle e Nova York.
A ADatum possui uma assinatura do Microsoft 365 ES.

Ambiente

Ambiente de rede

A rede contém um dominio do Active Directory local chamado adatum.com. O dominio contém os servidores mostrados na tabela a seguir.

Nome Sistema operacional Função
DCI Windows Server 2019 Controlador de dominio,
Servidor? Windows Server 2016 Servidor membro
Servidor 2 Windows Server 2019

ADatum possui um locatário hibrido do Azure AD chamado adatumcom.
Usuários e grupos

O locatário adatum.com contém os usuários mostrados na tabela a seguir.
[7 Nome Função do Azure AD T Membro de
[Usuario GrupoA
usuário local de dispositivo ngressado no Azwe AD |GrupoB |
Usuários | Grupo À, Grupo &
[usuário 4 | Administrador Global Grupo 1

Todos os usuários têm uma licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3 atribuídas
O Enterprise State Roaming está habilitado para o Grupo 1 e o Grupo A
O Grupo 1 e o Grupo 2 têm um tipo de associação Atribuido.

ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir.

[7 Nome Membro de Escopo (Tags) |]
Grupo 1 2 7
— Grupo, Grupo? nun?

Eta

posto
Daseatve
EI

Pessoal
Pessoal Grupo 2 frau?

Corporativo [Grupo 3 i

Os dispositivos Windows 10 estão ingressados no Azure AD e registrados no Microsoft Intune.
Os dispositivos Windows 10 estão configurados conforme mostrado na tabela a seguir.

Nome Criptografia de unidade BitLocker inicialização segura | Conexão VPN 7
(BitLocker)
Dispositivo 1 Sim Não VPNT
Ospostno? [Sim Sim VPN1, VPN3
Dispositivo 3 Não Não VPN3
Dispositivo & Não [Sim Nenhuma
Dispositivo 5 Sim, Não Nenhuma

Todos os dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Folder1.
Configuração do Microsoft Intune:
O Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir.

| Atribuição
igir somente BitLocker — [Grupo 1
Exigir somente Inicialização segura Grupo 1
Política 3 | Exigir BitLo< zação Se Grupo 2

---

## Página/Imagem 3 (imagens/img_3.png)

E ntero

As configurações da politica de conformidade são mostradas na figura a seguir.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma "Política de Conformidade de
Dispositivo Integrada", que é refletida no monitoramento do dispositivo.

Marcar dispositivos sem politica de conformidade atribuída como © Não em conformidade )

Detecção aprimorada de jailbreak © ( Ativado

Periodo de validade do status de conformidade (dias) © | 30

As configurações de Registro Automático têm as seguintes configurações:

Escopo de usuário MDM: Grupo A;

Escopo de usuário MAM: Grupo B.

Você possui um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso controlado a pastas:
Nome: Protection1

; Proteção de pasta: Habilitar;

Lista de aplicativos que têm acesso a pastas protegidas: C:\*\AppA.exe;

Lista de pastas adicionais que precisam ser protegidas: D:\Folder1;

Atribuições:

Grupos incluídos: Grupo 2, Grupo B.

Configuração do Windows Autopilot

: À ADatum possui um perfil de implantação do Windows Autopilot configurado conforme mostrado na imagem a seguir.

Criar perfil

PC com Windows
SW wsiertises — Experiência inicial (OOBE) Vv Tarefas 4 Revisão + criação
Resumo

Noções báscas

na Perfil

Descrição --
Converter todos os dispositivos de destino para o Autopilot Sim

Tipo de dispositivo PC com Windows

Experiência inicial (OOBE)

---

## Página/Imagem 4 (imagens/img_4.png)

Modo de implantação Orientado pelo usuário

Ingressar no Azure AD como Ingressado no Azure AD
Ignorar verificação de conectividade com o AD (prévia) No

Idioma (Região) Padrão do sistema operacional
Configurar teclado automaticamente Sim

Termos de Licença de Software da Microsoft Ocultar

Configurações de privacidade Ocultar

Ocultar opções de alteração de conta Ocultar

Tipo de conta de usuário Padrão

Permitir OOBE White Glove No

Aplicar modelo de nome do dispositivo No

Atribuições

Grupos incluídos Grupo 1

Grupos excluídos Grupo 2

Atualmente, não há dispositivos implantados usando o Windows Autopilot.

O conector do Intune para Active Directory está instalado no Servidor 1.

Requisitos e

Alterações Planejadas

A ADatum planeja implementar as seguintes alterações:

Adquirir um novo dispositivo Windows 10 denominado Device6 e registrá-lo no Intune.

Os novos computadores serão implantados usando o Windows Autopilot e serão ingressados no Azure AD de forma híbrida.

Implantar um perfil de configuração de limite de rede com as seguintes configurações:
Nome: Boundary1

Limite de rede: 192.168.1.0/24

Etiquetas de escopo: Tag1

Atribuições:

Grupos incluídos: Group1, Group2

---

## Página/Imagem 5 (imagens/img_5.png)

E ntero

Implante dois perfis de configuração de VPN chamados Connection e Connection? com as seguintes configurações:
Nome: Connection1

Nome da conexão: VPN1

Tipo de conexão: L2TP

Atribuições:

Grupos incluídos: Grupo1, Grupo2, GrupoA

Grupos excluídos: —

Nome: Connection?

Nome da conexão: VPN2

Tipo de conexão: IKEv2

Atribuições:

Grupos incluídos: GrupoA

Grupos excluídos: GrupoB

Requisitos técnicos

A ADatum deve atender aos seguintes requisitos técnicos:

Os usuários do GrupoA devem poder implantar novos computadores.

O esforço administrativo deve ser minimizado.

Para cada uma das seguintes afirmações, selecione Sim se a afirmação for verdadeira. Caso contrário, selecione Não.
NOTA: Cada seleção correta vale um ponto.

Área de Respostas

Declarações sim No
O Usuário pode criar um arquivo chamado DiPastaNiarquivo! txt no Dispositivo 4 usando o
o Bloco de Notas.
O Usuário 2 pode remover DiPastal da lista de pastas protegidas no o o
Dispositivo 2.
O Usuario 3 pode criar um arquivo chamado CAUsuáriosWsuário3tárea de Trabalholarquivo! txt o o

no Dispositivo 2 executando um script personalizado do Windows PowerShell

---

## Página/Imagem 6 (imagens/img_6.png)

E Intero

Resposta correta:

Área de Respostas

Afirmações Sim Não
O Usuário 1 pode criar um arquivo chamado D:\Pastat\arquivol.txt no Dispositivo 4 usando Fo) (0)
o Bloco de Notas.
O Usuario 2 pode remover D:\Pasta1 da lista de pastas protegidas no (O o
Dispositivo 2
O Usuário 3 pode criar um arquivo chamado C\Usuarios\Usuario3\Area de Trabalholarquivol.txt fo) o

no Dispositivo 2 executando um script personalizado do Windows PowerShell

---

## Página/Imagem 7 (imagens/img_7.png)

nº 2 (Tópico: Tópico 1

Visão geral do estudo de caso
A ADatum Corporation é uma empresa de consultoria com sede em Montreal e filiais em Seattle e Nova York.
A ADatum possui uma assinatura do Microsoft 365 ES. Ambiente

Ambiente
de rede
A rede contém um domínio Active Directory local chamado adatum.com. O domínio contém os servidores mostrados na tabela a seguir.

Nome Sistema operacional
DC1 Windows Server 2019 Controlado
gonad, Windows Server 2016 Servidor
Servidor? Windows Server 2019 |servidor

A ADatum possui um tenant híbrido do Azure AD chamado adatum.com.

Usuários e grupos
O tenant adatum.com contém os usuários mostrados na tabela a seguir.

Nome Função do Azure AD Membro de”
Usuario’ | Administrador de Dispositivos na Nuvem, Grupo
(Usuário2” Administrador Local de Dispositivos Ingressados no Azure AD [Grupo B
Usuario? [Leitor Global EE GrupoA, Grupo B
[usuarios [Administrador Global forupo1

Todos os usuários possuem uma licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3.
O roaming corporativo está habilitado para o Grupo 1 e o Grupo A.
O Grupo 1 e o Grupo 2 têm o tipo de associação "Atribuído”

Dispositivos
A ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir.
__Nome | Tipo _ Membro de Escopo (Tags) |
|Dispositwvo Icorporativo | jGrupot  |Padrão
Diposituo2 | Corporativo | Grupo 1, Grupo 2  |ftwstez
Dispositvos [Pessoal __ 7 [Grupo Etquetat
[Dispositivos |Pessoal Grupo 2 Etqueta 2
DipositvoS [Corporativo Grupo 3 Padrão,

Os dispositivos Windows 10 estão ingressados no Azure AD e registrados no Microsoft Intune.
Os dispositivos Windows 10 estão configurados conforme mostrado na tabela a seguir.

Nome Criptografia de Unidade BitLocker | InculzaçãoSegura Conexão VPN
(BitLocker)
[Dispositvol | Sim Peet No VPN1
Dispositivo 2 Sim Sim VPN1, VPN3
Dispositivo 3 No No VPN3
Dispositivo 4 No Sim Nenhum
Dispositivo 5 Sim No Nenhum

Todos os dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Folder1
Configuração do Microsoft Intune
O Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir.

Nome Configuração Atribuição |
Política 1 | Exigir somente BitLocker | Grupo 1,
Política 2 Exigir somente Inicialização Segura Grupo 1
Politica 3 | Exigir BitLocker Grupo 2

---

## Página/Imagem 8 (imagens/img_8.png)

E Intero

As configurações da política de conformidade são mostradas na seguinte figura.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma “Política de Conformidade do Dispositivo Integrada”
Política de Conformidade, que é refletida no monitoramento do dispositivo.

Marcar dispositivos sem politica de conformidade atribuida como © Não em conformidade )

(CT Rivado

Detecção aprimorada de jailbreak

Periodo de validade do status de conformidade (dias) © 30 v

As configurações de Registro Automático têm as seguintes configurações:

Escopo de usuário MDM: Grupo A

Escopo de usuário MAM: Grupo B

Você tem um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso controlado a pastas:
Nome: Protection1

Proteção de pastas: Habilitar

Lista de aplicativos que têm acesso a pastas protegidas: C:\*\AppA.exe

Lista de pastas adicionais que precisam ser protegidas: D:\Folder1

Atribuições:

Grupos incluídos: Grupo 2, Grupo B

Configuração do Windows Autopilot

A ADatum possui um perfil de implantação do Windows Autopilot configurado conforme mostrado na imagem a seguir.

Criar perfil

PC com Windows

A tugiestiscas SM Experiência inicial (OOBE) “ Tarefas 4) Revisar + criar

Resumo

Noçõesbásicas

Noms: Perfil 1

Descrição =
Converter todos os dispositivos de destino para o Autopilot Sim

Tipo de dispositivo PC com Windows

---

## Página/Imagem 9 (imagens/img_9.png)

E ntero

Experiência inicial (OOBE)

Modo de implantação Orientado pelo usuário
Ingressar no Azure AD como Ingressado no Azure AD
Ignorar verificação de conectividade com o AD (prévia) Não
Idioma (Região) Padrão do sistema operacional
Configurar teclado automaticamente Sim
Termos de Licença de Software da Microsoft Ocultar
Configurações de privacidade Ocultar
Ocultar opções de alteração de conta Ocultar
Tipo de conta de usuário Padrão
Permitir OOBE White Glove Não
Aplicar modelo de nome de dispositivo Não
Atribuições
Grupos incluídos Grupo 1
Grupos excluídos Grupo 2

Atualmente, não há dispositivos implantados usando o Windows Autopilot.
O conector do Intune para o Active Directory está instalado no Servidor 1.

Requisitos

Alterações Planejadas

A ADatum planeja implementar as seguintes alterações:

Adquirir um novo dispositivo Windows 10 chamado Device6 e registrá-lo no Intune.

Novos computadores serão implantados usando o Windows Autopilot e serão ingressados no Azure AD híbrido.
Foi implementado um perfil de configuração de limite de rede com as seguintes configurações:

Nome: Limite?

Limite de rede: 192.168.1.0/24

Etiquetas de escopo: Etiqueta!

---

## Página/Imagem 10 (imagens/img_10.png)

E Intero

Atribuições:

Grupos incluídos: Grupo1, Grupo2

Implante dois perfis de configuração de VPN chamados Connection! e Connection2 com as seguintes configurações:
Nome: Connection1

Nome da conexão: VPN1

Tipo de conexão: L2TP

Atribuições:

Grupos incluídos: Grupo1, Grupo2, GrupoA
Grupos excluídos: —

Nome: Connection?

Nome da conexão: VPN2

Tipo de conexão: IKEv2

Atribuições:
Grupos incluídos: GrupoA
Grupos excluídos: GrupoB

Requisitos técnicos

A ADatum deve atender aos seguintes requisitos técnicos:

Os usuários do GrupoA devem poder implantar novos computadores.
O esforço administrativo deve ser minimizado.

Quais dispositivos são registrados usando o serviço de implantação do Windows Autopilot?

A. Somente o dispositivo 1
B. Somente o dispositivo 3
C. Somente os dispositivos 1 e 3

D. Dispositivo 1, Dispositivo 2 e Dispositivo 3

---

## Página/Imagem 11 (imagens/img_11.png)

E Intero

Quais dispositivos são registrados usando o serviço de implantação do Windows Autopilot?

A. Somente o dispositivo 1 (EMEETI

B. Somente o dispositivo 3

C. Somente os dispositivos 1 e 3

D. Dispositivo 1, Dispositivo 2 e Dispositivo 3

---

## Página/Imagem 12 (imagens/img_12.png)

Questão n° 3 (Tópico: Exame A)

Visão geral do estudo de caso
A ADatum Corporation é uma empresa de consultoria com sede em Montreal é liais em Seattle e Nova York
A ADatum possui uma assinatura do Microsoft 365 E5. Ambiente

Ambiente
de rede
A rede contém um dominio Active Directory local chamado adatum.com. O dominio contém os servidores mostrados na tabela a seguir.
Nome, Sistema operacional Função
Det ‘Windows Server 2019 Centra de domino
Servidor Windows Server 2016 Servidormembro
Servidor 2 Windows Server 2019 |Servidormembro

A ADatum possui um tenant híbrido do Azure AD chamado adatum.com.

Usuários e grupos
O tenant adatum.com contém os usuários mostrados na tabela a seguir.

[Nome Função do Azure AD Membro de”
Usuário [Administrador de Disp aN GrupoA
Usuário? Administrador Local de Dispositivos Ingressados no Azure AD [Grupo B

Usuários Leitor Global ~ GrupoA, Grupo B
[Getanos | Administrador Global [Grupo 1

Todos os usuários possuem uma licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3.
O roaming corporativo está habilitado para o Grupo 1 e o Grupo A
O Grupo 1 e o Grupo 2 tém o tipo de associação "atribuído".

Dispositivos
A ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir.

Nome |] Tipo. Membro de Escopo (Tags) |
[Disposiivot [corporativo é |Grupo1___—{ Pad.
Dispositvo2_|Corporativo Grupo, Grupo2  ftqstez
Dispositvos [Pessoal Grupo 1. Etiqueta!

[Dispositivos  |Pessoal _ Grupo 2 Eus?

DispositvoS [Corporativo Grupo 3 Padrão

Os dispositivos Windows 10 estão ingressados no Azure AD e registrados no Microsoft Intune.
Os dispositivos Windows 10 estão configurados conforme mostrado na tabela a seguir.

Nome Criptografia de Unidade BitLocker inicialização Segura ConexaoVPN | |
(BitLocker)
[Ospositvol [Sim ot No VPNi
Dispositivo 2 Sim Sim VPN1, VPN3
Dispositivo 3 No No VPN3
Dispositivo 4 No Sim Nenhum,
Dispositivo 5 Sim No Nenhum

Todos os dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Folder1.
Configuração do Microsoft Intune
O Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir.

Nome Configuração Atribuição |
| Exigir somente BitLocker | Grupo 1
Política 2 Exigir somente nicialização Segura Grupo 1
Política 3 | Exigir BitLocker e Inicialização Segura Grupo 2

---

## Página/Imagem 13 (imagens/img_13.png)

E Intero

As configurações da política de conformidade são mostradas na seguinte figura.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma “Política de Conformidade do Dispositivo Integrada”
Política de Conformidade, que é refletida no monitoramento do dispositivo.

Marcar dispositivos sem politica de conformidade atribuida como © Não em conformidade )

(CT Rivado

Detecção aprimorada de jailbreak

Periodo de validade do status de conformidade (dias) © 30 v

As configurações de Registro Automático têm as seguintes configurações:

Escopo de usuário MDM: Grupo A

Escopo de usuário MAM: Grupo B

Você tem um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso controlado a pastas:
Nome: Protection1

Proteção de pastas: Habilitar

Lista de aplicativos que têm acesso a pastas protegidas: C:\*\AppA.exe

Lista de pastas adicionais que precisam ser protegidas: D:\Folder1

Atribuições:

Grupos incluídos: Grupo 2, Grupo B

Configuração do Windows Autopilot

A ADatum possui um perfil de implantação do Windows Autopilot configurado conforme mostrado na imagem a seguir.

Criar perfil

PC com Windows

A tugiestiscas SM Experiência inicial (OOBE) “ Tarefas 4) Revisar + criar

Resumo

Noçõesbásicas

Noms: Perfil 1

Descrição =
Converter todos os dispositivos de destino para o Autopilot Sim

Tipo de dispositivo PC com Windows

---

## Página/Imagem 14 (imagens/img_14.png)

E ntero

Experiência inicial (OOBE)

Modo de implantação Orientado pelo usuário
Ingressar no Azure AD como Ingressado no Azure AD
Ignorar verificação de conectividade com o AD (prévia) Não

Idioma (Região) Padrão do sistema operacional
Configurar teclado automaticamente Sim

Termos de Licença de Software da Microsoft Ocultar

Configurações de privacidade Ocultar

Ocultar opções de alteração de conta Ocultar

Tipo de conta de usuário Padrão

Permitir OOBE White Glove Não

Aplicar modelo de nome de dispositivo Não

Atribuições

Grupos incluídos Grupo 1

Grupos excluídos Grupo 2

Atualmente, não há dispositivos implantados usando o Windows Autopilot.
O conector do Intune para o Active Directory está instalado no Servidor 1.

Requisitos

Alterações Planejadas

A ADatum planeja implementar as seguintes alterações:

Adquirir um novo dispositivo Windows 10 chamado Device6 e registrá-lo no Intune.

Novos computadores serão implantados usando o Windows Autopilot e serão ingressados no Azure AD híbrido.
Foi implementado um perfil de configuração de limite de rede com as seguintes configurações:

Nome: Limite1

Limite de rede: 192.168.1.0/24

Etiquetas de escopo: Etiqueta!

---

## Página/Imagem 15 (imagens/img_15.png)

| E Intero

Atribuições:
Grupos incluídos: Grupo, Grupo2

Implante dois perfis de configuração de VPN chamados Connectiont e Connection? com as seguintes configurações:
Nome: Connection1

Nome da conexão: VPN1
Tipo de conexão: L2TP

Atribuições:

Grupos incluídos: Grupo1, Grupo2, GrupoA
Grupos excluídos: —

Nome: Connection?

Nome da conexão: VPN2

Tipo de conexão: IKEv2

Atribuições:
Grupos incluídos: GrupoA
Grupos excluídos: GrupoB

Requisitos técnicos

A ADatum deve atender aos seguintes requisitos técnicos:

Os usuários do GrupoA devem poder implantar novos computadores.
O esforço administrativo deve ser minimizado.

Para cada uma das seguintes afirmações, selecione Sim se a afirmação for verdadeira. Caso contrário, selecione Não.
NOTA: Cada seleção correta vale um ponto.

Área de Respostas

Declarações Sim No
O dispositivo 1 está marcado como compatível. (O (6)
O dispositivo 4 está marcado como compatível © (0)

O dispositivo 5 es tá marcado como compativel oO (0)

---

## Página/Imagem 16 (imagens/img_16.png)

E InterO

Resposta correta:

Area de Respostas

Declarações Sim Não
O dispositivo 1 está marcado como compatível. © (O
O dispositivo 4 está marcado como compatível. ©) OQ

O dispositivo 5 está marcado como compativel QO (0)

---

## Página/Imagem 17 (imagens/img_17.png)

É InterO

Questão nº 4 (Tépic Tópico 1

Visão geral do estudo de caso
A ADatum Corporation é uma empresa de consultoria com sede em Montreal e filiais em Seattle e Nova York.
A ADatum possui uma assinatura do Microsoft 365 E5. Ambiente

Ambiente
de rede
A rede contém um domínio Active Directory local chamado adatum.com. O domínio contém os servidores mostrados na tabela a seguir.
Tome Sistema eperacional fangs
DC1 Windows Server 2019 Controlador de domínio
Servidor! Windows Server 2016 Servidor membro
Servidor 2 Windows Server 2019 [Servidor membro

Usuários e grupos
O tenant adatum.com contém os usuários mostrados na tabela a seguir.

A ADatum possui um tenant hibrido do Azure AD chamado adatum.com.

[Nome
Usuirio 1
Usuário 2

Função do Azure AD

Membro de

[Administrador de Dispositivos na Nuvem
‘Admiristrador Local de bispositivasingressadi:

Grupok

ano Anure 10 [Grupo 8

Ksuanos
E

Leitor Global —
Administrador Global

'GrupoA, Grupo B

[Grupo 1

Todos os usuários possuem uma licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3
O roaming corporativo está habilitado para o Grupo 1 e o Grupo A.
O Grupo 1 e o Grupo 2 têm o tipo de associação "atribuído".

Dispositivos
A ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir.
“Nome |] Tipo Membro de Escopo (Tags) |
[Dispositivo [Corporatwo __——‘(Grupoi___—_—_—d Pedro
Dispositvo2 [Corporativo Grupo, Grupo 2 __|Ftiqeta2
Dispositivo 3 Pessoal Grupo Etque tat
[Dispositivos |Pessoal | Grupo 2 Etquets 2
DispositwoS [Corporativo Grupo 3 Padrão

Os dispositivos Windows 10 estão ingressados no Azure AD e registrados no Microsoft Intune.
Os dispositivos Windows 10 estão configurados conforme mostrado na tabela a seguir.

Nome Criptografia de Unidade BitLocker | Inicialização Segura Conexão VPN
(BitLocker)
[Dispositivot [sim fete No VPN1
Dispositivo 2 Sim Sim VPN1, VPN3
Dispositivo 3 No No VPN3
Dispositivo 4 No Sim Nenhum,
Dispositivos [sim No Nenhum

Todos os dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Folder1.

Configuração do Microsoft Intune
O Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir.
Nome Configuração Atribuição |
Political | Exigir somente BitLocker _ Grupo 1.
Política 2 Exigir somente inicialização Segura Grupo 1
Política 3 | Exgir BitLocker e inicialização Grupo 2

---

## Página/Imagem 18 (imagens/img_18.png)

E Intero

As configurações da política de conformidade são mostradas na seguinte figura.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma “Política de Conformidade do Dispositivo Integrada”
Política de Conformidade, que é refletida no monitoramento do dispositivo.

Marcar dispositivos sem politica de conformidade atribuida como © Não em conformidade )

(CT Rivado

Detecção aprimorada de jailbreak

Periodo de validade do status de conformidade (dias) © 30 v

As configurações de Registro Automático têm as seguintes configurações:

Escopo de usuário MDM: Grupo A

Escopo de usuário MAM: Grupo B

Você tem um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso controlado a pastas:
Nome: Protection1

Proteção de pastas: Habilitar

Lista de aplicativos que têm acesso a pastas protegidas: C:\*\AppA.exe

Lista de pastas adicionais que precisam ser protegidas: D:\Folder1

Atribuições:

Grupos incluídos: Grupo 2, Grupo B

Configuração do Windows Autopilot

A ADatum possui um perfil de implantação do Windows Autopilot configurado conforme mostrado na imagem a seguir.

Criar perfil

PC com Windows

A tugiestiscas SM Experiência inicial (OOBE) “ Tarefas 4) Revisar + criar

Resumo

Noçõesbásicas

Noms: Perfil 1

Descrição =
Converter todos os dispositivos de destino para o Autopilot Sim

Tipo de dispositivo PC com Windows

---

## Página/Imagem 19 (imagens/img_19.png)

E ntero

Experiência inicial (OOBE)

Modo de implantação Orientado pelo usuário
Ingressar no Azure AD como Ingressado no Azure AD
Ignorar verificação de conectividade com o AD (prévia) Não
Idioma (Região) Padrão do sistema operacional
Configurar teclado automaticamente Sim
Termos de Licença de Software da Microsoft Ocultar
Configurações de privacidade Ocultar
Ocultar opções de alteração de conta Ocultar
Tipo de conta de usuário Padrão
Permitir OOBE White Glove Não
Aplicar modelo de nome de dispositivo Não
Atribuições
Grupos incluídos Grupo 1
Grupos excluídos Grupo 2

Atualmente, não há dispositivos implantados usando o Windows Autopilot.
O conector do Intune para o Active Directory está instalado no Servidor 1.

Requisitos

Alterações Planejadas

A ADatum planeja implementar as seguintes alterações:

Adquirir um novo dispositivo Windows 10 chamado Device6 e registrá-lo no Intune.

Novos computadores serão implantados usando o Windows Autopilot e serão ingressados no Azure AD híbrido.
Foi implementado um perfil de configuração de limite de rede com as seguintes configurações:

Nome: Limite1

Limite de rede: 192.168.1.0/24

Etiquetas de escopo: Etiqueta1

---

## Página/Imagem 20 (imagens/img_20.png)

E ntero

Atribuições:

Grupos incluídos: Grupo1, Grupo?

Implante dois perfis de configuração de VPN chamados Connection e Connection2 com as seguintes configurações:
Nome: Connection1

Nome da conexão: VPN1

Tipo de conexão: L2TP

Atribuições:

Grupos incluídos: Grupo1, Grupo2, GrupoA
Grupos excluídos: —

Nome: Connection?

Nome da conexão: VPN2

Tipo de conexão: IKEv2

Atribuições:
Grupos incluídos: GrupoA
Grupos excluídos: GrupoB

Requisitos técnicos

A ADatum deve atender aos seguintes requisitos técnicos:

Os usuários do GrupoA devem poder implantar novos computadores.
O esforço administrativo deve ser minimizado.

Você implementa o Limite1 com base nas alterações planejadas.
Quais dispositivos têm um limite de rede 192.168.1.0/24 aplicado?

A. Somente o dispositivo 2
B. Somente o dispositivo 3
C. Somente os dispositivos 1,2 e 5

D. Somente os dispositivos 1,2,3e 4.

---

## Página/Imagem 21 (imagens/img_21.png)

E Intero

Quais dispositivos têm um limite de rede 192.168.1.0/24 aplicado?

A. Somente o dispositivo 2
B. Somente o dispositivo 3

C. Somente os dispositivos 1, 2e 5

| D.Somemeos dispositivos 1,2,3e 4. (ITED

---

## Página/Imagem 22 (imagens/img_22.png)

ico: Exame A)

Visão geral do estudo de caso

A Contoso, Ltd. é uma empresa de consultoria com sede em Montreal e duas filiais em Seattle e Nova York.

A Contoso possui os usuários e computadores mostrados na tabela a seguir.

Location | Users | Laptops Desktop Mobile devices
computers

Montreal [2500 2,800 300 3.100

Seattle 1,000 1,100 200 1500

New York 300 320 30 400

A empresa tem departamentos de TI, Recursos Humanos (RH), Jurídico (J), Marketing (MK) e Finanças (F).

A Contoso adquiriu recentemente uma assinatura do Microsoft 365.

A empresa está abrindo uma nova filial em Phoenix. A maioria dos usuários do escritório de Phoenix trabalhará em casa.
Ambiente existente:

A rede contém um domínio do Active Directory chamado contoso.com, sincronizado com o Azure AD.

Todos os servidores membros executam o Windows Server 2016. Todos os laptops e desktops executam o Windows 10 Enterprise.

Os computadores são gerenciados pelo Microsoft Configuration Manager. Os dispositivos móveis são gerenciados pelo Microsoft Intune.

A convenção de nomenclatura para os computadores é a sigla do departamento, seguida por um hífen e quatro números, por exemplo, FIN-6785. Todos os computadores
estão ingressados no domínio do Active Directory local

Cada departamento possui uma unidade organizacional (UO) que contém uma UO filha chamada Computadores. Cada conta de computador está na UO Computadores
de seu respectivo departamento.

Configuração do Intune

O domínio possui os usuários mostrados na tabela a seguir.

Name Role Member of
Usert intune administrator GroupA
User? None GroupB

O Usuário? é um gerenciador de registro de dispositivos (DEM) no Intune.

Os dispositivos registrados no Intune são mostrados na tabela a seguir.

Name Platform Encryption Member of
Device! [Android Disabled Groupt
Device2 [10S ‘Not applicable | Group2, Group3
Device3 Android Disabled Group2, Group3
Device4 iOS Not applicable Group2

---

## Página/Imagem 23 (imagens/img_23.png)

E ntero

As políticas de conformidade de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

Name] Platform Require encryption | Assigned
Policy1 Android Not configured Yes
Policy2 iOS Not applicable Yes
Policy3 Android Require Yes
As políticas de conformidade de dispositivos têm as atribuições mostradas na tabela a seguir.
Name Include Exclude
Policy1 Group3 None
Policy2 Group2 Group3
Policy3 Group1 None
As restrições de limite de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.
Priority Name Device limit | Assigned to
1 Restriction1 15 GroupB
2 Restriction2 10 GroupA
Default Allusers 5 Allusers
Requisitos

Mudanças planejadas

A Contoso planeja implementar as seguintes mudanças:
+ Fornecer novos computadores aos usuários do escritório de Phoenix. Os novos computadores têm o Windows 10 Pro pré-instalado e já foram adquiridos.
+ Implementar o gerenciamento conjunto para os computadores.

Requisitos técnicos
A Contoso deve atender aos seguintes requisitos técnicos

+ Garantir que os usuários em um grupo chamado Grupod só possam acessar o Microsoft Exchange Online a partir de dispositivos registrados no Intune.
+ Implantar o Windows 10 Enterprise nos computadores dos usuários do escritório de Phoenix usando o Windows Autopilot.

Criar um pacote de provisionamento para novos computadores no departamento de RH.

+ Bloquear o envio de dados de telemetria de diagnóstico e uso por dispositivos i0S.

+ Utilizar o princípio do menor privilégio sempre que possível.

Habilitar o uso do aplicativo 1 para os usuários do departamento de Marketing

+ Implementar um projeto piloto de cogestão para o departamento de TI.

Você precisa atender aos requisitos técnicos para dispositivos iOS.

Qual objeto você deve criar no Intune?

A. um perfil de implantação
B. uma política de proteção de aplicativos
C. um perfil de configuração de dispositivo

D. uma política de conformidade

---

## Página/Imagem 24 (imagens/img_24.png)

E Intero

Você precisa atender aos requisitos técnicos para dispositivos iOS.

Qual objeto você deve criar no intune?

A. um perfil de implantação
B. uma política de proteção de aplicativos

C. um perfil de configuração de dispositive EE)

D. uma politica de conformidade

---

## Página/Imagem 25 (imagens/img_25.png)

E ntero

Questão nº 63 (Tópico: Exame A) Tópico 1

Estudo de Caso HOTSPOT
Visão Geral
A Contoso, Ltd. é uma empresa de consultoria com sede em Montreal e duas filiais em Seattle e Nova York.

A Contoso possui os usuários e computadores mostrados na tabela a seguir

Location | Users | Laptops Desktop Mobile devices
computers.

Montreal [2500 2,800 300 3,100

Seattle 1,000 1,100 200 1500

New York 300 320 30 400

A empresa tem departamentos de TI, Recursos Humanos (RH), Jurídico (J), Marketing (MK) e Finanças (F)
A Contoso adquiriu recentemente uma assinatura do Microsoft 365.

A empresa está abrindo uma nova filial em Phoenix. A maioria dos usuários do escritório de Phoenix trabalhará em casa

Ambiente Existente

A rede contém um dominio do Active Directory chamado contoso.com, sincronizado com o Azure AD.

Todos os servidores membros executam o Windows Server 2016. Todos os laptops e desktops executam o Windows 10 Enterprise.

Os computadores são gerenciados pelo Microsoft Configuration Manager. Os dispositivos móveis são gerenciados pelo Microsoft Intune

A convenção de nomenclatura para os computadores é a sigla do departamento, seguida por um hifen e quatro números, por exemplo, FIN-6785. Todos os computadores
estão ingressados no dominio do Active Directory local

Cada departamento possui uma unidade organizacional (UO) que contém uma UO filha chamada Computadores. Cada conta de computador está na UO Computadores
de seu respectivo departamento.

Configuração do Intune

O domínio possui os usuários mostrados na tabela a seguir.

O domínio possui os usuários mostrados na tabela a seguir.

Nome Função Membro de
Usuário 1 Administrador do Intune GrupoA
Usuario 2 Nenhum Grupo B

O Usuario2 é um gerenciador de registro de dispositivos (DEM) no Intune.

---

## Página/Imagem 26 (imagens/img_26.png)

| E Intero

Os dispositivos registrados no Intune são mostrados na tabela a seguir.

Nome Plataforma Criptografia Membro de
Dispositivo 1 Android Desativado Grupo 1
Dispositivo 2 ios Não aplicável Grupo 2, Grupo 3
Dispositivo 3 Android Desativado Grupo 2, Grupo 3
Dispositivo 4 iOS Não aplicável Grupo 2.

As políticas de conformidade de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

[Nome Plataforma | Requer criptografia | Atribuido |
Politica 1 Android Não configurado Sim
Política 2 iOS Não apli Sim
Política 3 Android Obrigatório Sim

As políticas de conformidade de dispositivos têm as atribuições mostradas na tabela a seguir.

Nome Incluir Excluir
Política 1 Grupo 3 Nenhum
Poltisa2 Grupo 2 Grupos)
Politica 3 Grupo 1 Nenhum

As restrições de limite de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

Prioridade Nome Umite de dispositivos Atribuido a
1 Restrição 1 15 Grupo B
2 Restrição 2 10 GrupoA
Padrão Todosos usuários 5 Todos os usuários

---

## Página/Imagem 27 (imagens/img_27.png)

E ntero

Requisitos

Mudanças planejadas

A Contoso planeja implementar as seguintes mudanças:

* Fornecer novos computadores aos usuários do escritório de Phoenix. Os novos computadores têm o Windows 10 Pro pré-instalado e já foram adquiridos.
+ Implementar o gerenciamento conjunto para os computadores.

Requisitos técnicos

A Contoso deve atender aos seguintes requisitos técnicos:

+ Garantir que os usuários em um grupo chamado Grupo4 só possam acessar o Microsoft Exchange Online a partir de dispositivos registrados no Intune.
+ Implantar o Windows 10 Enterprise nos computadores dos usuários do escritório de Phoenix usando o Windows Autopilot.

+ Criar um pacote de provisionamento para novos computadores no departamento de RH.

+ Bloquear o envio de dados de telemetria de diagnóstico e uso por dispositivos iOS.

+ Utilizar o princípio do menor privilégio sempre que possível.

+ Habilitar o uso do aplicativo App1 pelos usuários do departamento de Marketing.

+ Gerenciamento conjunto piloto para o departamento de TI.

Você está avaliando quais dispositivos são compatíveis.

Para cada uma das afirmações a seguir, selecione "Sim" se a afirmação for verdadeira. Caso contrário, selecione "Nao".

OBSERVAÇÃO: Cada seleção correta vale um ponto.

Área de Respostas

Declarações Sim Não
O dispositivo testi emconfomidade. ©) o
O dispositivo 3 está emcontormdade. (O (0)

O dispositivo 4 esta emcontormdade O (0)

---

## Página/Imagem 28 (imagens/img_28.png)

E Intero

Resposta correta:

Área de Respostas

Declarações Sim Não

O dispositivo testa emconformdade. ©) (0)
O dispositivo 3 está emconformidade (9) fe)

O dispositivo 4 estã emconformdade O (0)

---

## Página/Imagem 29 (imagens/img_29.png)

E ntero

estão nº 64 (Tópico: Exame

Estudo de Caso HOTSPOT

Visão Geral

A Contoso, Ltd. é uma empresa de consultoria com sede em Montreal e duas filiais em Seattie e Nova York.

A Contoso possui os usuários e computadores mostrados na tabela a seguir.

Location | Users | Laptops Desktop Mobile devices
computers

Montreal 2,500 2,800 300 3,100

Seattle 1,000 1,100 200 1,500

New York [300 320 30 400

A empresa tem departamentos de TI, Recursos Humanos (RH), Jurídico (J), Marketing (MK) e Finanças (F).

A Comoso adquiriu recentemente uma assinatura do Microsoft 365.

A empresa está abrindo uma nova filial em Phoenix. A maioria dos usuarios do escritório de Phoenix trabalhará em casa.

Ambiente Existente

Arede contém um dominio do Active Directory chamado contoso.com, sincronizado com o Azure AD.

Todos os servidores membros executam o Windows Server 2016. Todos os laptops e desktops executam o Windows 10 Enterprise

Os computadores são gerenciados pelo Microsoft Configuration Manager. Os dispositivos móveis são gerenciados pelo Microsoft Intune.

A convenção de nomenclatura para os computadores é a sigla do departamento, seguida por um hifen e quatro números, por exemplo, FIN-6785. Todos os computadores
estão ingressados no dominio do Active Directory local.

Cada departamento possui uma unidade organizacional (UO) que contém uma UO filha chamada Computadores. Cada conta de computador está na UO Computadores
de seu respectivo departamento.

Configuração do Intune

O domínio possui os usuários mostrados na tabela a segui

O domínio possui os usuários mostrados na tabela a seguir.

Nome Função Membro de
Usuário 1 Administrador do Intune GrupoA
Usuario 2 Nenhum Grupo B

O Usuário2 é um gerenciador de registro de dispositivos (DEM) no Intune.

---

## Página/Imagem 30 (imagens/img_30.png)

E Intero

Os dispositivos registrados no Intune são mostrados na tabela a seguir.

Nome Plataforma Criptografia Membro de
Dispositivo 1 Android Desativado Grupo 1
Dispositivo 2 ios Não aplicável Grupo 2, Grupo 3
Dispositivo 3 Android Desativado Grupo 2, Grupo 3
Dispositivo 4 iOS Não aplicável Grupo 2.

As políticas de conformidade de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

[Nome Plataforma | Requer criptografia | Atribuido |
Politica 1 Android Não configurado Sim
Política 2 iOS Nao aplicavel Sim
Política 3 Android Obrigatório Sim

As políticas de conformidade de dispositivos têm as atribuições mostradas na tabela a seguir.

Nome Incluir Excluir
Política 1 Grupo 3 Nenhum
Poltisa2 Grupo 2 Grupos)
Politica 3 Grupo 1 Nenhum

As restrições de limite de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

Prioridade Nome Umite de dispositivos Atribuido a
1 Restrição 1 15 Grupo B
2 Restrição 2 10 GrupoA
Padrão Todososusuáros 5 Todos os usuários
Requisitos

Mudanças planejadas

A Contoso planeja implementar as seguintes mudanças:
+ Fornecer novos computadores aos usuários do escritório de Phoenix. Os novos computadores têm o Windows 10 Pro pré-instalado e já foram adquiridos.
+ Implementar o gerenciamento conjunto para os computadores.

---

## Página/Imagem 31 (imagens/img_31.png)

E ntero

Requisitos técnicos
A Contoso deve atender aos seguintes requisitos técnicos:

+ Garantir que os usuários em um grupo chamado Grupo4 só possam acessar o Microsoft Exchange Online a partir de dispositivos registrados no Intune.
+ Implantar o Windows 10 Enterprise nos computadores dos usuários do escritório de Phoenix usando o Windows Autopilot.

+ Criar um pacote de provisionamento para novos computadores no departamento de RH.

+ Bloquear o envio de dados de telemetria de diagnóstico e uso por dispositivos i0S.

+ Utilizar o princípio do menor privilégio sempre que possível.

+ Habilitar o uso do aplicativo 1 para os usuários do departamento de Marketing.

+ Implementar um projeto piloto de cogestão para o departamento de TI.

Você precisa se preparar para a implantação dos computadores do escritório Phoenix.

O que você deve fazer primeiro?

A. Generalize os computadores e configure as definições do dispositivo no centro de administração do Microsoft Entra

B. Extraia o número de série de cada computador para um arquivo XML e carregue o arquivo a partir do centro de administração do Microsoft Intune.

C. Extraia as informações de ID de hardware de cada computador para um arquivo CSV e carregue o arquivo a partir do centro de administração do Microsoft Intune.
D. Generalize os computadores e configure as definições de Mobilidade (MDM e MAM) no centro de administração do Microsoft Entra

E. Extraia as informações do número de série de cada computador para um arquivo CSV e carregue o arquivo a partir do centro de administração do Microsoft
Intune.

---

## Página/Imagem 32 (imagens/img_32.png)

E Intero

Você precisa se preparar para a implantação dos computadores do escritório Phoenix.

O que você deve fazer primeiro?

A. Generalize os computadores e configure as definições do dispositivo no centro de administração do Microsoft Entra

B. Extraia o número de série de cada computador para um arquivo XML e carregue o arquivo a partir do centro de administração do Microsoft Intune.

C. Extraia as informações de ID de hardware de cada computador para um arquivo CSV e carregue o arquivo a partir do centro de administração do Microsoft Intune.

D. Generalize os computadores e configure as definições de Mobilidade (MDM e MAM) no centro de administração do Microsoft Entra.

E. Extraia as informações do número de série de cada computador para um arquivo CSV e carregue o arquivo a partir do centro de administração do Microsoft
Intune.

---

## Página/Imagem 33 (imagens/img_33.png)

E ntero

Questão nº 65 (Tópico: Exame A)

Estudo de Caso HOTSPOT

Visão Geral

A Contoso, Ltd. é uma empresa de consultoria com sede em Montreal e duas filiais em Seattle e Nova York.

A Contoso possui os usuários e computadores mostrados na tabela a seguir.

Location | Users | Laptops Desktop Mobile devices
computers
Montreal 2,500 2,800 300 3,100
Seattle 1,000 1,100 200 1,500
New York [300 320 30 400

A empresa tem departamentos de TI, Recursos Humanos (RH), Jurídico (J), Marketing (MK) e Finanças (F)

A Comtoso adquiriu recentemente uma assinatura do Microsoft 365.

A empresa está abrindo uma nova filial em Phoenix. A maioria dos usuários do escritório de Phoenix trabalhará em casa.

Ambiente Existente

Arede contém um dominio do Active Directory chamado contoso.com, sincronizado com o Azure AD.

Todos os servidores membros executam o Windows Server 2016. Todos os laptops e desktops executam o Windows 10 Enterprise

Os computadores são gerenciados pelo Microsoft Configuration Manager. Os dispositivos móveis são gerenciados pelo Microsoft Intune.

A convenção de nomenclatura para os computadores é a sigla do departamento, seguida por um hifen e quatro números, por exemplo, FIN-6785. Todos os computadores
estão ingressados no dominio do Active Directory local.

Cada departamento possui uma unidade organizacional (UO) que contém uma UO filha chamada Computadores. Cada conta de computador está na UO Computadores
de seu respectivo departamento.

Configuração do Intune

O domínio possui os usuários mostrados na tabela a segui

O domínio possui os usuários mostrados na tabela a seguir.

Nome Função Membro de
Usuário 1 Administrador do Intune GrupoA
Usuario 2 Nenhum Grupo B

O Usuário2 é um gerenciador de registro de dispositivos (DEM) no Intune.

---

## Página/Imagem 34 (imagens/img_34.png)

E Intero

Os dispositivos registrados no Intune são mostrados na tabela a seguir.

Nome Plataforma Criptografia Membro de
Dispositivo 1 Android Desativado Grupo 1
Dispositivo 2 ios Não aplicável Grupo 2, Grupo 3
Dispositivo 3 Android Desativado Grupo 2, Grupo 3
Dispositivo 4 iOS Não aplicável Grupo 2.

As políticas de conformidade de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

[Nome Plataforma | Requer criptografia | Atribuido |
Politica 1 Android Não configurado Sim
Política 2 iOS Nao aplicavel Sim
Política 3 Android Obrigatório Sim

As políticas de conformidade de dispositivos têm as atribuições mostradas na tabela a seguir.

Nome Incluir Excluir
Política 1 Grupo 3 Nenhum
Poltisa2 Grupo 2 Grupos)
Politica 3 Grupo 1 Nenhum

As restrições de limite de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

Prioridade Nome Umite de dispositivos Atribuido a
1 Restrição 1 15 Grupo B
2 Restrição 2 10 GrupoA
Padrão Todososusuáros 5 Todos os usuários
Requisitos

Mudanças planejadas

A Contoso planeja implementar as seguintes mudanças:
+ Fornecer novos computadores aos usuários do escritório de Phoenix. Os novos computadores têm o Windows 10 Pro pré-instalado e já foram adquiridos.
+ Implementar o gerenciamento conjunto para os computadores.

---

## Página/Imagem 35 (imagens/img_35.png)

InterO

Requisitos técnicos
A Contoso deve atender aos seguintes requisitos técnicos:

+ Garantir que os usuários em um grupo chamado Grupo4 só possam acessar o Microsoft Exchange Online a partir de dispositivos registrados no Intune.
+ Implantar o Windows 10 Enterprise nos computadores dos usuários do escritório de Phoenix usando o Windows Autopilot.

+ Criar um pacote de provisionamento para novos computadores no departamento de RH.

+ Bloquear o envio de dados de telemetria de diagnóstico e uso por dispositivos i0S.

+ Utilizar o princípio do menor privilégio sempre que possível.

+ Habilitar o uso do aplicativo 1 para os usuários do departamento de Marketing.

+ Implementar um projeto piloto de cogestão para o departamento de TI.

Qual é o número máximo de dispositivos que o Usuário 1 e o Usuário 2 podem inscrever no Intune? Para responder, selecione as opções apropriadas na área de resposta.
OBSERVAÇÃO: Cada seleção correta vale um ponto.

Área de Respostas

O Usuário 1 pode

strane nisine =

Sdisposttvos
10 dispositivos
15 dispositivos
1000 dispositivos
Número limitado de dispositivos

O Usuário 2 pode cadastrar no maximo: Vv

5 dispositwos

10 dispositivos

18 dispositivos

1000 dispositivos

Número ilimitado de dispositivos

---

## Página/Imagem 36 (imagens/img_36.png)

InterO

Resposta correta:

Area de Respostas

O Usuario 1 pode cadastrar no maxim o:

O Usuario 2 pode cadastrar no maximo:

5 dispositivos

NO dispositivos

15 dispositivos
[1.000 dispositivos

Número ilimitado de dispositivos

lv

5 dispositivos
10 dispositivos
15 dispositivos

1.000 dispositivos

Número ilimitado de dispositivos

---

## Página/Imagem 37 (imagens/img_37.png)

E ntero

Questão nº 66 (Tópico:

Estudo de Caso HOTSPOT

Visão Geral

A Contoso, Ltd. é uma empresa de consultoria com sede em Montreal e duas filiais em Seattie e Nova York.

A Contoso possui os usuários e computadores mostrados na tabela a seguir.

Location | Users | Laptops Desktop Mobile devices
computers

Montreal 2,500 2,800 300 3,100

Seattle 1,000 1,100 200 1,500

New York [300 320 30 400

A empresa tem departamentos de TI, Recursos Humanos (RH), Jurídico (J), Marketing (MK) e Finanças (F).

A Comtoso adquiriu recentemente uma assinatura do Microsoft 365.

A empresa está abrindo uma nova filial em Phoenix. A maioria dos usuarios do escritório de Phoenix trabalhará em casa.

Ambiente Existente

Arede contém um domínio do Active Directory chamado contoso.com, sincronizado com o Azure AD.

Todos os servidores membros executam o Windows Server 2016. Todos os laptops e desktops executam o Windows 10 Enterprise

Os computadores são gerenciados pelo Microsoft Configuration Manager. Os dispositivos móveis são gerenciados pelo Microsoft Intune.

A convenção de nomenclatura para os computadores é a sigla do departamento, seguida por um hifen e quatro números, por exemplo, FIN-6785. Todos os computadores
estão ingressados no dominio do Active Directory local.

Cada departamento possui uma unidade organizacional (UO) que contém uma UO filha chamada Computadores. Cada conta de computador está na UO Computadores
de seu respectivo departamento.

Configuração do Intune

O domínio possui os usuários mostrados na tabela a segui

O domínio possui os usuários mostrados na tabela a seguir.

Nome Função Membro de
Usuário 1 Administrador do Intune GrupoA
Usuario 2 Nenhum Grupo B

O Usuário2 é um gerenciador de registro de dispositivos (DEM) no Intune.

---

## Página/Imagem 38 (imagens/img_38.png)

E Intero

Os dispositivos registrados no Intune são mostrados na tabela a seguir.

Nome Plataforma Criptografia Membro de
Dispositivo 1 Android Desativado Grupo 1
Dispositivo 2 ios Não aplicável Grupo 2, Grupo 3
Dispositivo 3 Android Desativado Grupo 2, Grupo 3
Dispositivo 4 iOS Não aplicável Grupo 2.

As políticas de conformidade de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

[Nome Plataforma | Requer criptografia | Atribuido |
Politica 1 Android Não configurado Sim
Política 2 iOS Nao aplicavel Sim
Política 3 Android Obrigatório Sim

As políticas de conformidade de dispositivos têm as atribuições mostradas na tabela a seguir.

Nome Incluir Excluir
Política 1 Grupo 3 Nenhum
Poltisa2 Grupo 2 Grupos)
Politica 3 Grupo 1 Nenhum

As restrições de limite de dispositivos no Intune estão configuradas conforme mostrado na tabela a seguir.

Prioridade Nome Umite de dispositivos Atribuido a
1 Restrição 1 15 Grupo B
2 Restrição 2 10 GrupoA
Padrão Todososusuáros 5 Todos os usuários
Requisitos

Mudanças planejadas

A Contoso planeja implementar as seguintes mudanças:
+ Fornecer novos computadores aos usuários do escritório de Phoenix. Os novos computadores têm o Windows 10 Pro pré-instalado e já foram adquiridos.
+ Implementar o gerenciamento conjunto para os computadores.

---

## Página/Imagem 39 (imagens/img_39.png)

| E Intero

Requisitos técnicos
A Contoso deve atender aos seguintes requisitos técnicos:

+ Garantir que os usuários em um grupo chamado Grupo4 só possam acessar o Microsoft Exchange Online a partir de dispositivos registrados no Intune.
+ Implantar o Windows 10 Enterprise nos computadores dos usuários do escritório de Phoenix usando o Windows Autopilot.

+ Criar um pacote de provisionamento para novos computadores no departamento de RH.

+ Bloquear o envio de dados de telemetria de diagnóstico e uso por dispositivos iOS.

+ Utilizar o princípio do menor privilégio sempre que possível.

+ Habilitar o uso do aplicativo App? pelos usuários do departamento de Marketing.

+ Gerenciamento conjunto piloto para o departamento de TI.

A quais dispositivos se aplicam a Política 1 e a Política 2? Para responder, selecione as opções apropriadas na área de resposta.
OBSERVAÇÃO: Cada seleção correta vale um ponto.

Área de Respostas

Política 1: | Vv

somente o Dispositivo 1

[Somente o Dispositivo 2

omente o Dispositivo 3

omente o Dispositivo 4

Somente os Dispositivos 2 e 3
Somente os Dispositivos 1 e 3
Dispositivo 1, Dispositivo 2 e Dispositivo 3

Política 2: | vw

omente o Dispositivo 1

[Somente o Dispositivo 2

somente o Dispositivo 3

omente o Dispositivo 4
Somente os Dispositivos 2 e 3
Somente os Dispositivos 1 e 3
[Dispositivo 1, Dispositivo 2 e Dispositivo 3

---

## Página/Imagem 40 (imagens/img_40.png)

E Intero

Área de Respostas

Politica 1 | Vv
Somente o Dispositivo 1
Somente o Dispositivo 2
Somente os Dispositivos 2 e 3
Somente os Dispositivos 1e 3
Dispositivo 1, Dispositivo 2 e Dispositivo 3
Política 2: iv

8
Somente o Dispositivo 1

Somente o Dispositivo 2

bom

Somente os Dispositivos 2 e 3
Somente os Dispositivos 1e 3
Dispositivos 1, 2 e 3

---

## Página/Imagem 41 (imagens/img_41.png)

Questão nº 149 (Tó;

Estudo de Caso HOTSPOT
Visão Geral

A ADatum Corporation é uma empresa de consultoria com sede em Montreal e fliais em Seattle e Nova York.
A ADatum possui uma assinatura do Microsoft 365 E5. Ambiente Ambiente de Rede

A rede contém um domínio Active Directory local chamado adatum.com. O domínio contém os servidores mostrados na tabela a seguir. A ADatum possui um tenant
híbrido do Azure AD chamado adatum.com. Usuários e Grupos O tenant adatum.com contém os usuários mostrados na tabela a seguir. Todos os usuários possuem uma
licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3. O roaming corporativo está habilitado para o Grupo 1 e o Grupo A. O Grupo 120
Grupo 2 têm o tipo de associação "Atribuldo’, Dispositivos A ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir. Os dispositivos Windows 10
estão ingressados no Azure AD e registrados no Microsoft Intune. Os dispositivos Windows 10 estão configurados conforme mostrado na tabela a seguir. Todos os
dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Folder1, Configuração do Microsoft Intune O
Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir. As configurações de Registro Automático tém as seguintes configurações: + Escopo
de usuário MDM: Grupo A + Escopo de usuário MAM: Grupo B Você possui um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso
controlado a pastas: « Nome: Protection! + Proteção de pasta: Habilitar + Lista de aplicativos que tem acesso a pastas protegidas: C:\*\AppA.exe «Lista de pastas
adicionais que precisam ser protegidas: D:\Folder' - Atribuições: - Grupos incluídos: Grupo 2, Grupo B Configuração do Windows Autopilot A ADatum possui um perfil de
implantação do Windows Autopilot configurado conforme mostrado na imagem a seguir. Atualmente, não há dispositivos implantados usando o Windows Autopilot. O
conector do Intune para Active Directory está instalado no Servidor 1. Requisitos e Alterações Planejadas A ADatum planeja implementar as seguintes alterações:
Adquirir um novo dispositivo Windows 10 denominado Device6 e registré-o no Intune. - Os novos computadores serão implantados usando o Windows Autopilot e serão
ingressados no Azure AD de forma híbrida. « Implantar um perfil de configuração de limite de rede com as seguintes configurações: - Nome: Boundary1 - Limite de rede:
192.168.1.0/24 - Etiquetas de escopo: Tag} - Atribuições: - Grupos incluídos: Group1, Group2

Nome tema operacional Função

DC1 Windows Server 2019 Controlador de dominio
Servidor1 Windows Server 2016 Servidor membro
Servidor 2 Windows Server 2019 Servidor membro

Nome Função do Azure AD Membro de
Usuario 1 Administrador de Dispositivos na Nuvem GrupoA
Usuario 2 Administrador Local de Dispositivos Ingressados no Azure AD Grupo B
Usuário3 Leitor Global GrupoA, GrupoB
Usuario 4 Administrador Global Grupo 1.

Nome Tipo Membro de Escopo (Tags) |]
Dispositivo 1 De propriedade da empresa Grupo 1 Padrão — En
Dispositivo 2 De propriedade da empresa Grupo 1, Grupo 2 E Etiqueta 2
Dispositivo3 | De propriedade pessoal Grupo 1 Etiqueta!

Dispositivo | Daprepiiadade pessoal Grupo 2 Etiqueta 2
DispositivoS [De propriedade corporativa Grupo 3 Padrão
Nome Criptografia de unidade BitLocker Inicialização segura Conexão VPN
(BitLocker)
Dispositivo 1 Sim Não VPN1
Dispositivo 2 Sim Sim VPN1, VPN3
Dispositivo 3 Nao, Não VPN3
Dispositivo 4 Não Sim Nenhum
Dispositivo 5 Sim Não Nenhum

---

## Página/Imagem 42 (imagens/img_42.png)

InterO

Configuração

Atribuição

somente BitLocker

(Grupo 1

somente Inicialização Segura

Grupo 1

[Políticad— | Exgrsiticckor o hicaização Segura

Grupo 2

As configurações da política de conformidade são mostradas na figura a seguir.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma "Política de Conformidade de
Dispositivo Integrada, que é refletida no monitoramento do disp ositivo.

Marcar dispositivos sem politica de conformidade atribuída como © Não em conformidade )

Detecção aprimorada de jailbreak ©

Periodo de validade do status de conformidade (dias) ©

Criar perfil

PC com Windows

Resumo

Nome

Descrição
Converter todos os dispositivos de destino para o Autopilot

Tipo de dispositivo

Experiência inicial (OOBE)

Modo de implantação

Ingressar no Azure AD como

Ignorar verificação de conectividade com o AD (visualização)
Idioma (Região)
Configurar teclado automaticamente

Termos de Licença de Software da Microsoft

” Experiência inicial (OOBE)

C Ativado

Desativado )

4 Revisão + criação

[30 “|
4” atribuições
Perfil 1
Sim
PC com Windows

Orientado pelo usuário
Ingressado no Azure AD

Não

Padrão do sistema operacional
Sim

Ocultar

---

## Página/Imagem 43 (imagens/img_43.png)

Configurações de privacidade

Ocultar

Ocultar opções de alteração de conta Ocultar
Tipo de conta de usuário Padrão
Permitir configuração inicial White Glove Não
Aplicar modelo de nome do dispositivo Não
Atribuições

Grupos incluídos Grupo 1
Grupos excluídos Grupo 2

+ Implante dois perfis de configuração de VPN chamados Connection e Connection2 com as seguintes configurações:
- Nome: Connection1

- Nome da conexão: VPN1

- Tipo de conexão: L2TP

- Atribuições:

- Grupos incluídos: Grupo1, Grupo2, GrupoA
- Grupos excluídos: ~ -

Nome: Connection?

- Nome da conexão: VPN2

- Tipo de conexão: IKEv2

- Atribuições:

- Grupos incluídos: GrupoA

- Grupos excluídos: GrupoB

Requisitos Técnicos

A ADatum deve atender aos seguintes requisitos técnicos:
+ Os usuários do GrupoA devem poder implantar novos computadores.
* O esforço administrativo deve ser minimizado.

Para cada uma das afirmações a seguir, selecione Sim se a afirmação for verdadeira. Caso contrário, selecione Não.

OBSERVAÇÃO: Cada seleção correta vale um ponto.

Área de Respostas
Declarações Sim Não
Se o Usuário 1 associar um dispositivo Windows 10 ao Azure AD, o dispositivo o o

será inscrito no Intune automaticamente.

Se o Usuário 2 associar um dispositivo Windows 10 ao Azure AD, o dispositivo o o
será inscrito no Intune automaticamente.

Se o Usuário 3 associar um dispositivo Windows 10 ao Azure AD, o dispositivo o o
será inscrito no Intune automaticamente.

---

## Página/Imagem 44 (imagens/img_44.png)

E Intero

OBSERVAÇÃO: Cada seleção correta vale um ponto.

Área de Respostas

Afirmações Sim

Se o Usuário 1 associar um dispositivo Windows 10 ao Azure AD, o dispositivo fo} o)
será inscrito no Intune automaticamente.

Se o Usuário 2 associar um dispositivo Windows 10 ao Azure AD, o dispositivo o
será inscrito no Intune automaticamente.

Se o Usuário 3 associar um dispositivo Windows 10 ao Azure AD, o o o
dispositivo será inscrito no Intune automaticamente.

Ocultar solução iscussão OD

Resposta correta:

Área de Respostas

afirmações sim Não

Se o Usuário 1 associar um dispositivo Windows 10 ao Azure AD, [0] o
dispositivo será inscrito no Intune automaticamente.

Se o Usuário 2 associar um dispositivo Windows 10 ao Azure AD, o dispositivo ¢- o
será inscrito no Intune automaticamente.

Se o Usuário 3 associar um dispositivo Windows 10 ao Azure AD, o dispositivo > o
será inscrito no Intune automaticamente.

---

## Página/Imagem 45 (imagens/img_45.png)

É InterO

Questão nº 150 (Tópico: Exame A) Tópico 1

Visão geral do estudo de caso
A ADatum Corporation é uma empresa de consultoria com sede em Montreal e filiais em Seattle e Nova York.

A ADatum possui uma assinatura do Microsoft 365 ES. Ambiente

Ambiente de rede

A rede contém um domínio Active Directory local chamado adatum.com. O domínio contém os servidores mostrados na tabela a seguir.

Função

Tome Sistema operacional
Dei Windows Server 2019 Controlador de domínio
Servidert Windows Server 2016 Servidor membro
Servidor 2 Windows Server 2019 Servidor membro

A ADatum possui um tenant híbrido do Azure AD chamado adatum.com.
Usuários e grupos
O tenant adatum.com contém os usuários mostrados na tabela a seguir.

Nome Função do Azure AD Membro de
Usuário! Administrador de Dispositivos na Nuvem (GrupoÃ
Usuário? — |Administrador Local de Dispositivos Ingressadosno Azure AD [Grupo B.
Usuário? Leitor Global GrupoA, GrupoB
Usuário 4 Administrador Global Grupo 1

Todos os usuários possuem uma licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3.
O roaming corporativo está habilitado para o Grupo 1 e o Grupo A.

O Grupo 1 e o Grupo 2 têm o tipo de associação "Atribuído”.

Dispositivos
A ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir.
Nome, Membro de Escopo (Tags) |
Dispositivo 1 q Grupo1 = Padraio
Dispositivo in [Grupo 1,Grupo 2 __[etiquetaz
Dispositivo 3 Grupo 1 Etiqueta!
Dispositive a | Grupo 2 Eiqueta?
Dispostivos [Corporativo Grupo 3 Padrão

Os dispositivos Windows 10 estão ingressados no Azure AD e registrados no Microsoft Intune.
Os dispositivos Windows 10 estão confiaurados conforme mostrado na tabela a seauir.

[Nome Criptografia de Unidade BitLocker | Incaizaçãosegua | Conexão VPN
(BitLocker)
Dspositner Nao VPNi
Dispositno? Sim VPN1, VPN3
Dsposttves Não VeN3
Dispositivo Nenhum
Dispostinos [sm Não Nenhum

Todos os dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Folder1.
Configuração do Microsoft Intune
O Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir.

Nome, Atribuição |]
Política Exigir somente BitLocker [Grupo 7 o
Política [Exigir somente Inicialização segura Grupo?

Política 3 Exigir BitLocker e Inicialização Segura ‘Grupo 2

As configurações da política de conformidade são mostradas na figura a seguir.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma "Política de Conformidade de
Dispositivo Integrada", que é refletida no monitoramento do dispositivo.

Marcar dispositivos sem política de conformidade atribuída como © (O êmconoridado Não em conformidade )

---

## Página/Imagem 46 (imagens/img_46.png)

Detecção aprimorada de jailbreak © C Ativado

Periodo de validade do status de conformidade (dias) © 30

id

As configurações de Registro Automático têm as seguintes configurações:

* Escopo de usuário MDM: Grupo A
* Escopo de usuário MAM: Grupo B

Você tem um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso controlado a pastas:
* Nome: Protection!

+ Proteção de pasta: Habilitar

+ Lista de aplicativos que têm acesso a pastas protegidas: C:\*\AppA.exe

+ Lista de pastas adicionais que precisam ser protegidas: D:\Folder1

* Atribuições:

- Grupos incluídos: Grupo 2, Grupo B

Configuração do Windows Autopilot

A ADatum possui um perfil de implantação do Windows Autopilot configurado conforme mostrado na figura a seguir.

Criar perfil

PC com Windows

” Experiência inicial (OOBE) / Tarefas 4 Revisar + criar

Perfil1

Descrição —

Converter todos os dispositivos de destino para o Autopilot Sim

Tipo de dispositivo PC com Windows

Experiência inicial (OOBE)

Modo de implantação Orientado pelo usuário

Ingressar no Azure AD como Ingressado no Azure AD

Ignorar verificação de conectividade com o AD (prévia) Não

Idioma (Região) Padrão do sistema operacional

Configurar teclado automaticamente Sim

Termos de Licença de Software da Microsoft Ocultar

Configurações de privacidade Ocultar

Ocultar opções de alteração de conta Ocultar

Tipo de conta de usuário Padrão

Permitir OOBE White Glove Não

Aplicar modelo de nome de dispositivo Não

---

## Página/Imagem 47 (imagens/img_47.png)

InterO

Atribuições
Grupos incluídos Grupo 1
Grupos excluídos Grupo 2

Atualmente, não há dispositivos implantados usando o Windows Autopilot

O conector do Intune para o Active Directory está instalado no Servidor 1.

Atualmente, não há dispositivos implantados usando o Windows Autopilot
O conector do Intune para o Active Directory está instalado no Servidor 1
Requisitos

Alterações Planejadas

A ADatum planeja implementar as seguintes alterações:

Adquirir um novo dispositivo Windows 10 chamado Devices e registré+lo no Intune
+ Novos computadores serão implantados usando o Windows Autopilot e serão ingressados no Azure AD híbrido.
+ Foi implementado um perfil de configuração de limite de rede com as seguintes configurações:
- Nome: Boundary1
- Limite de rede: 192.168.1.0/24
- Etiquetas de escopo: Tag!
- Atribuições:
- Grupos incluídos: Grupo, Grupo?
+ Implante dois perfis de configuração de VPN chamados Connection? e Connection? com as seguintes configurações:
- Nome: Connection1
- Nome da conexão: VPN1
Tipo de conexão: L2TP
- Atribuições:
- Grupos incluídos: Grupo, Grupo2, GrupoA
- Grupos excluídos: - -
Nome: Connection?
- Nome da conexão: VPN2
= Tipo de conexão: IKEV2
- Atribuições:
- Grupos incluídos: GrupoA
= Grupos excluídos: GrupoB

Requisitos Técnicos

O ADatum deve atender aos seguintes requisitos técnicos:
+ Os usuários do GrupoA devem poder implantar novos computadores,
+ O esforço administrativo deve ser minimizado.

Você precisa garantir que os objetos de computador possam ser criados como parte da implantação do Windows Autopilot. A solução deve atender aos requisitos
técnicos.

A quem você deve conceder o direito de criar os objetos de computador?

A. Servidorl
8.0C1

C. Grupo A

D. Servidorz

---

## Página/Imagem 48 (imagens/img_48.png)

E Intero

Você precisa garantir que os objetos de computador possam ser criados como parte da implantação do Windows Autopilot. A solução deve atender aos requisitos
técnicos.

A quem você deve conceder o direito de criar os objetos de computador?

A Servidor! CEE ]
B.DC1

C. Grupo A
D. Servidor?

---

## Página/Imagem 49 (imagens/img_49.png)

Questão nº 151

Estudo de Caso HOTSPOT

Visão Geral

A ADatum Corporation é uma empresa de consultoria com sede em Montreal efiliais em Seattle e Nova York
A ADatum possui uma assinatura do Microsoft 365 E5. Ambiente Ambiente de Rede

Arede contém um dominio Active Directory local chamado adatum.com. O domínio contém os servidores mostrados na tabela a seguir. A ADatum possui um tenant
híbrido do Azure AD chamado adatum.com. Usuários e Grupos O tenant adatum.com contém os usuários mostrados na tabela a seguir. Todos os usuários possuem uma
licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3. O roaming corporativo está habilitado para o Grupo 1 € o Grupo A. O Grupo 1 eo
Grupo 2 têm o tipo de associação “atribuído”. Dispositivos A ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir. Os dispositivos Windows 10
estão ingressados no Azure AD e registrados no Microsoft Intune. Os dispositivos Windows 10 estão configurados conforme mostrado na tabela a seguir. Todos os
dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Folder1. Configuração do Microsoft Intune O
Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir. As configurações de Registro Automático têm as seguintes configurações: « Escopo
de usuário MDM: Grupo A + Escopo de usuário MAM: Grupo B Você possui um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso
controlado a pastas: - Nome: Protection1 + Proteção de pasta: Habilitar - Lista de aplicativos que têm acesso a pastas protegidas: C:\*\AppA.eve « Lista de pastas
adicionais que precisam ser protegidas: D:\Foldert - Atribuições: - Grupos incluídos: Grupo 2, Grupo B Configuração do Windows Autopilot A ADatum possui um perfil de
implantação do Windows Autopilot configurado conforme mostrado na imagem a seguir. Atualmente, não há dispositivos implantados usendo o Windows Autopilot. O
conector do Intune para Active Directory está instalado no Servidor 1. Requisitos e Alterações Planejadas A Datum planeja implementar as seguintes alterações: +
Adquirir um novo dispositivo Windows 10 denominado Device6 e registrá-io no Intune. + Os novos computadores serão implantados usando o Windows Autopilot e serão
ingressados no Azure AD de forma híbrida. + Implantar um perfil de configuração de limite de rede com as seguintes configurações: - Nome: Boundary! - Limite de rede:
192.168.1.0/24 - Etiquetas de escopo: Tag] - Atribuições: - Grupos incluídos: Group1, Group?

Nome Sistema operacional Fungao
DC1 Windows Server 2019 Controlador de dominio
Servidor1 Windows Server 2016 Servidor membro
Servidor 2 Windows Server 2019 Servidor membro

Nome Função do Azure AD Membro de
Usuário 1 Administrador de Dispositivos na Nuvem GrupoA
Usuário 2 Administrador Local de Dispositivos Ingressados no Azure AD Grupo B
Usuário3 Leitor Global GrupoA, GrupoB
Usuario 4 Administrador Global Grupo 1.
Nome Tipo Membro de Escopo (Tags)
Dispositivo 1 De propriedade da empresa Grupo1 = Padrão
Dispositivo 2 De propriedade da empresa Grupo 1, Grupo 2 Etiqueta 2
Dispositivo 3 De propriedade pessoal Grupo 1 Etiqueta!
Dispositivo 4 De proprtadado pessoal Grupo 2 Etiqueta 2
Dispositivo 5 | De propriedade corporativa Grupo 3 Padrão
Nome Criptografia de unidade BitLocker Inicialização segura Conexão VPN
(BitLocker)

Dispositivo 1 Sim Não VPN1
Dispositivo 2 Sim Sim VPN1, VPN3
Dispositivo 3 Não Não VPN3
Dispositivo 4 Não Sim Nenhum
Dispositivo 5 Sim Não Nenhum

---

## Página/Imagem 50 (imagens/img_50.png)

Nome ES 7
Politica Exigir somente BitLocker (Grupo 1 |
Politica gi somente iialização Segura, (Grupo
Politica Engi BiLocker e icialização Segura Grupo 77

As configurações da política de conformidade são mostradas na figura a seguir.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma “Política de Conformidade de
Dispositivo Integrada”, que é refletida no monitoramento do dispositivo.

Marcar dispositivos sem política de conformidade atribuída como O Não emconformidade )

Detecção aprimorada de jailbreak ©

Periodo de validade do status de conformidade (dias) ©

Criar perfil

PC comWindows

S ise

Resumo

Nome

Descrição

Converter todos os dispositivos de destino para o Autopilot

Tipo de dispositivo

Experiência inicial (OOBE)

Modo de implantação

Ingressar no Azure AD como

Ignorar verificação de conectividade com o AD (visualização)
Idioma (Região)
Configurar teclado automaticamente

Termos de Licença de Software da Microsoft

Experiência inicial (OOBE)

( Ativado

[30

4” Atribuições

Perfil1

Sim

PC comWindows

Orientado pelo usuário

Ingressado no Azure AD

Não

Padrão do sistema operacional
Sim

Ocultar

4 Revisão + criação

---

## Página/Imagem 51 (imagens/img_51.png)

E Intero

Configurações de privacidade Ocultar
Ocultar opções de alteração de conta Ocultar
Tipo de conta de usuário Padrão
Permitir configuração inicial White Glove Não
Aplicar modelo de nome do dispositivo Não
Atribuições

Grupos incluídos Grupo 1
Grupos excluídos Grupo 2

+ Implante dois perfis de configuração de VPN chamados Connection’ e Connection? com as seguintes configurações:
- Nome: Connectiont

- Nome da conexão: VPN1

-Tipo de conexão: L2TP

- Atribuições:

- Grupos incluídos: Grupo? Grupo2, GrupoA
- Grupos excluídos: ~ -

Nome: Connection?

- Nome da conexão: VPNZ

-Tipo de conexão: IKEv2

- Atribuições:

- Grupos incluídos: GrupoA

- Grupos excluídos: GrupoB

Requisitos Técnicos
A ADatum deve atender aos seguintes requisitos técnicos:

+ Os usuários do GrupoA devem poder implantar novos computadores.
+ O esforço administrativo deve ser minimizado.

Você implementa as alterações planejadas para Connection! e Connectionz

Quantas conexões VPN haverá para o Usuário! quando ele fizer login no Dispositivol e no Dispositivo2? Para responder, selecione as opções apropriadas na área de
resposta

OBSERVAÇÃO: Cada seleção correta vale um ponto.

Answer Area

Device1 lv
1
2
3
4
5

Devicez: lv

fron

---

## Página/Imagem 52 (imagens/img_52.png)

E InterO

Answer Area

Device1 iv

Device2: Vv

=

Ges oes

---

## Página/Imagem 53 (imagens/img_53.png)

Que:

nº 152 (Tópico: Exame A)

Visão geral do estudo de caso
A ADatum Corporation é uma empresa de consultoria com sede em Montreal e filiais em Seattle e Nova York.
A ADatum possui uma assinatura do Microsoft 365 ES. Ambiente

Ambiente de rede
A rede contém um domínio Active Directory local chamado adatum.com. O domínio contém os servidores mostrados na tabela a seguir.
Tome Sistema operacional Função
DC1 Windows Server 2019 Controlador de dominio
Servidor! Windows Server 2016 Servidor membro
Servidor? Windows Server 2019. Servidor membro

A ADatum possui um tenant híbrido do Azure AD chamado adatum.com.
Usuários e grupos
O tenant adatum.com contém os usuários mostrados na tabela a seguir.

Nome Função do Azure AD Membro de
UsuárioT Administrador de Dispositivos na Nuvem (ErpoA
Usuário? | [Administrador Local de Dispositivos Ingressados no AzureAD [Grupo B.
Usuarios [Leitor Global i GrupoA, GrupoB
Usvariod [Administrador Global Grupo 1

Todos os usuários possuem uma licença do Microsoft Office 365 e uma licença do Enterprise Mobility + Security E3.
O roaming corporativo está habilitado para o Grupo 1 e o Grupo A.

O Grupo 1 e o Grupo 2 têm o tipo de associação "Atribuído”.

Dispositivos
A ADatum possui os dispositivos Windows 10 mostrados na tabela a seguir.
Nome Tipo Membro de Escopo (Tags) |
Dispositivo! ICorporativo, a Grupo 1 ieee |e
Dispositivo2__ |Corporativo | Grupo 1,Grupo 2 __|Etiqueta2
Dipositivo3 [Pessoal = Grupo 1 Etiqueta!
Dspositvos | Pessoa] — — Grupo 2 Etiqueta?
dispostos [Corporativo Grupo 3 Padrão,

Os dispositivos Windows 10 estão ingressados no Azure AD e registrados no Microsoft Intune.
Os dispositivos Windows 10 estão confiaurados conforme mostrado na tabela a sequir.
Conexão VPN

[Nome Criptografia de unidade BitLocker | Inicialização segura

(BitLocker)
Dapostvor Nao VPNI
Dispositivo Sim VPN, VPN3
Dispositivos Não VN
Dispositivo Sim Nenhum
Dspoaitvos [sim Não Nenhum

Todos os dispositivos ingressados no Azure AD possuem um arquivo executável chamado C:\AppA.exe e uma pasta chamada D:\Foldert.
Configuração do Microsoft Intune

O Microsoft Intune possui as políticas de conformidade mostradas na tabela a seguir.

Nome Eração Atribuição |]
Politica 1 a [Grupo 1 —
Politica 2 Exgir somente Inicialização segura (Grupo 1
Política 3 Exigir BitLocker e Inicialização Segura (Grupo 2

As configurações da política de conformidade são mostradas na figura a seguir.

Essas configurações definem como o serviço de conformidade trata os dispositivos. Cada dispositivo as avalia como uma “Politica de Conformidade de
Dispositivo Integrada", que é refletida no monitoramento do dispositivo.

Marcar dispositivos sem política de conformidade atribuída como © (O mcontoridado Não em conformidade )

---

## Página/Imagem 54 (imagens/img_54.png)

Detecção aprimorada de jailbreak © C Ativado

Periodo de validade do status de conformidade (dias) © 30

id

As configurações de Registro Automático têm as seguintes configurações:

* Escopo de usuário MDM: Grupo A
* Escopo de usuário MAM: Grupo B

Você tem um perfil de configuração de Proteção de Endpoint com as seguintes configurações de Acesso controlado a pastas:
* Nome: Protection!

+ Proteção de pasta: Habilitar

+ Lista de aplicativos que têm acesso a pastas protegidas: C:\*\AppA.exe

+ Lista de pastas adicionais que precisam ser protegidas: D:\Folder1

* Atribuições:

- Grupos incluídos: Grupo 2, Grupo B

Configuração do Windows Autopilot

A ADatum possui um perfil de implantação do Windows Autopilot configurado conforme mostrado na figura a seguir.

Criar perfil

PC com Windows

” Experiência inicial (OOBE) / Tarefas 4 Revisar + criar

Perfil1

Descrição —

Converter todos os dispositivos de destino para o Autopilot Sim

Tipo de dispositivo PC com Windows

Experiência inicial (OOBE)

Modo de implantação Orientado pelo usuário

Ingressar no Azure AD como Ingressado no Azure AD

Ignorar verificação de conectividade com o AD (prévia) Não

Idioma (Região) Padrão do sistema operacional

Configurar teclado automaticamente Sim

Termos de Licença de Software da Microsoft Ocultar

Configurações de privacidade Ocultar

Ocultar opções de alteração de conta Ocultar

Tipo de conta de usuário Padrão

Permitir OOBE White Glove Não

Aplicar modelo de nome de dispositivo Não

---

## Página/Imagem 55 (imagens/img_55.png)

InterO

Atribuições
Grupos incluídos Grupo 1
Grupos excluídos Grupo 2

Atualmente, não há dispositivos implantados usando o Windows Autopilot

O conector do Intune para o Active Directory está instalado no Servidor 1.

Atualmente, não há dispositivos implantados usando o Windows Autopilot.
O conector do Intune para o Active Directory está instalado no Servidor 1
Requisitos

Alterações Planejadas

A ADatum planeja implementar as seguintes alterações:

+ Adquirir um novo dispositivo Windows 10 chamado Devices e registré+lo no Intune
+ Novos computadores serão implantados usando o Windows Autopilot e serão ingressados no Azure AD híbrido.
+ Foi implementado um perfil de configuração de limite de rede com as seguintes configurações:
- Nome: Boundary1
- Limite de rede: 192.168.1.0/24
- Etiquetas de escopo: Tag!
- Atribuições:
- Grupos incluídos: Grupot, Grupo?
+ Implante dois perfis de configuração de VPN chamados Connection? e Connection? com as seguintes configurações:
- Nome: Connection1
- Nome da conexão: VPN1
= Tipo de conexão: L2TP
- Atribuições:
- Grupos incluídos: Grupo, Grupo2, GrupoA
- Grupos excluídos: - -
Nome: Connection2
Nome da conexão: VPN2
-Tipo de conexão: IKEv2
- Atribuições:
Grupos incluídos: GrupoA
Grupos excluídos: GrupoB

Requisitos técnicos

A ADatum deve atender aos seguintes requisitos técnicos:
+ Os usuários do GrupoA devem poder implantar novos computadores.
+ O esforço administrativo deve ser minimizado.

Qual usuário pode inscrever o Dispositivo no Intune?

A. Somente os usuários 4 e 1
B. Somente os usuários 4e2
C. Somente os usuários 4, 1e2

D. Usuário 1, Usuário 2, Usuário 3 e Usuário 4

---

## Página/Imagem 56 (imagens/img_56.png)

InterO

Qual usuário pode inscrever o Dispositivo6 no Intune?

A Somente os usuários 4e 1 (EEEED
B. Somente os usuários 4e 2
C. Somente os usuários 4,1e2

D. Usuário 1, Usuário 2, Usuário 3 e Usuário 4

---

## Página/Imagem 57 (imagens/img_57.png)



---

