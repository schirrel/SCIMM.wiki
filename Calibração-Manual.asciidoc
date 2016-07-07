## Modulo de Calibração Manual
![Tela de Calibração Manual](https://github.com/CoderSquirrel/SCIMM/blob/SCIMM_OO/imgs/manual.png)

A calibração manual é iniciado somente se a camera estiver disponivel. Após a camera ser inicializada o sistema espera pela seleção do objeto o qual tera seus pixeis calculados para gerar os valores HSV. Com o objeto selecionado o usuario escolhe então a cor, na opção de escolha de cor, e calibrar. A area selecionada é então analisada e os valores de cada pixel calculados analisando seu HSV.
O usuario então seleciona os valores que considera satisfatorios. Enquanto houverem objetos a serem calibrados o sistema repete esta mesma rotina, quando todos os objetos já tiverem sido calibrados, um arquivo com os valores é gerado e o usuario finaliza o sistema.

![Fluxo do Modulo de Calibração Manual](http://codersquirrel.github.io/images/FluxoManual.png)
