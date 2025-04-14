# Introdução ao Azure Cloud Shell

O **_Azure Cloud Shell_** é uma experiência de linha de comando acessível por navegador para gerenciar recursos do Azure. Ele proporciona a você a flexibilidade de escolher a experiência de **_shell_** mais adequada para o modo como você trabalha, **_Bash_** ou **_PowerShell_**. Tradicionalmente, para interagir com os recursos do Azure por meio da linha de comando, você precisa instalar os componentes necessários no computador local (PC, Mac, Linux). Com o Cloud Shell, você tem um shell autenticado e interativo que não faz parte de um computador local.

Você é administrador de TI da Contoso Corporation, responsável pela infraestrutura de nuvem na qual a empresa hospeda os aplicativos. Esses aplicativos usam recursos de nuvem diferentes, como VMs do Azure, armazenamento de blobs do Azure, rede do Azure e outros. Em muitas ocasiões, você é solicitado a executar operações nesses recursos de nuvem em momentos em que não está usando seu laptop de trabalho. Em alguns casos, você está com o laptop de um amigo, um smartphone ou outro computador pessoal.

Neste módulo, você aprenderá o que o Azure Cloud Shell faz, como ele funciona e quando você deve escolher usar o Cloud Shell como uma solução para atender às necessidades da sua organização.

# Objetivos de aprendizagem
Neste módulo, você vai:

* Descrever o Azure Cloud Shell e as funcionalidades que ele fornece.
* Determinar se o Cloud Shell atende às necessidades de sua organização.
* Reconhecer como usar o Cloud Shell e persistir arquivos para várias sessões.

# O que é o Azure Cloud Shell?

O Azure Cloud Shell é um ambiente de linha de comando que você pode acessar por meio do navegador da Web. Você pode usar esse ambiente para gerenciar recursos do Azure, incluindo VMs, armazenamento e rede da mesma forma que faz ao usar a CLI do Azure ou o Azure PowerShell.

Como o Cloud Shell é gerenciado pela Microsoft, você sempre terá acesso às versões mais recentes da CLI do Azure e dos módulos do PowerShell diretamente de qualquer navegador. Você não precisa se preocupar em manter os módulos atualizados. Com o Cloud Shell, basta abrir o navegador e entrar para ter acesso a um ambiente de linha de comando totalmente conectado às permissões da sua conta e aos recursos aos quais você tem acesso. Tudo isso funciona em uma infraestrutura compatível com criptografia dupla em repouso por padrão. Não será necessário realizar mais nenhuma ação.

O Azure Cloud Shell também fornece armazenamento em nuvem para persistir arquivos como chaves SSH, scripts e muito mais. Essa funcionalidade permite acessar arquivos importantes entre sessões e com computadores diferentes. Por fim, você pode usar o editor do Cloud Shell para fazer alterações em arquivos, como scripts, que são salvos nesse armazenamento em nuvem diretamente da interface do Cloud Shell.

# Como funciona o Azure Cloud Shell?

Como administrador de TI da Contoso Corporation, você está frequentemente de plantão para executar tarefas administrativas e resolver interrupções de carga de trabalho para recursos nas assinaturas do Azure da sua organização. Ao visitar um membro da família durante um fim de semana em que você está de plantão, você é notificado pela equipe de desenvolvimento de que uma VM do Azure parou de responder durante a manutenção agendada para a atualização de um aplicativo em execução na VM. Como os desenvolvedores não receberam acesso à infraestrutura de hospedagem de máquina virtual do Azure subjacente e só podem acessar remotamente a VM quando ela está operando normalmente, você está sendo chamado para diagnosticar e corrigir o problema.

Como você está visitando sua família, você não tem acesso à sua estação de trabalho administrativa e aos scripts de diagnóstico. Você tem acesso a um laptop com um navegador da Internet. Usando o laptop, você deve navegar até o portal do Azure, autenticar-se na assinatura do Azure da sua organização, abrir o Azure Cloud Shell, montar um compartilhamento de arquivos do Azure, acessar seus scripts de diagnóstico e diagnosticar e corrigir os problemas com a VM, fazendo com que ela volte a operar.

# Acessar o Cloud Shell
Você tem algumas opções diferentes para acessar o Azure Cloud Shell:

* Em um link direto: https://shell.azure.com/

![image](https://github.com/user-attachments/assets/e34a293c-dfc2-4736-b28f-a1d85ffa985b)

* No portal do Azure

![image](https://github.com/user-attachments/assets/028cb7b0-d723-4592-973b-c8dc60fdce43)

* Em snippets de código ao acessar Microsoft Learn:

![image](https://github.com/user-attachments/assets/17bc1785-4778-445f-a715-ef9ae44098ba)

Quando você abre uma sessão do _**Cloud Shell**_, um host temporário é alocado para sua sessão. Essa VM é pré-configurada com as versões mais recentes do PowerShell e do Bash. Em seguida, você pode selecionar a experiência de linha de comando que deseja usar:

![image](https://github.com/user-attachments/assets/0d8277e6-3be4-4003-8329-d757fc69e5cd)

Depois de selecionar a experiência de shell que deseja usar, você pode começar a gerenciar seus recursos do Azure:

![image](https://github.com/user-attachments/assets/12c0f126-69d1-429f-a7ca-a3a53eff4cc4)

As sessões do Cloud Shell terminam após 20 minutos de inatividade. Quando uma sessão termina, os arquivos no CloudDrive são persistentes, mas você precisará iniciar uma nova sessão para acessar o ambiente do Cloud Shell.

# Acessar seus próprios scripts e arquivos

Ao usar Cloud Shell, talvez você também precise executar scripts ou usar arquivos para ações diferentes. Você pode persistir arquivos no Cloud Shell usando o Azure CloudDrive:

![image](https://github.com/user-attachments/assets/859c3f1c-fda3-40e9-9871-b0947b8b54d9)

Depois de carregar arquivos, você pode interagir com eles como faria em uma sessão regular do PowerShell ou do Bash:

![image](https://github.com/user-attachments/assets/b16222e8-ed13-4c75-9e2e-a0dadce3f3a8)

Agora que o seu arquivo reside no CloudDrive, você pode fechar a sessão e abrir outra em um dispositivo diferente e ainda acessar o mesmo arquivo. O Cloud Shell também permite mapear um Compartilhamento de Arquivos de Armazenamento do Microsoft Azure que está vinculado a uma região específica. O acesso a um compartilhamento de arquivos do Azure permite que você trabalhe com o conteúdo desse compartilhamento por meio do Cloud Shell.

Se você precisar editar scripts hospedados no CloudDrive ou no Compartilhamento de Arquivos, poderá usar o editor do Cloud Shell. Selecione o ícone colchetes no navegador e abra o arquivo que você deseja editar ou use o comando {} e especifique _**code**_ o nome do arquivo; por exemplo:

![image](https://github.com/user-attachments/assets/c3855446-5451-435d-85a7-dc89bc30adc4)

# Ferramentas do Cloud Shell

Se você precisar gerenciar recursos (como contêineres do Docker ou Clusters Kubernetes) ou quiser usar ferramentas de terceiros (como Ansible e Terraform) no Cloud Shell, a sessão do Cloud Shell vem com esses complementos já pré-configurados.

Aqui está uma lista de todos os complementos disponíveis para você em uma sessão do Cloud Shell:

![image](https://github.com/user-attachments/assets/9db3c96f-6c32-4093-853c-c1dff8d40774)
![image](https://github.com/user-attachments/assets/c65bef4a-974c-4d0b-a12a-cae7dea46725)

# Quando você deve usar o Azure Cloud Shell?

Como administrador de TI da Contoso Corporation, você precisa de alternativas para interagir com os recursos do Azure da linha de comando, 
mesmo quando não estiver usando seu dispositivo administrativo padrão.

Você pode usar o Azure Cloud Shell para:

* Abrir uma sessão de linha de comando segura em qualquer dispositivo baseado em navegador.
* Interagir com recursos do Azure sem a necessidade de instalar plug-ins ou complementos em seu dispositivo.
* Persistir arquivos entre sessões para uso posterior.
* Usar o Bash ou o PowerShell, o que preferir para gerenciar recursos do Azure.
* Editar arquivos, como scripts, por meio do editor Cloud Shell.

Você não deve usar o Azure Cloud Shell se:

* Você pretende deixar uma sessão aberta por mais de 20 minutos para scripts ou atividades de execução prolongada. Nesses casos, sua sessão será 
  desconectada sem aviso e o estado atual será perdido.
* Você precisa de permissões de administrador, como o acesso sudo, dentro da CLI do Azure ou do ambiente do PowerShell.
* Você precisa instalar ferramentas que não têm suporte no ambiente de Cloud Shell limitado, mas, em vez disso, exigir um ambiente, como uma VM 
  personalizada ou um contêiner.
* Você precisa de armazenamento de regiões diferentes. Talvez seja necessário fazer backup e sincronizar esse conteúdo, pois apenas uma região pode ter o 
  armazenamento alocado para o Azure Cloud Shell.
* Você precisa abrir várias sessões ao mesmo tempo. O Azure Cloud Shell permite apenas uma instância no momento e não é adequado para trabalho simultâneo 
  em várias assinaturas ou locatários.





















