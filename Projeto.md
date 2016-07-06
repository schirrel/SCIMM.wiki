## Este é um projeto OpenSource com licensa [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html)
* Linguagem de Programação: C++
* Framework de Interface Gráfica: [Qt](http://www.qt.io/)
* Biblioteca de Processamento de Imagens: [OpenCV](http://opencv.org/)
* Widget de Plotagem de Grafico: [QCustomPlot](http://qcustomplot.com/)


### Classes do Projeto

* **main** esta é a classe executavel do sistema, ela inicia o programa e em seguida chama a classe de interação grafica **janelaprincipal**  
	
* **janelaprincipal** classe que faz a interação com o usuario e que de acorco com esta interação seleciona o tipo de calibração, e seus parametros, para então ser feita a analize dos pixeis	
		
* **calibracao** classe "pai" que contem os metodos e variaveis que virão a ser usadas por ambas as classes **manual** e **automatica**
	
* **manual** classe que contem os metodos, calculos e variaveis necessarias para a calibração manual
	
* **automatica** classe que contem os metodos, calculos e variaveis necessarias para a calibração automatica
			
* **corcalibrada** classe que salva o indice da cor já calibrada e seu intervalo de valores
	
* **tdestudent** esta é a classe que faz o calculo probabilistico conhecido com TdeStudent
