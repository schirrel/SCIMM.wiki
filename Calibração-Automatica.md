## Modulo de Calibração Automatica
![Tela de Calibração Automatica](https://github.com/CoderSquirrel/SCIMM/blob/SCIMM_OO/imgs/automatica.png
)


A calibração automatica possui o minimo possivel de interação com o usuario. Neste fluxo o sistema faz automaticamente a detecção de objetos e utilizando a probabilidade matematica conhecida com T de Student verifica o tamanho de cada objeto encontrado para gerar um limite considerado o tamanho que os objetos que devem ser encontrados terão, nesse caso as etiquetas de cores dos robos e só então analizar os valores e calcular os valores minimos e maximos de HSV automaticamente.	
	O fluxo inicia somente caso a camera esteja disponivel, apos a sua inicialização é feita a configuração da camera, enquadramento do tamanho correto e correção de brilho e luminosidade. Uma vez que a camera está configurada o sistema inicia a deteção de objetos e a validação dos objetos que estão no tamanho correto. Apos deixar somente os objetos corretos no sistema, os pixeis de cada um são varridos e seu intervalo HSV encontrado. Os objetos e cores encontrados ficam disponiveis para o usuario apra esse fazer a assimilação entre os objetos e as cores corretas, após intervalos corretos já tiverem sido calibrados, um arquivo com os valores é gerado e o usuario finaliza o sistema.

![Diagrama de Fluxo do Modulo Automatico](http://codersquirrel.github.io/images/FluxoAutomatico.png)
