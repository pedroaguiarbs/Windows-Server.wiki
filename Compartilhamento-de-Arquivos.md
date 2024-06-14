

## **5. Compartilhamento de Arquivos**

O serviço de compartilhamento de arquivos do Windows Server 2019 é crucial para empresas e organizações gerenciarem dados de forma eficiente e segura. Ele utiliza o protocolo SMB (Server Message Block), permitindo que usuários em rede acessem arquivos e pastas armazenados no servidor. Com o Windows Server 2019, administradores podem configurar permissões detalhadas, controlar o acesso e assegurar a segurança dos dados compartilhados.

### **5.1 Instalação**

1. No Server Manager, clique em Manage, em seguida Add Roles and Features. Durante a instalação desses e dos demais serviços do trabalho, esse momento de instalação é semelhante até a página Server Roles. Então basta um Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfmeO-689uazHtKCuyYRwcDyaL5EgA6n3lHq1F4XY4BZmZMAX7UXpA5fRyskAgVedSUYo2M3mxUv4vIrYl1wn7Q3Jz7-TPdwDuhImJbgQV_YfC_B7i6H3A65JNLcgyNK4CuhjIuNezDw58VDeNJaadYjv8?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfmeO-689uazHtKCuyYRwcDyaL5EgA6n3lHq1F4XY4BZmZMAX7UXpA5fRyskAgVedSUYo2M3mxUv4vIrYl1wn7Q3Jz7-TPdwDuhImJbgQV_YfC_B7i6H3A65JNLcgyNK4CuhjIuNezDw58VDeNJaadYjv8?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Nesta etapa, selecione os serviços abaixo conforme o meu modelo.
2. Next

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdviQTHxuT9y9wJCCIRV28NfjtppWL2PQeLfKhNCQNEyIBiB4DOPXQShfGgUAKwMQonrquGBNDZcwV5uUWC19ZbIeKXLbK2_WKJFgs2lKpDdW-dVMQFcE6z4AND-wO5aXdXYrA55h3N67zQsGxifm6rFHA?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdviQTHxuT9y9wJCCIRV28NfjtppWL2PQeLfKhNCQNEyIBiB4DOPXQShfGgUAKwMQonrquGBNDZcwV5uUWC19ZbIeKXLbK2_WKJFgs2lKpDdW-dVMQFcE6z4AND-wO5aXdXYrA55h3N67zQsGxifm6rFHA?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. O relatório dos serviços será mostrado, clique em Install e espere o download.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXd_8SsG-YAeBdmXqebUT5S_aboFnKNn0mSTQ5zBn9BdwjZPHE27gjIR8qg8gwHaP_z1MQcVlMzSMbPQf_zHndYb0OcATFO_axtLMcSKJJz7A09KHjhspHnkVl60PCIdcR3Gw8fPCxcZQfjPWvSdnwp6Bw?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXd_8SsG-YAeBdmXqebUT5S_aboFnKNn0mSTQ5zBn9BdwjZPHE27gjIR8qg8gwHaP_z1MQcVlMzSMbPQf_zHndYb0OcATFO_axtLMcSKJJz7A09KHjhspHnkVl60PCIdcR3Gw8fPCxcZQfjPWvSdnwp6Bw?key=pfkJYUhEP7R-pr1DtQe_BQ)

Após a instalação, na dashboard será possível encontrar o File and Storage Services e o File Server Resource Manager em Tools.

---

### **5.2 Configurando restrição de arquivos executáveis**

1. Em Tools, clique em File Server Resource Manager.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdPtmeN69YDRT_U8teZiZR_U8dQ_2lhUVGKSgeWw6WP4kqQJZ5Kvh6S9iV5WQOoMp-B6kl3epYGIuJWA9qm1fQYXX7OUGkGR8TpOL_RtGtbzRRMvKLrqK8WXMRUTjHuExGQKe6b5OeGaEQf4YydycZ1WyeQ?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdPtmeN69YDRT_U8teZiZR_U8dQ_2lhUVGKSgeWw6WP4kqQJZ5Kvh6S9iV5WQOoMp-B6kl3epYGIuJWA9qm1fQYXX7OUGkGR8TpOL_RtGtbzRRMvKLrqK8WXMRUTjHuExGQKe6b5OeGaEQf4YydycZ1WyeQ?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Siga o caminho: File Screening Management > File Screen Templates.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcKEg-M0fcpJ2_Hb1sDGhvhE9cws9wlFlQH-pGmlkePpS6ZDOD0vOfptREMe0urZ98t5DTVzWc97MSr20HnP3Xja5fs2uiepQdEndWY9mM6tZdhUIIp80zkZw45hvhVa2kdTrHVppA49g6HbLzWtKgmeTLV?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcKEg-M0fcpJ2_Hb1sDGhvhE9cws9wlFlQH-pGmlkePpS6ZDOD0vOfptREMe0urZ98t5DTVzWc97MSr20HnP3Xja5fs2uiepQdEndWY9mM6tZdhUIIp80zkZw45hvhVa2kdTrHVppA49g6HbLzWtKgmeTLV?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione a opção Active screening. Em file groups selecione Executable Files.
2. Clique em Edit.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcOogWPPfWdQrv9yAFK25WpLzIyDtsdNNXt1xZHo6CjyQ7lLxGrdXY07HBRq3Ql3chQe1DT-VPSzZPx4-e40lvda9_7kRLTcX5--Mu5STG2vh6H3mxiNRdWgCfAG9PlvIoPUwi5po6HTMwzcKhiVvlfv_3S?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcOogWPPfWdQrv9yAFK25WpLzIyDtsdNNXt1xZHo6CjyQ7lLxGrdXY07HBRq3Ql3chQe1DT-VPSzZPx4-e40lvda9_7kRLTcX5--Mu5STG2vh6H3mxiNRdWgCfAG9PlvIoPUwi5po6HTMwzcKhiVvlfv_3S?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. No campo Files to Include, escolha a extensão que você deseja bloquear e clique em Add.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcfU2nTED5z_Qd94i-8LMaxBDxZrR6lsd74JB6cniTC2nGyABbmDeSqmlHTvBa4OI-6FmJrm9ZQwGkalQH_AUojlp9QrgTV_Q5hWcd-5Xi3fZ6O9mycIxavKnAlzJaJIRdNbTAnOGw3Ol_eb3BSZmovtUwX?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcfU2nTED5z_Qd94i-8LMaxBDxZrR6lsd74JB6cniTC2nGyABbmDeSqmlHTvBa4OI-6FmJrm9ZQwGkalQH_AUojlp9QrgTV_Q5hWcd-5Xi3fZ6O9mycIxavKnAlzJaJIRdNbTAnOGw3Ol_eb3BSZmovtUwX?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione a opção Apply template to all denied file screens.
2. Clique em OK.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXd1VTxVxx2s_bUxMCR9j4wJgC5Q_jbyjwEs1wE9hb9xe8Mg2siR50D11rEA5R5znrs6uH-P8PChBRFa-0mvb6LbBHMYixb92PTFVmcSXJEfYq_aW3-cSqH5oFwJlDdee0Fro_MAGMslaGkowxm7tB7N_CuK?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXd1VTxVxx2s_bUxMCR9j4wJgC5Q_jbyjwEs1wE9hb9xe8Mg2siR50D11rEA5R5znrs6uH-P8PChBRFa-0mvb6LbBHMYixb92PTFVmcSXJEfYq_aW3-cSqH5oFwJlDdee0Fro_MAGMslaGkowxm7tB7N_CuK?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **5.3 Pasta Compartilhada**

1. Na Dashboard, selecione File and Storage Services e em seguida Shares.
2. Seleciona a opção To create a file share, start the new Share Wizard.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcmfHPYLUU3rebUFGIJrNx5CTDAeGoMo49ruqxwoLeIdhx1r8CBp-4ZG_oAn7f3-HAHTHCZ2mcgZY4BbH59Pv8s5FsCX-wWW-QO4nBI7MY1xPbRwc29oEA6wj9up4xX5J15r5Dl-mG7rc-Il2cG1ce3Ozss?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcmfHPYLUU3rebUFGIJrNx5CTDAeGoMo49ruqxwoLeIdhx1r8CBp-4ZG_oAn7f3-HAHTHCZ2mcgZY4BbH59Pv8s5FsCX-wWW-QO4nBI7MY1xPbRwc29oEA6wj9up4xX5J15r5Dl-mG7rc-Il2cG1ce3Ozss?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. SMB Share - Advanced
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcRKZDES0WSnltsou_mEY-R3Aiyvib_Jmtd5dNzucFjGRObipewG3DiT24VK93xDFJeISoTbByqpTVZvbj1jYEMuBb2Rd8DR3sS_TE0RqcVK9MH2R2RNHncfynZRgTH4uxyXgXS7vDEdNbE5UBn5usaYGk?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcRKZDES0WSnltsou_mEY-R3Aiyvib_Jmtd5dNzucFjGRObipewG3DiT24VK93xDFJeISoTbByqpTVZvbj1jYEMuBb2Rd8DR3sS_TE0RqcVK9MH2R2RNHncfynZRgTH4uxyXgXS7vDEdNbE5UBn5usaYGk?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Crie a pasta Share no diretório (C:) e selecione a pasta share.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeU46dl_SIJlq9Pz1ouPv7fDLOpsXReIcuYh1pWp7d7NW_9OtTM_IGwbOgnK95Xlewbwr42qgjy06ZzOTJi5aHXguX-Dv9VoPyda6PJNUQor2SgIofvksxPQY4MdCExx0Cv6QR0FF__0waB4hV0VeYQB0A?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeU46dl_SIJlq9Pz1ouPv7fDLOpsXReIcuYh1pWp7d7NW_9OtTM_IGwbOgnK95Xlewbwr42qgjy06ZzOTJi5aHXguX-Dv9VoPyda6PJNUQor2SgIofvksxPQY4MdCExx0Cv6QR0FF__0waB4hV0VeYQB0A?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Defina o nome conforme a sua preferência.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeiEB3DtB7KCRe3CPtl5CIR16vutOLuJywjrvfMNfPxwrZdk8k4TUY1oM0zA3tPym1nxECXWpaSRplEkIAfuXo3ZYF5yvdEp9ufEgqFav9Cjd4SJlmrZUrVpC9nTJixZECxkyDf5HvIwBWrPEFz_vS7auWG?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeiEB3DtB7KCRe3CPtl5CIR16vutOLuJywjrvfMNfPxwrZdk8k4TUY1oM0zA3tPym1nxECXWpaSRplEkIAfuXo3ZYF5yvdEp9ufEgqFav9Cjd4SJlmrZUrVpC9nTJixZECxkyDf5HvIwBWrPEFz_vS7auWG?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione a segunda e terceira das opções a seguir.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXek_hqkZ1kPwsCvN16GrjV4O48EtBXEWleUjPBRcUWHU4k_njUhsIYw5lM8cIsfUZFsHzbHFRL2UYc3DPk74zXhpZo0sn_HqxfkVuBc9KaBrgtSnYcvw-8j-SSjlh1L_B5BeRHCGMClBOQX6o2OfTk99m4f?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXek_hqkZ1kPwsCvN16GrjV4O48EtBXEWleUjPBRcUWHU4k_njUhsIYw5lM8cIsfUZFsHzbHFRL2UYc3DPk74zXhpZo0sn_HqxfkVuBc9KaBrgtSnYcvw-8j-SSjlh1L_B5BeRHCGMClBOQX6o2OfTk99m4f?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Clique em Customize permissions.
2. Clique em Disable inheritance.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdt6jS15mzFQZdA24H0OfrEQr0cL82M4Lc1Sn_zIDwhif2JsKMM1L5p6UubtncH-dLBQ00cAMzuadPU_or_S39JLKyz96drrAq7NlYBDo557cwMry6XqSNWgQKJw5dfeLclyzgwTrNSANunIZMbu7nNB_sv?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdt6jS15mzFQZdA24H0OfrEQr0cL82M4Lc1Sn_zIDwhif2JsKMM1L5p6UubtncH-dLBQ00cAMzuadPU_or_S39JLKyz96drrAq7NlYBDo557cwMry6XqSNWgQKJw5dfeLclyzgwTrNSANunIZMbu7nNB_sv?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione a segunda opção.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXecVQls4e5C-nOk6MUEA6YKn3cqGeL8rMYlDxu39O0ifv1SlAfdaM7Ui_SgS8z7HwAZgaUol4YO6D_TAjwn7kFfPb4TbVEHTbIjYEc9spLDgXoI_xtHbTyLNVXYdrah8v8kiA22h49M6yJUfXH8o_jl-iAm?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXecVQls4e5C-nOk6MUEA6YKn3cqGeL8rMYlDxu39O0ifv1SlAfdaM7Ui_SgS8z7HwAZgaUol4YO6D_TAjwn7kFfPb4TbVEHTbIjYEc9spLDgXoI_xtHbTyLNVXYdrah8v8kiA22h49M6yJUfXH8o_jl-iAm?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Adicione o nome que você quiser. No meu caso, coloquei Administradores.
2. OK

[https://lh7-us.googleusercontent.com/docsz/AD_4nXemyxwRUFKf0sde_C2L9GDvYMz9nxzt1ItL50EJ8iP4Cw-eOqoZx9Iq-PKeCJR3I1yPbzEMFAMg71riXz4VbcrrglJKU76wKE7tb2ooFGqu_KVOvaM7sTu3YSMR3uMfXUsKKELj48oY3j2QkluqDsnIjhzz?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXemyxwRUFKf0sde_C2L9GDvYMz9nxzt1ItL50EJ8iP4Cw-eOqoZx9Iq-PKeCJR3I1yPbzEMFAMg71riXz4VbcrrglJKU76wKE7tb2ooFGqu_KVOvaM7sTu3YSMR3uMfXUsKKELj48oY3j2QkluqDsnIjhzz?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Marquei todas as opções permitidas para os Administradores.
2. OK

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdjeyuhJtGWYfDoZke-yJp8LCrDgQt62eVsTEZtl7grvaM3uIdWDRyDX9mW3LdnPXmffut7_4nk7ITt_8rja3m8umBtgV-DHxd0ulOpHy6GCGSu1IdHGoaPRevbG6kalatfDa708ybGYC-9fIWnj_vIa9BT?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdjeyuhJtGWYfDoZke-yJp8LCrDgQt62eVsTEZtl7grvaM3uIdWDRyDX9mW3LdnPXmffut7_4nk7ITt_8rja3m8umBtgV-DHxd0ulOpHy6GCGSu1IdHGoaPRevbG6kalatfDa708ybGYC-9fIWnj_vIa9BT?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Marque a primeira opção.
2. Next

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdxVSd6NQbM1GbffReAa0ONaNxB8xNhgPVQS_vyRU7oPtqHap7D0vtdpWh85kUIQWkSqnJCaZRl8-JKywc3uZO1_DEF9HF-O_vCXxfjiQPDZaGFkgbPr0E10XjlDJATCZWE4dCCh_hy0rX2oLJoz6kTaWBF?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdxVSd6NQbM1GbffReAa0ONaNxB8xNhgPVQS_vyRU7oPtqHap7D0vtdpWh85kUIQWkSqnJCaZRl8-JKywc3uZO1_DEF9HF-O_vCXxfjiQPDZaGFkgbPr0E10XjlDJATCZWE4dCCh_hy0rX2oLJoz6kTaWBF?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Será exibido um relatório das suas configurações. Clique em Create.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfh1chl9I1DmYelON7Hl8rBRp2OXroP5tMSeXdLwXa6_ZqU7Hc6wV8aLAAWGyj2AB__Dk8Hi0pzxQPfwhW2AZsA59iyusVNkEjjqwraZ9itP8L2Sy9SBTDqfxAXppRqJ5CQ4hWVgFHy4D33gCQMKapxfng?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfh1chl9I1DmYelON7Hl8rBRp2OXroP5tMSeXdLwXa6_ZqU7Hc6wV8aLAAWGyj2AB__Dk8Hi0pzxQPfwhW2AZsA59iyusVNkEjjqwraZ9itP8L2Sy9SBTDqfxAXppRqJ5CQ4hWVgFHy4D33gCQMKapxfng?key=pfkJYUhEP7R-pr1DtQe_BQ)

Ao acessar o IP do servidor pelo Windows Explorer nos computadores dos administradores, será possível visualizar a pasta compartilhada.

---