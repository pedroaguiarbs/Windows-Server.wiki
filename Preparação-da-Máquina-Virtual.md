# Preparação da Máquina Virtual

## **2. Preparação da Máquina Virtual**

### **2.1 Instalação da ISO**

O primeiro passo é a instalação da ISO () do Windows Server 2019. Acesso o site oficial da [Microsoft](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2019) para realizar o download. Eu recomendo que você leia com atenção os detalhes de requisitos mínimos de instalação para que você possa verificar se a sua máquina terá uma boa performance com o sistema operacional. Eu instalei a ISO *inglês (Estados Unidos) de 64 bits*.

---

### **2.2  Criação da Máquina Virtual**

Hoje o mercado conta com diferentes softwares de virtualização, para esse tutorial eu estarei utilizando o *Oracle VM VirtualBox*. Você pode utilizar o software de sua preferência. Porém, sua experiência nesse tutorial será mais direta caso você utilize o mesmo programa que eu.

1. Na tela inicial do Oracle VM VirtualBox, clique em **Novo**.
2. Na janela que será aberta, nomeie sua máquina virtual e escolhe a ISO conforme o endereço onde você instalou o arquivo da ISO anteriormente.
3. Clique em **Next**.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXctzUQqUugi9UYwGP7Rlxf8UH2gmmc6-zQEdC5_MnLGpUB7rlFPoFWTZn_D4FweRZkBCMimSZfokMyigUNNjkUZlts2GEHSIsVlBd4DwQvFxVU7cjwCnvrjJcoglZ_dLayqwHGeo2S1m4AkJ6zZyCwrFIpc?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXctzUQqUugi9UYwGP7Rlxf8UH2gmmc6-zQEdC5_MnLGpUB7rlFPoFWTZn_D4FweRZkBCMimSZfokMyigUNNjkUZlts2GEHSIsVlBd4DwQvFxVU7cjwCnvrjJcoglZ_dLayqwHGeo2S1m4AkJ6zZyCwrFIpc?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Insira o nome de usuário e senha de sua preferência. Como estamos simulando um ambiente empresarial, meu usuário ficou definido como *ADM*.
2. Não utilizamos nenhuma chave de produto.
3. Clique em **Next**.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdTsDZ-4y9dO9WX_midN9ONaVlM67WgolyJcFSQwYg_PlV3c6L2yNDcljNBAv1vbOyNk9DGmrMf5I5UpIGuSQl2vVq3Ve1Yc06SLcbTzB_cqHpx9zRnAx59unq8yhXd3ykdrpgb5Je2y9W0pFnQtwPnwabF?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdTsDZ-4y9dO9WX_midN9ONaVlM67WgolyJcFSQwYg_PlV3c6L2yNDcljNBAv1vbOyNk9DGmrMf5I5UpIGuSQl2vVq3Ve1Yc06SLcbTzB_cqHpx9zRnAx59unq8yhXd3ykdrpgb5Je2y9W0pFnQtwPnwabF?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. A janela a seguir mostra as configurações de performance e armazenamento da VM. Eu utilizei os valores padrões recomendados pelo programa.
2. Clique em **Next**.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf9pvOa9mHnW2IyfwLMCVjsjTcLALxZb4jZNq9O_nRZ6X6izKrfzylbw4RL3PvQPWLopWlGRmOZc4-uggup2t09KAg5xGqjL-H3n_Hboa8WZ42kD13dssPcCWkSY1i5jAKtZvuCnLrJsxvOp6HCC_NMW2HM?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf9pvOa9mHnW2IyfwLMCVjsjTcLALxZb4jZNq9O_nRZ6X6izKrfzylbw4RL3PvQPWLopWlGRmOZc4-uggup2t09KAg5xGqjL-H3n_Hboa8WZ42kD13dssPcCWkSY1i5jAKtZvuCnLrJsxvOp6HCC_NMW2HM?key=pfkJYUhEP7R-pr1DtQe_BQ)

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeJsbUNwpxjOHEQka_BQGKVAwZc0SjvrKXTpufh20urG3lW2zv6yNoJ6SwYzUX6B6DZmHudW_eDY5pWpKrkE5A2R_GYi7eT3ihiB9m6UUAqBP1Cdrkl14nrThuN0TBCUEaeGPLecukiB0ltD-tDGobaLkc?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeJsbUNwpxjOHEQka_BQGKVAwZc0SjvrKXTpufh20urG3lW2zv6yNoJ6SwYzUX6B6DZmHudW_eDY5pWpKrkE5A2R_GYi7eT3ihiB9m6UUAqBP1Cdrkl14nrThuN0TBCUEaeGPLecukiB0ltD-tDGobaLkc?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Aqui está um relatório da sua VM. Clique em **Finalizar**.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdkXRGwMCD0kQVTzawSDyP7_a3HpwxtgMLFJ6hOoI90WSNw5WXCGF544g4cKyVedBD-ur7B6B8lVSEZlyoPcyGMZi0C-C9Uov1y8yc3mV66rVoghlm3SpvCV1dTlUqP4BxOf7xprpBu_UYGu-yDwoXjeO4?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdkXRGwMCD0kQVTzawSDyP7_a3HpwxtgMLFJ6hOoI90WSNw5WXCGF544g4cKyVedBD-ur7B6B8lVSEZlyoPcyGMZi0C-C9Uov1y8yc3mV66rVoghlm3SpvCV1dTlUqP4BxOf7xprpBu_UYGu-yDwoXjeO4?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Antes da inicialização da VM, vamos realizar uma configuração que será importante posteriormente no Servidor. Acesse as Configurações da VM.
2. Mude as configurações de *Conectado a*: para *Placa em modo Bridge*.
3. Clique em **OK**.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXddd3ebJa7agdEElpUq1-m7xDeEx9Jv_BPgIz_OThlBmp6l6y_EtRioHNOvjYOpRuoTklDQpytOhYZ3v34k1CSw4eHFAv36DBL252HBXjWM_aQncCEUhTgPcR6Mlh1lc6Zus0VlGr4caPuV74fKGRSKzkvy?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXddd3ebJa7agdEElpUq1-m7xDeEx9Jv_BPgIz_OThlBmp6l6y_EtRioHNOvjYOpRuoTklDQpytOhYZ3v34k1CSw4eHFAv36DBL252HBXjWM_aQncCEUhTgPcR6Mlh1lc6Zus0VlGr4caPuV74fKGRSKzkvy?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Clique em **Iniciar**.
2. A seguir o Windows Server começará a fazer algumas instalações básicas.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfSJ70g5MyBr79rOCm-ya_GPLjZi1LkOdmMu7zgB9cTdOMsDWA_mygoXH3lJ6_WhO2qv1uP3BTczY-OPUgdmakfO-cxyvUWUUY-exkKNT89vNWP7LHppXaAipFgmpzsw1Tpd21QIeqJhDPlQ4fCTDH5u6wd?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfSJ70g5MyBr79rOCm-ya_GPLjZi1LkOdmMu7zgB9cTdOMsDWA_mygoXH3lJ6_WhO2qv1uP3BTczY-OPUgdmakfO-cxyvUWUUY-exkKNT89vNWP7LHppXaAipFgmpzsw1Tpd21QIeqJhDPlQ4fCTDH5u6wd?key=pfkJYUhEP7R-pr1DtQe_BQ)

[https://lh7-us.googleusercontent.com/docsz/AD_4nXezkwKgwcpYZP3LUO2Vj9CU38QIJvjPM90CgLR11za4hqfIbZ3e723coXPSFhqBqgbM8zOzacAHVkzgcx9X-B_t8Rejhm0svsjtMADMgUdWSOgXo-xp-rG5Vz7qXRA-irb5YrMvUvcCVbtc2ZZ9KQ4yODfC?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXezkwKgwcpYZP3LUO2Vj9CU38QIJvjPM90CgLR11za4hqfIbZ3e723coXPSFhqBqgbM8zOzacAHVkzgcx9X-B_t8Rejhm0svsjtMADMgUdWSOgXo-xp-rG5Vz7qXRA-irb5YrMvUvcCVbtc2ZZ9KQ4yODfC?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Bem vindo a tela inicial do seu Windows Server.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXehXy1mxmCNxzjlAQ355Z4mOYy-_2ETpCCDnJg4phpvRZ2I8hZR9NlK8IJjHdZkwoXYhZqRIIW1NEbvK1dJ8jgyimQ_xUw172lfLu9D3no5AaiZs7LeLLp5yU_3_BhB1Y2CaB_TFUow9KK37AdtfVvZj0o?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXehXy1mxmCNxzjlAQ355Z4mOYy-_2ETpCCDnJg4phpvRZ2I8hZR9NlK8IJjHdZkwoXYhZqRIIW1NEbvK1dJ8jgyimQ_xUw172lfLu9D3no5AaiZs7LeLLp5yU_3_BhB1Y2CaB_TFUow9KK37AdtfVvZj0o?key=pfkJYUhEP7R-pr1DtQe_BQ)

---