# OPÇOES DE GERENCIAMENTO DO AZURE

Você pode configurar e gerenciar o Azure usando uma ampla gama de ferramentas e plataformas. 
Existem ferramentas disponíveis para a linha de comando, SDKs (Software Development Kits) 
específicos a uma linguagem, ferramentas para desenvolvedores, ferramentas para a migração e 
muitas outras.

**As ferramentas normalmente usadas para a interação e para o gerenciamento diário incluem:**

* Portal do Azure para interagir com o Azure por meio de uma interface gráfica do usuário;
* Azure PowerShell e CLI (interface de linha de comando) do Azure para interações baseadas em automação e linha de comando com o Azure;
* Azure Cloud Shell para uma interface de linha de comando baseada na Web;
* Aplicativo móvel do Azure para monitorar e gerenciar seus recursos no dispositivo móvel;
* Também há SDKs do Azure para uma variedade de linguagens e estruturas e APIs REST que ajudam a gerenciar e controlar os recursos do Azure 
de maneira programática.

Ao começar a usar o Azure, você usará o portal do Azure na maioria das vezes.

## 1-) PORTAL DO AZURE
O [portal do Azure](https://portal.azure.com/) é um site público que você pode acessar com qualquer navegador da Web. Depois de entrar com 
sua conta do Azure, você pode criar, gerenciar e monitorar os serviços e recursos do Azure. No portal do Azure, você pode usar a pesquisa para
encontrar diferentes tipos de serviços e acessar links para obter ajuda em um tópico. O portal do Azure também orienta você em tarefas administrativas complexas usando assistentes e dicas de ferramentas.

![image](https://github.com/user-attachments/assets/0037650a-eafc-4a14-b761-02180100d6f2)

O portal do Azure geralmente é a melhor interface para realizar tarefas únicas ou verificar opções de configuração em detalhes.

Em geral, o portal não permite automatizar tarefas repetitivas. Por exemplo, para configurar várias VMs, você precisaria criá-las uma de cada vez. 
Esse processo pode tornar a abordagem do portal menos ideal para tarefas complexas que envolvem repetição. Para esses tipos de tarefas, o Azure PowerShell e a CLI do Azure podem ser úteis.

## 2-) POWERSHELL DO AZURE
O Azure PowerShell permite se conectar à assinatura do Azure e gerenciar recursos.

Por exemplo, o Azure PowerShell oferece o comando New-AzVM, que cria uma máquina virtual em sua assinatura do Azure. Para usá-lo, inicie o PowerShell e instale o módulo do Azure PowerShell caso ainda não tenha sido instalado. Em seguida, entre em sua conta do Azure usando o comando Connect-AzAccount e emita um comando como:

![image](https://github.com/user-attachments/assets/cbdc6831-e2b1-4022-82fb-fb902a0dafa6)

## 3-) CLI DO AZURA
A CLI do Azure é um programa de linha de comando que se conecta ao Azure e executa comandos administrativos em recursos do Azure. 
A CLI do Azure pode ser executada no Windows, Linux ou macOS.

Por exemplo, para criar uma VM, abra uma janela do prompt de comando e instale a CLI do Azure se ainda não tiver sido instalada. Em seguida, entre no Azure usando o comando az login e emita um comando como:

![image](https://github.com/user-attachments/assets/f2672884-b44a-4931-b810-e5e484a05533)

## 4-) AZURE CLOUD SHELL
O [Azure Cloud Shell](https://shell.azure.com/) é um shell interativo, autenticado e acessível pelo navegador para o gerenciamento de recursos do Azure usando ferramentas de script como a CLI do Azure ou o Azure PowerShell. O Cloud Shell também tem muitas outras ferramentas de desenvolvedor disponíveis, como editores de texto, ferramentas de controle do código-fonte, bancos de dados e muito mais.

![image](https://github.com/user-attachments/assets/0dac0d8f-47ca-4e41-ab3b-3a2bb2d4fa84)

Você pode acessar a Azure Cloud Shell de dentro do portal do Azure ou acessando https://shell.azure.com/.

## 5-) APLICATIVO MÓVEL DO AZURE.

O [aplicativo móvel do Microsoft Azure](https://aka.ms/azuremobileapp/) permite que você acesse, gerencie e monitore todas as suas contas e seus recursos do Azure em seu telefone Android ou tablet iOS ou Android.

Depois de instalado, você pode executar muitas tarefas comuns do Azure, como:

* Verifique o status atual e as métricas críticas de seus serviços.
* Mantenha-se informado com notificações e alertas sobre problemas de integridade importantes.
* Examine os alertas mais recentes do Azure.
* Inicie, interrompa e reinicie máquinas virtuais ou aplicativos Web.
* Conecte-se às suas máquinas virtuais.
* Gerenciar permissões com controle de acesso baseado em função (RBAC).
* Use o Azure Cloud Shell para executar scripts salvos ou executar tarefas administrativas.


## 1. Navegar no portal

Com uma conta do Azure, você pode entrar no portal do Azure. O portal é um site de administração baseado na Web que permite 
interagir com os serviços do Azure e os recursos que você criou. Quase tudo o que você faz com o Azure pode ser feito por meio 
dessa interface da Web.

## 1.1 Layout do portal do Azure
Quando você entra pela primeira vez no portal do Microsoft Azure, a página padrão é a Página Inicial.

![image](https://github.com/user-attachments/assets/4443970d-7502-48a4-8251-37e07108205b)

Você pode alterar sua exibição padrão para o Dashboard personalizável nas configurações do portal. Você aprenderá mais sobre 
dashboards mais adiante neste módulo.

## Menu do portal.

Na barra lateral esquerda do portal se encontra o menu do portal, que lista diferentes serviços e tipos de recursos do Azure.

O Azure tem muito mais serviços do que os mostrados neste menu. Os serviços listados aqui são os que estão em seus Favoritos.

É possível personalizar seus Favoritos com os tipos de recursos específicos que você tende a criar ou administrar com mais frequência.










