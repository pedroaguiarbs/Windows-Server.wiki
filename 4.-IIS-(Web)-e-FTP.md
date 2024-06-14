

## **4. IIS (Web) e FTP**

O IIS é um servidor web desenvolvido pela Microsoft para hospedar e fornecer páginas web e outros conteúdos na internet ou em uma intranet. Ele suporta vários protocolos, incluindo HTTP, HTTPS, FTP, FTPS, SMTP e NNTP. O FTP é um protocolo de rede utilizado para transferir arquivos entre um cliente e um servidor na internet ou em uma rede privada. É um dos métodos mais antigos e populares para enviar e receber arquivos.

### **4.1  Instalando os serviços IIS e FTP**.

1. No dashboard no Server Manager, clique em **Manage** seguido de Add Roles and Features.
2. Na aba Before you Begin, clique em Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf3cR4jebR_Nv6pRoI9mRDCDqid24KlvV66Trkdtdq9t5psmaMXh_nvVcDdUB4QtSJUg0xNB-pgMUEzaBY573_WVX3_RRd12LT9Clh9omNW9lmr77fX3W8ABdxhnEUmXYusob9rnCQCIC7etgsyNMUiP1I9?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf3cR4jebR_Nv6pRoI9mRDCDqid24KlvV66Trkdtdq9t5psmaMXh_nvVcDdUB4QtSJUg0xNB-pgMUEzaBY573_WVX3_RRd12LT9Clh9omNW9lmr77fX3W8ABdxhnEUmXYusob9rnCQCIC7etgsyNMUiP1I9?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Em Installation Type, deixe selecionada a opção Role based of feature-based installations.
2. Clique em Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXe_sUOkshpllsJ5-6RyLwGgsQWGCnKCZJA8NCblftHpGIXmq6b2KsaIVmdZTAwdmnSt1770euVbNB_qN5_C_vdGpLG3MTcuTs4T27m60uPhAi324hZvxRgo-Xaf0XpdoSYar64QLn-cnPpiOasuDYbbui_C?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXe_sUOkshpllsJ5-6RyLwGgsQWGCnKCZJA8NCblftHpGIXmq6b2KsaIVmdZTAwdmnSt1770euVbNB_qN5_C_vdGpLG3MTcuTs4T27m60uPhAi324hZvxRgo-Xaf0XpdoSYar64QLn-cnPpiOasuDYbbui_C?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Em Server Selection, deixe selecionada a opção select a server from the server pool. No meu caso, pedro-server.
2. Clique em Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXed0k5Wf1s_KqLmCTB0Fo-ujd5ParTA_d2j0rg98rEfoedwuUBF330Qg3FL82Jh9u2_thpJfLfxqYBUqBCrvNiYoDMdD8risxj5mGo8S0DL74udhS-l2VyT0Bat1u5_RxXu6i8sfwq7P7olcP5Tzb8cKvg?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXed0k5Wf1s_KqLmCTB0Fo-ujd5ParTA_d2j0rg98rEfoedwuUBF330Qg3FL82Jh9u2_thpJfLfxqYBUqBCrvNiYoDMdD8risxj5mGo8S0DL74udhS-l2VyT0Bat1u5_RxXu6i8sfwq7P7olcP5Tzb8cKvg?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Em Server Roles, selecione Web Server (IIS). Ao fazer isso, ele mostrará uma janela com a lista de funções que vem junto ao serviço selecionado.
2. Clique em Add Features.
3. Clique em Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf62BcoBCCAR9gsBLb-xPmyM9hQ_QfDh84EVunFzylH6NWIvY3uQ_1hNtmurESITR0dou_ppua7wnguWreD6eRwPapwM5Sj5qQa4F5s4-ncbrqssO0QWPHzevoHFD_gkcBnJEdneoiVCt2OiUSZbd7M_nZK?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf62BcoBCCAR9gsBLb-xPmyM9hQ_QfDh84EVunFzylH6NWIvY3uQ_1hNtmurESITR0dou_ppua7wnguWreD6eRwPapwM5Sj5qQa4F5s4-ncbrqssO0QWPHzevoHFD_gkcBnJEdneoiVCt2OiUSZbd7M_nZK?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Em Role services, marque os seguintes serviços:
- Web Server
    - Common HTTP Features
        - HTTP Redirection
- Health and Diagnostics
    - Todos os serviços
- Performance
    - Dynamic Content Compression
- Security
    - Basic Authentication
    - IP and Domain Restrictions
    - URL Authorization
    - Windows Authentication
- FTP Server
    - FTP Service
    - FTP Extensibility
- Management Tools
    - IIS Management Console
1. Clique em Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeihV7XPj3_Oo8r6yxgxmuLd0fw-Jj_KLNlgSFcSRMoa5ZSqIq13rH5-24OJfh_3MIqFh2T-a8uLLizSJBiqHXNZCgnErAVaiqdhJXBQeVvA7UBqu9FAl1OSrwwY949UuFqoHoClwVnMeXlk61l4rWyNCAR?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeihV7XPj3_Oo8r6yxgxmuLd0fw-Jj_KLNlgSFcSRMoa5ZSqIq13rH5-24OJfh_3MIqFh2T-a8uLLizSJBiqHXNZCgnErAVaiqdhJXBQeVvA7UBqu9FAl1OSrwwY949UuFqoHoClwVnMeXlk61l4rWyNCAR?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Na aba Confirmation, mostrará o relatório dos serviços escolhidos. Confira e, se tiver tudo certo, clique em Install.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdtSu1ngmGeAWWIGXNW3jEO_59ov9YGBzjUXSB0_QPZJ1c8gPf61LNchFQg2prlxGsx8iL_BEUPW6VusoaXhZNeS0JpJAWzRlvNoIS1IBB3iA6WY-B4Vi3JjhcsUmSowGE3mk_e_dH2Q_BFWOScankhAfSi?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdtSu1ngmGeAWWIGXNW3jEO_59ov9YGBzjUXSB0_QPZJ1c8gPf61LNchFQg2prlxGsx8iL_BEUPW6VusoaXhZNeS0JpJAWzRlvNoIS1IBB3iA6WY-B4Vi3JjhcsUmSowGE3mk_e_dH2Q_BFWOScankhAfSi?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. A instalação começará imediatamente. Espere o download e ao final, clique em Close.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfHJRWU5OJA-1KQ9FdIbgJrSJU8njQgmjmgjH5Y2BrifIcaKEexcT7_wMlDt2ff869Csa_alcRgYPCVJbEwGL-QdzLgWtTqDqpanzpRjeSp4vYv4UvcmxBEcVSSZxRA8mhHJLCNEEC5Ow2RgAbyTJlqZKMp?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfHJRWU5OJA-1KQ9FdIbgJrSJU8njQgmjmgjH5Y2BrifIcaKEexcT7_wMlDt2ff869Csa_alcRgYPCVJbEwGL-QdzLgWtTqDqpanzpRjeSp4vYv4UvcmxBEcVSSZxRA8mhHJLCNEEC5Ow2RgAbyTJlqZKMp?key=pfkJYUhEP7R-pr1DtQe_BQ)

Após isso, o IIS é adicionado ao dashboard.

Caso você queira testar a instalação, acesse o navegador e digite o endereço: ([http://127.0.0.1/](http://127.0.0.1/)). O resultado esperado é o site abaixo.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeLXYoTQ2C2yU_EDjBj9zGPItG-LPhjHJFLOAoMOTVUE8LfMph994NEqFPUY_2ohE95FiNgvVYQUEhRGq6WXp8-G3vtmeGmW38CtCMDHoHh-CFH1FumO7xJfbwI1s1HKrb5GImGdBWWI5wRIP6LNcjkEeDn?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeLXYoTQ2C2yU_EDjBj9zGPItG-LPhjHJFLOAoMOTVUE8LfMph994NEqFPUY_2ohE95FiNgvVYQUEhRGq6WXp8-G3vtmeGmW38CtCMDHoHh-CFH1FumO7xJfbwI1s1HKrb5GImGdBWWI5wRIP6LNcjkEeDn?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **4.2 Adicionando um Novo Site**

1. Digite "IIS" no menu iniciar do Windows e selecione "Gerenciador do Internet Information Services (IIS)" nos resultados da pesquisa.
2. No painel "Conexões" à esquerda, expanda o nó do seu servidor para exibir as opções disponíveis.
3. Clique com o botão direito em "Sites" no painel "Conexões" e selecione "Adicionar Site".
4. Na janela Add New Site, preencha as informações necessárias para o site. No meu caso, criei conforme o print abaixo.
5. Clique em OK.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeMHRT0bvOmYHkT7bRI0zSUNyqeDe8c-QsfHOywdGZqQzZgCEohxRyXFkGzxKDWvd8W4zH6RzGB6FuE8aEv4_wjcf5pZyekKR4rmzwoHjqhazkQXpemxe22d6W9egadZHu2ipu4dEDUvuaaZEyI17n2C7Iv?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeMHRT0bvOmYHkT7bRI0zSUNyqeDe8c-QsfHOywdGZqQzZgCEohxRyXFkGzxKDWvd8W4zH6RzGB6FuE8aEv4_wjcf5pZyekKR4rmzwoHjqhazkQXpemxe22d6W9egadZHu2ipu4dEDUvuaaZEyI17n2C7Iv?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Em File Type, selecione a opção Port
2. Clique em Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdpAAuPMz5EYgX1vGD1RJt7XrZWOvwDDPC1wSbh_ipk0EM9inu_l2JhCIRq1PREVI698HgAsa3ceBvf1Zkcvy4ES-2XvxiiBPGRocXZ4wclSkWvwR1l0Z_yC4WZe2lm6uNYYPiB1f3qviPmkEirQ8l7UfY?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdpAAuPMz5EYgX1vGD1RJt7XrZWOvwDDPC1wSbh_ipk0EM9inu_l2JhCIRq1PREVI698HgAsa3ceBvf1Zkcvy4ES-2XvxiiBPGRocXZ4wclSkWvwR1l0Z_yC4WZe2lm6uNYYPiB1f3qviPmkEirQ8l7UfY?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione TCP.
2. Selecione Specific Local Ports e preencha com a porta 8080.
3. Clique em Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdiD4fGWpR3aZjMPAKPcwfc-RNCQjl9pnySmRo_CWhJ_2lZa0o-MsUcZb1UfhBaJhPV3Yg5x4KuLRs2Y8W36AmWftGDisjVebn-d7R9TpH1SeRJ-lCfwmk0_mzCquHNDq7Rx0V-AuBM52pDPINCX63bzQ8J?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdiD4fGWpR3aZjMPAKPcwfc-RNCQjl9pnySmRo_CWhJ_2lZa0o-MsUcZb1UfhBaJhPV3Yg5x4KuLRs2Y8W36AmWftGDisjVebn-d7R9TpH1SeRJ-lCfwmk0_mzCquHNDq7Rx0V-AuBM52pDPINCX63bzQ8J?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione todas as opções abaixo.
2. Next

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcouVQz8mVqMP0HeseSbJHofB6atDPg1G_56UV5fn_LsMaPg8BLOuKzt_u4RHc6EyneGOR60dIjDgJNdWPEY-d8CY9EaOaEUJf4PsLmjodXbXzOwehf14nRpYHJ1f0deYUFqnYnkHAYD2EfEiLprE126BGK?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcouVQz8mVqMP0HeseSbJHofB6atDPg1G_56UV5fn_LsMaPg8BLOuKzt_u4RHc6EyneGOR60dIjDgJNdWPEY-d8CY9EaOaEUJf4PsLmjodXbXzOwehf14nRpYHJ1f0deYUFqnYnkHAYD2EfEiLprE126BGK?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Nomeie conforme a sua preferência. Eu coloquei web_teste.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXd6SBiB9kwSJPlSzQaDWJLMWvmh58IlSsVu3c66hGffIVynLlA0zeHS8POA9VIKb0uqUH0CU_m3gtvOeRt9exKTNIpVIXfjR9qbarufqBAlQ-7GkxcMwrAyNMVriTbC-T3O9vQJpWfo4-e5NhSXdTNvhICY?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXd6SBiB9kwSJPlSzQaDWJLMWvmh58IlSsVu3c66hGffIVynLlA0zeHS8POA9VIKb0uqUH0CU_m3gtvOeRt9exKTNIpVIXfjR9qbarufqBAlQ-7GkxcMwrAyNMVriTbC-T3O9vQJpWfo4-e5NhSXdTNvhICY?key=pfkJYUhEP7R-pr1DtQe_BQ)

O site foi adicionado ao serviço IIS. Para testar, basta acessar o navegador e colocar o endereço: ([http://localhost/8080/](http://localhost/8080/)). Esse foi o meu resultado. Lembrando que esse site em questão, foi um simples documento HTML criado para validar a funcionalidade do IIS.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXc28cAPwKT2AkqaITku9BbomqEZhZOI3Sxrjg-vOAe1usmO9yOw75MFpajJ8SqwYpxGv9pt-2Iw6CYwwaYQqpCL0KkkedM6I6FgOZrDzsdncvzmXjAJg4vAf8lb3YqUBHWydihcj8vKFw3dGR6K0N9sguCq?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXc28cAPwKT2AkqaITku9BbomqEZhZOI3Sxrjg-vOAe1usmO9yOw75MFpajJ8SqwYpxGv9pt-2Iw6CYwwaYQqpCL0KkkedM6I6FgOZrDzsdncvzmXjAJg4vAf8lb3YqUBHWydihcj8vKFw3dGR6K0N9sguCq?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **4.3 Configurando Restrições de IP e Domínio no IIS**

O IIS oferece Restrições de Endereço IP e de Domínio como medidas de segurança para que administradores controlem o acesso aos sites e aplicativos web hospedados. Essas configurações permitem a liberação ou bloqueio de solicitações de acesso com base em endereços IP específicos, intervalos de IP ou nomes de domínio.

1. Seleciona a opção IP Address and Domain Restrictions.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfhF_yovQ1UoDbxP9mWkO6tcOYPceFb87rMb6tfOpDun9kavcjbw4VuMTeKiC6cUdJStmo-BZOxKitJ7zF84UHXIjwadtW4-3nzZxdcbna_CTWbKKcp1mE_pPnafIAMlChGyQGaQcwXhkM6urztAgjrza3_?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfhF_yovQ1UoDbxP9mWkO6tcOYPceFb87rMb6tfOpDun9kavcjbw4VuMTeKiC6cUdJStmo-BZOxKitJ7zF84UHXIjwadtW4-3nzZxdcbna_CTWbKKcp1mE_pPnafIAMlChGyQGaQcwXhkM6urztAgjrza3_?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Clique em Add Allow Entry e insira a faixa de IP que você configurou anteriormente na rede local.
2. Clique em Add Deny Entry e insira a faixa de IP que você deseja bloquear o acesso ao Servidor Web. Para exemplificar, eu bloqueei o endereço (0.0.0.0). Isso faz com que outras máquinas não acessem o Servidor Web.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdc_0Tb482C6UUxgzJiVGGMq_V0ASev7Sm9d8SWKsd1d95IDlJYrKM605m8a3if_Onop66oh37FTtg_MLaEg2X98HELGlC_eayeJNH35mj44c6fsxDIui1KrzOjMVPKTeCxZ2AHSzcWSeF54BuT48Bm4zOQ?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdc_0Tb482C6UUxgzJiVGGMq_V0ASev7Sm9d8SWKsd1d95IDlJYrKM605m8a3if_Onop66oh37FTtg_MLaEg2X98HELGlC_eayeJNH35mj44c6fsxDIui1KrzOjMVPKTeCxZ2AHSzcWSeF54BuT48Bm4zOQ?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **4.4 Configurando FTP**

1. No IIS Manager, clique em Sites com o botão direito do mouse e selecione a opção Add FTP Site.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeurefwT5CREIpo0jeONklXWJ-7KkYQpRWgU4zTlQhx6FJIe5gJVCub8U9YE7hjS3ROds27wLJXxt45O9B2jmZXeXnNR96NuQCMQ19KckSFks1B30fbIcdq6lJ-julXR2gjaHICx_7r0KOZmWmrmFj0NrZX?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeurefwT5CREIpo0jeONklXWJ-7KkYQpRWgU4zTlQhx6FJIe5gJVCub8U9YE7hjS3ROds27wLJXxt45O9B2jmZXeXnNR96NuQCMQ19KckSFks1B30fbIcdq6lJ-julXR2gjaHICx_7r0KOZmWmrmFj0NrZX?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Preencha as informações conforme a sua preferência.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcf9Yvkac8lP8HHiuwe_s0u6XuVeK4PhBAMQnjriHbL3Cz7D2Az1Xf7-XVaSDtalJgMMkzBhV7Sez2jXFcLP3H2uPIwZCw_o6a-fe2azPY9DjiNaHovR9Hlh2w7jCuKReZlYOdA2KEiDQK-sK0TzpL7YrAE?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcf9Yvkac8lP8HHiuwe_s0u6XuVeK4PhBAMQnjriHbL3Cz7D2Az1Xf7-XVaSDtalJgMMkzBhV7Sez2jXFcLP3H2uPIwZCw_o6a-fe2azPY9DjiNaHovR9Hlh2w7jCuKReZlYOdA2KEiDQK-sK0TzpL7YrAE?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Marque as opções Start FTP site automatically e No SSL.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf3lRr5hCUqZeWnWRLGqGj1s71yjjYoR2KMaPrWL6tXqauwHqh3rM8vWhaBmRkhMKSms7Y6CR9wecTzDSEOYqCxEx-bhVnyBCgbhx-0LOFt6Lm9ir4_4peDpk8QOQSllzAWO3O_y2x_xspz901WFDY_tMOQ?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf3lRr5hCUqZeWnWRLGqGj1s71yjjYoR2KMaPrWL6tXqauwHqh3rM8vWhaBmRkhMKSms7Y6CR9wecTzDSEOYqCxEx-bhVnyBCgbhx-0LOFt6Lm9ir4_4peDpk8QOQSllzAWO3O_y2x_xspz901WFDY_tMOQ?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione as opções: Anonymous, Basic, All users, read e write.
2. Finish.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfqhl1UgdAg8o1xn7zy_IJeMS6PyIsCK4zQPhpJ9rUIvpZpCEcm4aeGw51pxx1_Q48KHPVHn-fJyzJPK2hZT6zWroTQEVijcndTkeeRPqh0rRE4aUM4__BLktNOFjwLrA_Xg4BTudmNv3Y-owl3H_DgC20?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfqhl1UgdAg8o1xn7zy_IJeMS6PyIsCK4zQPhpJ9rUIvpZpCEcm4aeGw51pxx1_Q48KHPVHn-fJyzJPK2hZT6zWroTQEVijcndTkeeRPqh0rRE4aUM4__BLktNOFjwLrA_Xg4BTudmNv3Y-owl3H_DgC20?key=pfkJYUhEP7R-pr1DtQe_BQ)

Para validar o funcionamento, adicionei um arquivo HTML na pasta FTP. Em seguida, é só acessar o explorador de arquivos do Windows e digitar o endereço (127.0.0.1). Se funcionar, ele vai ser direcionado para a pasta FTP e mostrará o seu conteúdo.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdD9EVnCvcvL1QFreCs2QV-3eCHpOAbAFHHli1pzgli7HvQoB-yrvXSA_XA4PZ1OPQfuEiC50b6OMawIuo9W-Y0g-amo9fvyBm4Razi1Pw3Mnxr4t60HyTYeyx7mQO8F6T77rfs_FMc1F2hkiD8V4Bxt8r0?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdD9EVnCvcvL1QFreCs2QV-3eCHpOAbAFHHli1pzgli7HvQoB-yrvXSA_XA4PZ1OPQfuEiC50b6OMawIuo9W-Y0g-amo9fvyBm4Razi1Pw3Mnxr4t60HyTYeyx7mQO8F6T77rfs_FMc1F2hkiD8V4Bxt8r0?key=pfkJYUhEP7R-pr1DtQe_BQ)

---