
## **7. DHCP**

O serviço DHCP (Dynamic Host Configuration Protocol) no Windows Server 2019 é um componente de rede essencial que automatiza a atribuição de endereços IP e outras configurações de rede a dispositivos clientes em uma rede. Isso simplifica o gerenciamento de redes, especialmente em ambientes onde há um grande número de dispositivos que precisam ser configurados para comunicação de rede.

### **7.1 Instalação**

1. Manage > Add Roles and Features.
2. Marque DHCP Service.
3. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXfbDlvL9MoJU4Y792ROzC819Fn3zYw46Y5lc8_svxwmT0YPehcVAMhzOWhXeJEnCzmRYdLBavI-Tosd7t4-wcTcPLzW-LBhgE4AefVhIC31uXETmfC_bZsVAfeJyvnUptdszEB81EmzB2hoTMih2VlJQRF8?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXfbDlvL9MoJU4Y792ROzC819Fn3zYw46Y5lc8_svxwmT0YPehcVAMhzOWhXeJEnCzmRYdLBavI-Tosd7t4-wcTcPLzW-LBhgE4AefVhIC31uXETmfC_bZsVAfeJyvnUptdszEB81EmzB2hoTMih2VlJQRF8?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Clique em Install para ser iniciado o download e espere finalizar.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXe4_ohvXJLTCe-vU5iAz7TRjqC9BSJjpH5QGZwazWXJGf2DjdEdCAeAMLI_ukQYFwEoTVQgfwHu4aNgYFjxpaJ9DxQAKF9ciwnojxUuCXT1QuKzcz04GJRUm5qQWGvbcGrzC_OsD8qPgQkVjBC31NMXNzTJ?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXe4_ohvXJLTCe-vU5iAz7TRjqC9BSJjpH5QGZwazWXJGf2DjdEdCAeAMLI_ukQYFwEoTVQgfwHu4aNgYFjxpaJ9DxQAKF9ciwnojxUuCXT1QuKzcz04GJRUm5qQWGvbcGrzC_OsD8qPgQkVjBC31NMXNzTJ?key=pfkJYUhEP7R-pr1DtQe_BQ)

---

### **7.2 Criando um escopo DHCP**

1. Tools > DHCP.
2. Na janela do DHCP, selecione com o botão direito no seu servidor a opção New Scope.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdUgYzazcSoC3Yf3ivs19RW8cBvBy5TSvvFye3sUZnkZ6poXw49yrb5xTXnTMYo9PKnniKzsSFkELo-cH9Y__LgnHNpM-ephfhhqsYRfpFqzwktlkPjnnDXVdN6_r7HFED4PBCKhRT0QTfZxjJqoLqwBwed?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdUgYzazcSoC3Yf3ivs19RW8cBvBy5TSvvFye3sUZnkZ6poXw49yrb5xTXnTMYo9PKnniKzsSFkELo-cH9Y__LgnHNpM-ephfhhqsYRfpFqzwktlkPjnnDXVdN6_r7HFED4PBCKhRT0QTfZxjJqoLqwBwed?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Digite o nome do seu escopo e a descrição.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf7pU9E9oYPCoy1QoHVauw6DLJNyODsMCxqDe-MoK--i1XhhHieVxB4BMeTREljGx3pnRkCfEmveYGmckSfafWwDFkykDsGpVjAUPlwYleL68t2pxTenlAzE0rAOQtqlN6VFVu2ZNZpq7TEXNaNw5Yl-8Y?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf7pU9E9oYPCoy1QoHVauw6DLJNyODsMCxqDe-MoK--i1XhhHieVxB4BMeTREljGx3pnRkCfEmveYGmckSfafWwDFkykDsGpVjAUPlwYleL68t2pxTenlAzE0rAOQtqlN6VFVu2ZNZpq7TEXNaNw5Yl-8Y?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Preencha os campos de Start IP com a faixa de IP que você deseja que comece e em End IP coloque o final da faixa.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXco93fIMV8Z7zDsMNvCjPbbY041tEW7oJ8OIwS6q4R5ZEGRlJ-UxzBPLURonX1U-KggfjPW1MW9x3RCmmZ0ypHxNZwCB0YZRrgaFcO0GThTYK9e8h8cI637F01AgOCt2cJwPGoJxXnSv7V9zEoifkP4Vhb5?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXco93fIMV8Z7zDsMNvCjPbbY041tEW7oJ8OIwS6q4R5ZEGRlJ-UxzBPLURonX1U-KggfjPW1MW9x3RCmmZ0ypHxNZwCB0YZRrgaFcO0GThTYK9e8h8cI637F01AgOCt2cJwPGoJxXnSv7V9zEoifkP4Vhb5?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Preencha os campos caso você queira excluir alguma faixa de IP específica. No meu caso, não coloquei nenhuma.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcxhOuCVU3hwJTFNSt4YcSkFyWbh4Vsk2rX9SxSBLGjI0kDHeMFliXnHBevdRDvfHIM_IISs0n8CBZ2YOzO0xzt21NOsqcdRwq4de0SJOaNoFfLNl223fFkfMoW4XLEoNa6P91gNsLSAyOgD9wN9c8IuInv?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcxhOuCVU3hwJTFNSt4YcSkFyWbh4Vsk2rX9SxSBLGjI0kDHeMFliXnHBevdRDvfHIM_IISs0n8CBZ2YOzO0xzt21NOsqcdRwq4de0SJOaNoFfLNl223fFkfMoW4XLEoNa6P91gNsLSAyOgD9wN9c8IuInv?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Selecione o período de tempo para que ocorra a atualização do escopo DHCP. Coloquei nesse exemplo para atualizar a cada 7 dias.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXexEP4KAdZpxcx6pcaQbgwDhIAFkOD31sHx75FMbWFTbH94ZrT1gBBHfXwsOhP_sG5_hlL3xtiarExLWalMWt_vuTwIm2Wn3mJRWSeen4kqrJRyRyut2TV0Rz9M8iDKYLb__nPNK8kHop39ecZ9ReScqy9f?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXexEP4KAdZpxcx6pcaQbgwDhIAFkOD31sHx75FMbWFTbH94ZrT1gBBHfXwsOhP_sG5_hlL3xtiarExLWalMWt_vuTwIm2Wn3mJRWSeen4kqrJRyRyut2TV0Rz9M8iDKYLb__nPNK8kHop39ecZ9ReScqy9f?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Marque a primeira opção e em seguida Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXf8fLV0Z8idERAnZuu1dA5JaQ_GN7km-9eRGBdGgtH5rnJ0OMeSBE8NlPhUhCPyDWXCzigLegwk6IZ9m9YkkSsR6Dt3dg3ITAuizY4Ev-lIjds2kS25jgJQ1jndECWX7h2pk9zgQAYU7a4ictTa0tM4mEQ?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXf8fLV0Z8idERAnZuu1dA5JaQ_GN7km-9eRGBdGgtH5rnJ0OMeSBE8NlPhUhCPyDWXCzigLegwk6IZ9m9YkkSsR6Dt3dg3ITAuizY4Ev-lIjds2kS25jgJQ1jndECWX7h2pk9zgQAYU7a4ictTa0tM4mEQ?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Aqui você pode especificar um IP para ser autorizado pelo uso dos clientes. Coloquei um para o teste em Add.
2. Next.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXeMYD9x7mzEBcl7ajkFnatWH83CfDKhWAq21DjtehWWfPmdiZIgI78mIl4ONwf1DtiBbULfGbAS2EWYQ3X1fUKUqrukITZ1LK5U5_nHS_aZP212mmA7VHIDrPCOBMujUsY4O1W3YL3PD7ZcTGFAtCAeCOr2?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXeMYD9x7mzEBcl7ajkFnatWH83CfDKhWAq21DjtehWWfPmdiZIgI78mIl4ONwf1DtiBbULfGbAS2EWYQ3X1fUKUqrukITZ1LK5U5_nHS_aZP212mmA7VHIDrPCOBMujUsY4O1W3YL3PD7ZcTGFAtCAeCOr2?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Finalizando a criação do escopo, clique em Finish.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXcAfl5Vn9ioZD5hNy21fUpXs4KzU8s3mM0j2H85oBmrXmNs3GatA3t7wuIDzk9uLOBpt2sGzWgDL0TZkU0h6uNlH5B6Xfgbv05ldi-MZyM4v1OfJEYIcufhli-timCoA9fY15MHbyQ3AVBaj_fhiCk92Dkf?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXcAfl5Vn9ioZD5hNy21fUpXs4KzU8s3mM0j2H85oBmrXmNs3GatA3t7wuIDzk9uLOBpt2sGzWgDL0TZkU0h6uNlH5B6Xfgbv05ldi-MZyM4v1OfJEYIcufhli-timCoA9fY15MHbyQ3AVBaj_fhiCk92Dkf?key=pfkJYUhEP7R-pr1DtQe_BQ)

1. Podemos verificar que o escopo foi adicionado em Contents of DHCP Server.

[https://lh7-us.googleusercontent.com/docsz/AD_4nXdL1pcUUuJFTx5cjd5IHGpawJgFt2LFWZJwRvUoqE3mSupEJA4isYdRkMQWGSDBuT7xc8u2IsdIUF4mvx5Xgnmz9gZYi_cONTpK3re2nTlBEEZd3ef55_AR4nW1e0JXc0XWhLhSk1w8OwZOsXGoXW88TpP8?key=pfkJYUhEP7R-pr1DtQe_BQ](https://lh7-us.googleusercontent.com/docsz/AD_4nXdL1pcUUuJFTx5cjd5IHGpawJgFt2LFWZJwRvUoqE3mSupEJA4isYdRkMQWGSDBuT7xc8u2IsdIUF4mvx5Xgnmz9gZYi_cONTpK3re2nTlBEEZd3ef55_AR4nW1e0JXc0XWhLhSk1w8OwZOsXGoXW88TpP8?key=pfkJYUhEP7R-pr1DtQe_BQ)

---