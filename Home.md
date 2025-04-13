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

O portal do Azure geralmente é a melhor interface para realizar tarefas únicas ou verificar opções de configuração em detalhes.

Em geral, o portal não permite automatizar tarefas repetitivas. Por exemplo, para configurar várias VMs, você precisaria criá-las uma de cada vez. 
Esse processo pode tornar a abordagem do portal menos ideal para tarefas complexas que envolvem repetição. Para esses tipos de tarefas, o Azure PowerShell e a CLI do Azure podem ser úteis.

## 2-) POWERSHELL DO AZURE
O Azure PowerShell permite se conectar à assinatura do Azure e gerenciar recursos.

Por exemplo, o Azure PowerShell oferece o comando New-AzVM, que cria uma máquina virtual em sua assinatura do Azure. Para usá-lo, inicie o PowerShell e instale o módulo do Azure PowerShell caso ainda não tenha sido instalado. Em seguida, entre em sua conta do Azure usando o comando Connect-AzAccount e emita um comando como:

New-AzVM 
    -ResourceGroupName "MyResourceGroup" 
    -Name "TestVm" 
    -Image "UbuntuLTS" 
    ...





