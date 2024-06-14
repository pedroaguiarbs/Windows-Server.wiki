## **3. Primeiras Configurações no Windows Server**

Essa é a tela principal do *Server Manager*. Aqui é onde vamos passar boa parte do tempo fazendo as principais configurações do nosso servidor. Vamos começar com algumas configurações importantes antes de instalarmos os serviços do nosso servidor.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcvX06Bev53yTSs4eaj-Om7QjmWWGwCsuqJvyBP0b6tKFN0tgsP5UGhUnuue5c-2iLhXoeuBJu-iE03K9OjGOMU0sfmOfHF0eb56T3jTsN6gnmVsR-Gat5e43fYQdVJCG3fGkUz1rIsp8IyfDED1sVC6MaL?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcvX06Bev53yTSs4eaj-Om7QjmWWGwCsuqJvyBP0b6tKFN0tgsP5UGhUnuue5c-2iLhXoeuBJu-iE03K9OjGOMU0sfmOfHF0eb56T3jTsN6gnmVsR-Gat5e43fYQdVJCG3fGkUz1rIsp8IyfDED1sVC6MaL?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **3.1 Nome do servidor**

1. Inicie o Gerenciador do Servidor (Server Manager) e vá para o menu **Local Server**.
2. Clique no nome do computador. Isso abrirá uma janela para configurar as propriedades do sistema.
3. Insira uma descrição para o computador.
4. Clique em **Change**. Isso abrirá outra janela para modificar o nome do computador.
5. Digite o novo nome do computador.
6. Clique em **OK** e depois em **Apply** para confirmar as alterações. O sistema solicitará um reinício; clique em **Restart** para concluir o processo.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXftO1ZNuj9qfwhapwSQMpbKfk5sT1m2xtP_07UaMcXYV8ZjnRruaMIqyIcFGKslO2wjDGXOm9RBBLSUPNSOtl_a0aWiKmlgyGia2k_Juf9-CasXq1zTU-th4iS5OK5D5dCu6OII9uzSFBpIQh4O2-YYtNIc?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXftO1ZNuj9qfwhapwSQMpbKfk5sT1m2xtP_07UaMcXYV8ZjnRruaMIqyIcFGKslO2wjDGXOm9RBBLSUPNSOtl_a0aWiKmlgyGia2k_Juf9-CasXq1zTU-th4iS5OK5D5dCu6OII9uzSFBpIQh4O2-YYtNIc?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **3.2 Atualizar servidor**

1. Abra o menu Iniciar clicando no ícone do Windows no canto inferior esquerdo da tela ou pressionando a tecla do logotipo do Windows no teclado. No menu Iniciar, selecione **Configurações** para abrir o aplicativo Configurações do Windows.
2. Nas Configurações, role para baixo e clique em **Atualização e Segurança**.
3. Na seção **Atualização e Segurança**, clique na opção **Windows Update** no painel esquerdo.
4. No painel direito, você verá informações sobre as atualizações disponíveis e o status do seu sistema em relação às atualizações. Clique em **Verificar se há atualizações** para iniciar manualmente a verificação de novas atualizações.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf3GjA8iDjOuAB9FXYN0IUAGk1aMhQ6BH0LYEjaABI6MQSvfp5LbqLHvCFc1wgKAJAwN5N_nhfUYz9GC_l-n1MMm14GaTldrwZLc9cUE3VCv1KxstSVPGGXL0A5sq5STey3rP3ah4toSY4KsDmgtQYxeb3Z?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf3GjA8iDjOuAB9FXYN0IUAGk1aMhQ6BH0LYEjaABI6MQSvfp5LbqLHvCFc1wgKAJAwN5N_nhfUYz9GC_l-n1MMm14GaTldrwZLc9cUE3VCv1KxstSVPGGXL0A5sq5STey3rP3ah4toSY4KsDmgtQYxeb3Z?key=pfkJYUhEP7R-pr1DtQe_BQ)

5. O Windows Server 2019 começará a procurar por atualizações disponíveis. Se houver atualizações pendentes, você verá uma lista delas.

6. Para baixar e instalar as atualizações, clique em **Baixar** ou **Baixar e instalar**, dependendo das opções disponíveis para cada atualização listada.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf1ydQ5afCHUun76cknnJH93qtkBqjyl9K4x2_yy4DEwVkkAO5Pzke1swBgbu5EQ4S4CajLcPJisQvwSZ8mA0heAxpoqyUj-payhS30UiK3HJIyrUjfiVJUYn2CkUwqxyFxIMUZNtUMeJaVc-VfZ_VH9nvJ?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf1ydQ5afCHUun76cknnJH93qtkBqjyl9K4x2_yy4DEwVkkAO5Pzke1swBgbu5EQ4S4CajLcPJisQvwSZ8mA0heAxpoqyUj-payhS30UiK3HJIyrUjfiVJUYn2CkUwqxyFxIMUZNtUMeJaVc-VfZ_VH9nvJ?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **3.3 Configurações de IP**

1. No Gerenciador de Servidores, clique em **Local Server** no painel à esquerda.
2. Na janela **Network Connections** (Conexões de Rede) que se abre, clique com o botão direito na interface de rede desejada e selecione **Properties** (Propriedades).
3. Na janela de Propriedades da Conexão de Rede, selecione **Internet Protocol Version 4 (TCP/IPv4)** e clique em **Properties** (Propriedades).
4. Na janela **Internet Protocol Version 4 (TCP/IPv4) Properties** (Propriedades do Protocolo de Internet Versão 4 (TCP/IPv4)), selecione a opção **Use the following IP address** (Usar o seguinte endereço IP).
5. Insira o endereço IP desejado, a máscara de sub-rede e o gateway padrão.
6. Clique em **OK**.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfd0yZG7LnD0A7EppkOhsYK67emRi6y-8kijnk3oYvUGpb8pGpqNdrha0aNQScpdfrnXwiv4SiUxn8iarg6dVVZljVaVvEn38jRjyK9kl6hpv-pkdDfQC4ekquzuMqQtvw0vHe_pSIR5sFCNy-MGuy9_IBY?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfd0yZG7LnD0A7EppkOhsYK67emRi6y-8kijnk3oYvUGpb8pGpqNdrha0aNQScpdfrnXwiv4SiUxn8iarg6dVVZljVaVvEn38jRjyK9kl6hpv-pkdDfQC4ekquzuMqQtvw0vHe_pSIR5sFCNy-MGuy9_IBY?key=pfkJYUhEP7R-pr1DtQe_BQ)

---